# Research

Each note answers one research ticket under the map [#1](https://github.com/camusicjunkie/StigWright/issues/1).
Its number is the ticket's number, and its script reproduces its figures.

| Note | Question |
| --- | --- |
| [0002](0002-disa-machine-readable-coverage.md) | How much of a current STIG does DISA's machine-readable content cover? |
| [0003](0003-gpo-value-agreement.md) | Do the GPO package's values agree with the STIG? |
| [0004](0004-fetch-disa-content.md) | Can each quarter's DISA content be fetched without fixed file names? |
| [0005](0005-dscv3-coverage.md) | What can DSCv3 configure for the settings a STIG asks for? |
| [0006](0006-oval-desired-state.md) | Can SCAP's OVAL states serve as desired state? |
| [0007](0007-linux-ansible-wrap-or-regenerate.md) | Wrap DISA's Linux Ansible content, or regenerate it from SCAP? |

These notes were researched in [PowerStigConverter](https://github.com/camusicjunkie/PowerStigConverter)
and moved here with their tickets. In them, "the converter" means PowerStigConverter, and ADR numbers
refer to its [`docs/adr/`](https://github.com/camusicjunkie/PowerStigConverter/tree/main/docs/adr).

## Running the scripts

- **Python scripts:** run under WSL, which has no 260-character path limit. Start with
  `0004-fetch-disa.py <out dir>`, then pass `<out dir>/<Month>_<Year>` to the others. They are
  research tools; anything StigWright keeps from them will be rewritten in PowerShell.
- **`0005-dscv3-resources.ps1`:** needs `gh`.
