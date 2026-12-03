# December IOC update: three newly reported investigations

**Reviewed 3 December 2026.** Source reports published 30 November–1 December. [Download or inspect the 16-entry CSV](IOC_Register.csv).

## Key findings

- The most specific evidence in this update is **eight exact file hashes** and **one derived SSH public-key fingerprint**. An exact match supports identification of the reported file or key, but does not by itself establish execution, initial access or actor identity.
- **Six defanged domains** and **one SSH key comment** are retained as investigative leads. Use the domains in historical DNS and proxy logs. The register does not establish current ownership, activity or reputation.
- These are separate cases. Newly published evidence is not necessarily newly observed: the Protopterus report includes a 2024 sample, and React2Keys is a recently documented campaign using a vulnerability disclosed in 2025.

## 1. Protopterus: matching the sample matters more than matching the domain

**Source:** [The Citizen Lab report, 1 December 2026](https://citizenlab.ca/research/surfacing-malware-targeting-azerbaijani-civil-society/), based on work with Access Now. See the technical analysis, attack timeline and Appendix A.

| Evidence | What it supports | What it does not establish |
| --- | --- | --- |
| PT-01, PT-02: SHA-256 values for two Windows binaries | The researchers examined two variants; the newer one added application audio recording. | A match alone does not prove the binary ran or that any particular data was taken. |
| PT-03–05: three sample script hashes | Exact fingerprints for example malicious installers from the report. | Receiving or storing a script does not prove execution. |
| PT-06, PT-07: two reported C2 hostnames | Pivot into DNS, proxy and endpoint records for the relevant period. | A DNS hit alone is not a compromise verdict. Current status was not checked. |

**Defensive check:** Start with file and execution telemetry. If there is a relevant hit, correlate the process, the affected user session, any unexpected persistence and historical network events. The register excludes decoy-document fingerprints, co-registration-only leads and registration details.

## 2. Fake game-cheat infostealer: separate the lure from payload execution

**Source:** [JFrog Security Research, 1 December 2026](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/). See the sections on the recovered payload, communications and IOCs.

JFrog traced an example lure through trusted hosting platforms to a deceptive download page, then recovered a Windows information stealer from a packaged installer. The reported investigation describes what the recovered code could collect. The number of lure pages is not a count of infected users, and the researchers did not recover a malicious follow-on script from the separate profiling endpoint.

| Evidence | What it supports | What it does not establish |
| --- | --- | --- |
| GC-01–03: installer, extracted payload and initial script hashes | Identifies three distinct artefacts at different points in the example investigation. | A stored installer and an executed payload are different findings; the extracted payload may not be a disk file. |
| GC-04–06: communication, doorway and delivery hostnames | Gives distinct search terms for grouping historical endpoint and proxy events. | A visit to the doorway is not evidence the payload ran. |
| GC-07: destination returned by the researchers' lookup on 30 November | Shows what the routing record returned at that point in time. | It is not proof of a connection from a victim or a current status check. |

**Defensive check:** Match the stage before drawing a conclusion. For example, a browser visit without an execution event is a triage lead; an exact installer match followed by suspicious process activity is stronger. The register omits the legitimate shared RPC service, live lure URLs, download paths and installation instructions.

## 3. React2Keys: fingerprint the key, not its label

**Sources:** [CloudSEK campaign investigation, 30 November 2026](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft), especially the appendix; [React’s CVE-2025-55182 advisory](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components) establishes the vulnerability context.

CloudSEK reported credential harvesting and unauthorised SSH persistence in the campaign. RK-01 is an **analyst-derived OpenSSH-style SHA-256 fingerprint** of the ED25519 public key shown in CloudSEK's published appendix, not a file hash. RK-02 is the key's comment and is a lower-confidence search hint because it can be changed or copied.

**Defensive check:** Compare fingerprints in authorised host evidence, review unusual additions to SSH authorised-key files against approved changes, and correlate with authentication and cloud audit logs. If the evidence supports compromise, investigate credential exposure as well as patch status; patching does not remove pre-existing access. A fingerprint match is stronger than a matching comment, but does not identify which vulnerability was exploited on that specific host.

## Verification notes

- Compared all 16 values with the existing 18-entry register: no exact duplicates.
- Checked eight file hashes for exact source transcription and valid SHA-256 format. Kept six domains defanged and separated record dates from observation notes.
- For RK-01, decoded the published public-key blob, checked the ED25519 structure and computed SHA-256 over its binary SSH encoding, then formatted the digest in OpenSSH notation. The raw key is omitted.
- All research was passive. No malware was downloaded or run, infrastructure contacted, victims identified, or database submissions made. No global novelty or current infrastructure status is claimed.
