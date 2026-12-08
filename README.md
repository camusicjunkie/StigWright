# StigWright

Generate Ansible roles and DSCv3 configurations from DISA's own STIG content.

StigWright replaces [PowerStigConverter](https://github.com/camusicjunkie/PowerStigConverter), which
converts Microsoft PowerStig's processed STIG data. PowerStig runs several revisions behind DISA and
still ships STIGs DISA has sunset. StigWright reads what DISA publishes each quarter instead:

- the manual STIG (XCCDF);
- the GPO package, for Windows setting values;
- the SCAP benchmarks, whose OVAL checks give the desired state for most remaining rules;
- DISA's Ansible content for Linux, used as a cross-check.

## Status

Planning. The design is tracked in the map
[#1](https://github.com/camusicjunkie/StigWright/issues/1), and the research behind its decisions is
in [`docs/research/`](docs/research/). There is no code yet.

Decided so far:

- **Language:** PowerShell.
- **Outputs:** Ansible roles for Windows and Linux; DSCv3 configuration documents for Windows only.
- **Ansible output:** published through the [`camusicjunkie.stig`](https://github.com/camusicjunkie/ansible-collection-stig)
  collection.

## License

[MIT](LICENSE)
