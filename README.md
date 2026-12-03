# From Vulnerability to Evidence

A passive threat intelligence portfolio showing how to turn public intrusion reports into a defensible hunt register. Snapshot: 3 December 2026.

- [Read the investigation report (PDF)](Passive_Threat_Intelligence_Portfolio.pdf)
- [Browse the 18-entry IOC and artefact register (CSV)](IOC_Register.csv)

## Updates

- [3 December 2026: three newly reported investigations](updates/2026-12-03/README.md) · [16-entry IOC register](updates/2026-12-03/IOC_Register.csv). Covers Protopterus, a fake game-cheat infostealer and React2Keys.

## Case studies

| Case | Public evidence | Investigative focus |
| --- | --- | --- |
| VMware vCenter, CVE-2026-123890 | [Mandiant / GTIG](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere) · [Broadcom](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495) | Distinguishing evidence of compromise of the management plane from generic file and network leads. |
| BeyondTrust Remote Support, CVE-2026-102764 | [Mandiant / GTIG](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-beyondtrust) · [BeyondTrust](https://www.beyondtrust.com/trust-center/security-advisories/bt26-05) | Using the published SAWFLY and BARECLAW hashes to scope an earlier stage of the same campaign. |
| Check Point Security Gateway, CVE-2026-109618, CVE-2026-109619 and CVE-2026-123039 | [Check Point Research](https://research.checkpoint.com/2026/php2shell-exploitation-on-check-point-gateway/) · [Vendor advisory](https://blog.checkpoint.com/security/security-advisory-active-exploitation-of-php2shell-and-local-privilege-escalation/) | Separating exact file matches from historical IP leads and avoiding unproven attribution. |

## How to read the register

The register records the source section, publication date, indicator role and a suggested defensive check for each entry. Begin with exact SHA-256 matches; confirm the file and affected asset before escalating. Filenames and paths need corroboration. IPs are defanged and are included for historical context, not as a live blocklist. Source publication dates are not first-seen dates.

## Scope and attribution

This is a synthesis of already-published evidence, not a claim of original IOC discovery, live observations or independent malware analysis. No malware samples, exploit instructions or private case data are included. No suspicious infrastructure was contacted. The original observations are credited to the researchers and vendors linked above.

The report describes the evidence, how it was checked, and where the sources leave gaps. It is not a submission to Spamhaus, ThreatFox or OTX.
