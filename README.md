# Hi, I'm Ian Brighouse

Cybersecurity and Networks student at the University of East London, interested in network defence, practical security tooling, and machine-learning-based intrusion detection. I build documented projects and use isolated labs or explicitly authorised targets for security testing. For a concise SOC hiring review, start with the [featured SOC projects](https://github.com/brigghouse/soc-homelab/blob/main/docs/portfolio-showcase.md) and the [junior SOC evidence matrix](https://github.com/brigghouse/soc-homelab/blob/main/docs/junior-soc-evidence-matrix.md).

## Projects by role

Project READMEs describe their own evidence and validation status. On 2026-12-04, the isolated Wazuh lab produced two agent-observed alerts on DC01 for harmless, controlled simulations; the redacted cases are [LAB-OBS-001](https://github.com/brigghouse/soc-homelab/blob/main/incidents/lab-observed/LAB-OBS-001-encoded-powershell.md) and [LAB-OBS-002](https://github.com/brigghouse/soc-homelab/blob/main/incidents/lab-observed/LAB-OBS-002-temporary-account.md). Dashboard-to-API authentication is restored and verified; see the [access note](https://github.com/brigghouse/soc-homelab/blob/main/docs/evidence/wazuh-api-access-restored-2026-12-04.md). WS01 remains disconnected. This is lab evidence, not production telemetry.

| If you are hiring for | Start with |
|---|---|
| SOC analyst / detection engineering | [Seven-track SOC portfolio and evidence roadmap](https://github.com/brigghouse/soc-homelab/blob/main/docs/portfolio-roadmap.md) and the [junior SOC evidence matrix](https://github.com/brigghouse/soc-homelab/blob/main/docs/junior-soc-evidence-matrix.md): Wazuh/AD home lab, portable Sigma, Sentinel KQL, human-reviewed LLM triage, hybrid identity case correlation, MAVLink-to-SOC export, and a packet-level investigation of a shell on TCP/53. See the [Wazuh evidence note](https://github.com/brigghouse/soc-homelab/blob/main/docs/evidence/wazuh-manager-logtest-2026-12-04.md), [queue and shift-handover workflow](https://github.com/brigghouse/soc-homelab/blob/main/docs/06-shift-operations.md), [SHIFT-002 hybrid-identity handover exercise](https://github.com/brigghouse/soc-homelab/blob/main/incidents/exercises/SHIFT-002-hybrid-identity.md), [queue hygiene helper](https://github.com/brigghouse/soc-homelab/tree/main/tools/shift-queue-review), [offline identity correlator](https://github.com/brigghouse/soc-homelab/tree/main/tools/hybrid-identity-case-correlator), [offline PCAP summary](https://github.com/brigghouse/soc-homelab/tree/main/tools/pcap-dns-triage), and synthetic Sentinel cases for [Global Administrator assignment](https://github.com/brigghouse/sentinel-detections-azure/blob/main/docs/case-studies/global-admin-assignment.md) and [MFA fatigue](https://github.com/brigghouse/sentinel-detections-azure/blob/main/docs/case-studies/mfa-fatigue-review.md). Lab, synthetic, public-dataset and saved-SITL evidence classes are labelled; no production telemetry is claimed. |
| DevSecOps / cloud security | [secure-api-platform](https://github.com/brigghouse/secure-api-platform) (OWASP API Top 10 controls, fuzzing and ZAP in CI, signed image) · [iac-aws-secure-baseline](https://github.com/brigghouse/iac-aws-secure-baseline) (Terraform, SCPs and policy-as-code, mutation-tested) · [k8s-observability-lab](https://github.com/brigghouse/k8s-observability-lab) |
| Platform / SRE | [k8s-observability-lab](https://github.com/brigghouse/k8s-observability-lab) (Helm, Kyverno, SLO burn-rate alerts, chaos test on kind) · [secure-api-platform](https://github.com/brigghouse/secure-api-platform) · [network-automation-lab](https://github.com/brigghouse/network-automation-lab) |
| Network / NOC | [network-automation-lab](https://github.com/brigghouse/network-automation-lab) (OSPF, BGP, VLANs, firewall and VPN as code, Batfish and live tests) · [it-support-automation](https://github.com/brigghouse/it-support-automation) |
| IT support / service desk | [it-support-automation](https://github.com/brigghouse/it-support-automation) (PowerShell joiner/mover/leaver, Pester tests, ITIL tickets and KB in English and Spanish) · [network-automation-lab](https://github.com/brigghouse/network-automation-lab) |

## Earlier projects

- [RT-MLIDS](https://github.com/brigghouse/RT-MLIDS) — network intrusion-detection research using a stacked ensemble, with benchmark and adversarial-robustness evaluations. [ResearchGate record](https://www.researchgate.net/publication/403418057) (its ResearchGate-issued DOI resolves to this page; DataCite's API returned 404 on 2026-12-04, so cite the DOI as a ResearchGate record and note the metadata API discrepancy). Results and limitations are documented in the repository.
- [External Recon Toolkit](https://github.com/brigghouse/external-recon-toolkit) — passive checks for DNS and email security, TLS, HTTP security headers, and public asset hygiene. Intended for authorised reviews.
- [Active Directory lab](https://github.com/brigghouse/ad-pentest-corp-domain-compromise) — an isolated VirtualBox lab report focused on attack paths, evidence, and remediation.
- [BrighouseSec](https://brighousesec.com/) — evidence packs for UK defence suppliers, command-link evidence for drone makers, and security-questionnaire drafting. The site states that it is not a certification body and does not issue certificates.

I'm also exploring a security handover workflow for web agencies.

## Areas I'm learning and building in

- Network security and traffic analysis
- DNS, email authentication, TLS, and web security hygiene
- Intrusion detection, XGBoost, scikit-learn, and model robustness
- Active Directory security in isolated training environments


## Links

- [LinkedIn](https://linkedin.com/in/ian-brighouse-349548338)
- [ResearchGate RT-MLIDS record](https://www.researchgate.net/publication/403418057)
- [Verified Zenodo DOI register for five MAVLink preprints](https://github.com/brigghouse/brigghouse/blob/main/doi-register.md)
- [ORCID 0009-0000-5309-8900](https://orcid.org/0009-0000-5309-8900)
- [University of East London](https://www.uel.ac.uk/)

Security work is limited to systems I own or have explicit permission to assess.
