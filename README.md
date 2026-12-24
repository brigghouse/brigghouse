# Ian Brighouse

Final-year BSc (Hons) Cyber Security & Networks, University of East London (graduating June 2027). I am looking for a graduate **SOC analyst / detection engineering** role, remote or in London. Spanish and English (native, bilingual).

I build detections the way a SOC team ships them: written as code, tested against true positives and near misses, replayed against public attack recordings, and gated in CI. Every result below says what kind of evidence it is: **lab** (my own VMs), **public dataset**, **synthetic**, or **saved SITL**. None of it is production telemetry.

## Start here

| Project | What it shows | Proof you can re-run |
|---|---|---|
| [soc-homelab](https://github.com/brigghouse/soc-homelab) | AD domain + Sysmon + Wazuh lab, 13 Sigma rules converted to Splunk SPL and Elastic, analyst cases and shift handover | Rules replayed in CI against 13 public OTRF recordings (78,909 events). The first run [found three real misses](https://github.com/brigghouse/soc-homelab/blob/main/docs/07-public-replay.md) (LSASS dumps via `comsvcs.dll` and Task Manager, fileless Run key); fixed, with no unexpected matches. [Seven written analyst cases](https://github.com/brigghouse/soc-homelab/tree/main/incidents/public-dataset) on that data, two [lab-observed Wazuh cases](https://github.com/brigghouse/soc-homelab/tree/main/incidents/lab-observed), and an [offline phishing triage tool](https://github.com/brigghouse/soc-homelab/tree/main/tools/email-triage) that flags 93 of 100 held-out real phishing emails. |
| [sentinel-detections-azure](https://github.com/brigghouse/sentinel-detections-azure) | 18 Microsoft Sentinel analytics rules (Entra ID, Azure, Windows/AD) in KQL and Bicep, each with a triage runbook | Every rule runs on the Kusto emulator in CI against true-positive and near-miss rows, and the DCSync rule against two complete public DCSync recordings; mutation testing catches 89 of 95 filter clauses and lists the other 6 with reasons. |
| [alert-triage-llm](https://github.com/brigghouse/alert-triage-llm) | Alert triage with an LLM behind guardrails: schema-checked output, a rule-based severity floor, prompt-injection defences | 113 public-dataset alerts with provenance; 91.2% on a 34-alert held-out split, no true positive closed as benign; 35 injection variants tested. |

## AI security and data

| Project | Question | Answer, and how it's checked |
|---|---|---|
| [prompt-injection-eval](https://github.com/brigghouse/prompt-injection-eval) | Do prompt-injection detectors work on data they weren't tuned on? | Mostly not: TF-IDF F1 falls from 0.87–0.99 in-distribution to 0.12–0.69 in five of six transfers; ProtectAI's DeBERTa finds 37% of one dataset's attacks; a 1%-false-positive threshold becomes 22% elsewhere. Four pinned public datasets, bootstrap intervals, leave-one-dataset-out test, CI recomputes every number. |
| [kev-epss-analytics](https://github.com/brigghouse/kev-epss-analytics) | The day before CISA listed a CVE as exploited, would EPSS or CVSS have flagged it? | For CVEs under 30 days old, EPSS ≥ 0.1 flagged 4% and 48% weren't scored yet; for CVEs over a year old it flagged 47% with a median 527 days' warning. dbt + DuckDB pipeline over 910 listings, with data tests that block look-ahead bias. |

More SOC material: [portfolio overview and evidence boundaries](https://github.com/brigghouse/soc-homelab/blob/main/docs/portfolio-showcase.md) · [queue and handover workflow](https://github.com/brigghouse/soc-homelab/blob/main/docs/06-shift-operations.md) · [PCAP investigation of a shell on TCP/53](https://github.com/brigghouse/soc-homelab/blob/main/incidents/network/DNS-PORT-SHELL-001.md) · [offline identity case correlator](https://github.com/brigghouse/soc-homelab/tree/main/tools/hybrid-identity-case-correlator).

## Other roles

| If you are hiring for | Look at |
|---|---|
| DevSecOps / cloud security | [secure-api-platform](https://github.com/brigghouse/secure-api-platform) (OWASP API Top 10 controls, fuzzing and ZAP in CI, signed image) · [iac-aws-secure-baseline](https://github.com/brigghouse/iac-aws-secure-baseline) (Terraform, SCPs, policy-as-code, mutation-tested) |
| Platform / SRE | [k8s-observability-lab](https://github.com/brigghouse/k8s-observability-lab) (Helm, Kyverno, SLO burn-rate alerts, chaos test on kind) |
| Network / NOC | [network-automation-lab](https://github.com/brigghouse/network-automation-lab) (OSPF, BGP, VLANs, firewall and VPN as code, Batfish and live tests) |
| IT support / service desk | [it-support-automation](https://github.com/brigghouse/it-support-automation) (PowerShell joiner/mover/leaver, Pester tests, ITIL tickets and KB in English and Spanish) |

## Research and earlier work

- **MAVLink 2 command-link security**: five preprints (not peer-reviewed) and `mavaudit`, a read-only auditor for PX4 and ArduPilot, with the raw records published next to the tool. See [brighouse-autonomy-lab](https://github.com/brigghouse/brighouse-autonomy-lab), the [Zenodo DOI register](doi-register.md) and [ORCID](https://orcid.org/0009-0000-5309-8900).
- [RT-MLIDS](https://github.com/brigghouse/RT-MLIDS): stacked-ensemble network intrusion detection, evaluated against black-box adversarial attacks ([ResearchGate preprint](https://www.researchgate.net/publication/403418057)).
- [Active Directory attack lab](https://github.com/brigghouse/ad-pentest-corp-domain-compromise): Kerberoasting → DCSync → Golden Ticket in an isolated lab, with remediation; the detections above cover each step.
- [External Recon Toolkit](https://github.com/brigghouse/external-recon-toolkit): passive DNS, email security, TLS and header checks for authorised reviews.
- [BrighouseSec](https://brighousesec.com/): independent security research. Open-source tools (mavaudit), measurement data and free guides for drone makers and small UK defence suppliers, published with their method and limits. It is not a certification body.

## Contact

[LinkedIn](https://www.linkedin.com/in/ian-brighouse-349548338) · ianbrighouse4@gmail.com

Security testing is limited to systems I own or have explicit written permission to assess.
