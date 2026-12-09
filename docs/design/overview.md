# Tools and artifacts

What StigWright needs to exist, before any of it is configured. Drafted 2026-12-09 from the research
in [`docs/research/`](../research/) and the decisions on the map
[#1](https://github.com/camusicjunkie/StigWright/issues/1). This is a starting inventory, not a
settled design: the open questions at the end are still to be decided.

## The pipeline

Each stage is a PowerShell tool that produces an artifact the next one reads.

```text
DISA's site
  -> 1 Fetch -> raw sources (per quarter)
  -> 2 Readers -> parsed sources
  -> 3 Catalog builder -> rule catalog (committed)
  -> 4 Cross-check -> difference report (stops the import)
  -> 5 Generators (+ site answers) -> Ansible roles, DSCv3 documents
  -> 6 Run (enforce or audit) -> machine state, run results
  -> 7 Report -> findings file, CKLB
```

| # | Tool | Reads | Produces |
| --- | --- | --- | --- |
| 1 | **Fetch** | DISA's download site | A folder of the quarter's raw sources and a manifest of what was downloaded and when. Not committed. |
| 2 | **Readers**, one per format | Manual STIG (XCCDF); GPO package (`registry.pol`, `GptTmpl.inf`, `audit.csv`); ADMX templates; SCAP data streams (OVAL); DISA's Ansible roles | Parsed sources, in memory |
| 3 | **Catalog builder** | The readers' output, corrections, authored rules | The **rule catalog**: one file per STIG revision (see below). Committed, so a new quarter is a reviewable diff. |
| 4 | **Cross-check** | The catalog and every source | A **difference report**: GPO against the STIG, OVAL against the STIG, DISA's Ansible against SCAP. The import stops on a difference nobody has acknowledged. |
| 5 | **Generators**, one writer per setting kind | The catalog and a site's answers | **Ansible roles** (Windows and Linux) for the [`camusicjunkie.stig`](https://github.com/camusicjunkie/ansible-collection-stig) collection, and **DSCv3 configuration documents** (Windows only) |
| 6 | **Run** | Ansible or DSC | The machine's state, in enforce or audit mode, and the run's results |
| 7 | **Report** | Run results | A **findings file** keyed by V-ID (status, reason, source of each value) and a CKLB export |

### The rule catalog

The catalog is the centre of the design. Every generator reads it, and nothing reads DISA's files
directly after stage 3. Each rule carries:

| Field | Meaning |
| --- | --- |
| ID, severity, title | From the XCCDF |
| Scope | Where it applies: domain controller, member server, client, standalone; edition. Taken from OVAL's applicability definitions where they exist. |
| Setting kind and key | Registry value, user right, audit subcategory, account policy, service, feature, file permissions, config line, audit rule, mount option, kernel argument, and so on, and what identifies the setting |
| `want` | The STIG's acceptance test as data: exact, range, one of, include, only, none |
| `set` and its source | The one value the enforcing output writes, and where it came from: DoD (the GPO package, or the range's strict end), Site or Deferred. See the ranges decision on #1. |
| Mode | Enforce, or audit only (TPM, BitLocker, the checkable rules no source can set) |
| Organization value or list | Whether a site must answer it, and with a value or a list |
| Provenance | Which sources gave the rule, and whether they agree |

## Artifacts kept by hand

| Artifact | Lives in | Holds |
| --- | --- | --- |
| **Corrections** | StigWright | Acknowledged differences and fixes to DISA's data, each with a reason, such as the two Server 2025 DC GPO defects (research 0003). The converter's `RuleCorrection.psd1` idea. |
| **Authored rules** | StigWright | Answers for rules no structured source covers: audit scripts for the checkable rules (research 0002 and 0007), and a writer's input where DISA gives only prose |
| **Site answers** | Each adopter's repo (Packer, a site's inventory) | Site values and lists; deferrals with a reason and an expiry; waivers. One schema for all three, keyed by setting or V-ID. |

## Supporting tools

- **Tests:**
  - Pester for readers, writers and the catalog builder;
  - snapshot tests of generated output;
  - ansible-lint's production profile, PSScriptAnalyzer and DSC schema checks on the output;
  - lab runs on VmLab.
- **Quarterly automation:** a scheduled CI job notices a new DISA quarter, fetches it, rebuilds the
  catalogs and runs the cross-check. It opens a PR with the catalog diff and the difference report,
  as the collection's regenerate job does for pins today.
- **Releases:** versioning that says which STIG revisions a release carries, and a changelog.
- **Docs:** ADRs (the organization-value ones carried over from PowerStigConverter), a glossary
  (`CONTEXT.md`), and agent instructions (`AGENTS.md`).

## Dependencies

- PowerShell 7, so the tools and CI run on Windows and Linux.
- `powershell-yaml`, Pester and PSScriptAnalyzer.
- ansible-core and ansible-lint, to validate output (a Python tool StigWright uses, not one it is
  written in).
- DSC v3 (`dsc`), to validate and test configuration documents. 3.4 brings user rights, audit
  policy and ACLs (research 0005).
- `gh`, for the automation.

## Open questions

These are listed on #1 as well.

1. **The catalog's file format:** JSON, YAML or PowerShell data files. It is the central artifact,
   read by every generator and reviewed every quarter, so this decides the most.
2. **A lagging SCAP benchmark:** what the catalog does when SCAP is older than the STIG (Server 2025:
   V1R2 against V1R4). Use what still matches by rule ID, mark the rest unverified, or wait.
3. **Where generated output lives:** written straight into the collection repo, as PowerStigConverter
   does now, or published as a StigWright release the collection pins.
4. **A Linux lab:** VmLab has only Windows VMs, so the Linux roles can't yet be tested end to end.
