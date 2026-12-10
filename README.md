# Akhil Reddy

**Cybersecurity | SOC · Detection Engineering · Cloud Security · GRC**

I'm transitioning into cybersecurity, building hands-on security labs with real code, real tests, and synthetic data — no production systems, no invented metrics.

## Flagship projects

| Project | What it does | Tests |
|---|---|---|
| [SOC Sentinel](https://github.com/Akhil-DSec/soc-sentinel) | SOC monitoring & incident response — 12 MITRE ATT&CK-mapped detection rules, alert triage, correlation into incidents | 56 pytest |
| [FinShield](https://github.com/Akhil-DSec/finshield) | Financial fraud monitoring — 6 rule-based detections + IsolationForest ML anomaly scoring, 0–100 risk scoring, fraud case management | 56 pytest |
| [HealthShield](https://github.com/Akhil-DSec/healthshield) | Healthcare security & HIPAA compliance — EHR access monitoring, 30 HIPAA Security Rule controls mapped with 45 CFR 164 citations | 53 pytest |
| [EnterpriseGuard](https://github.com/Akhil-DSec/enterpriseguard) | Business security & third-party risk — asset inventory, vendor risk scoring, BIA with RTO/RPO, risk register, remediation tracking | 49 pytest |

Full portfolio overview: [Akhil-DSec/Akhil](https://github.com/Akhil-DSec/Akhil)

## More projects

| Project | What it does | Tests |
|---|---|---|
| [Wireshark Packet Analysis Lab](https://github.com/Akhil-DSec/wireshark-packet-analysis-lab) | Real scapy-generated PCAPs — port scan, SYN flood, DNS tunnelling, exfiltration — parsed by a Python analyzer with a Streamlit dashboard and documented Wireshark/tshark filters | 38 pytest |
| [Sigma & YARA Detection Rules](https://github.com/Akhil-DSec/sigma-yara-detection-rules) | 7 Sigma detection rules converted to Splunk SPL with pySigma, plus 4 YARA rules tested against synthetic benign and malicious samples | 24 pytest |
| [PowerShell & Bash Security Toolkit](https://github.com/Akhil-DSec/powershell-bash-security-toolkit) | Windows event-log triage and Linux audit scripts — Bash verified on a Linux VM, Windows-only cmdlets honestly marked as needing a Windows host | 27 pytest |
| [Finance Linux Hardening Auditor](https://github.com/Akhil-DSec/finance-linux-hardening-auditor) | Linux server hardening & PCI DSS v4.0 compliance auditor — 15 checks, misconfigured host 28 findings, hardened host 0 findings | 73 pytest |
| [Healthcare Linux Audit Monitor](https://github.com/Akhil-DSec/healthcare-linux-audit-monitor) | Linux audit & file integrity monitor for HIPAA — auditd-style parsing, SHA-256 FIM, 6 detection rules with 45 CFR 164 mappings | 70 pytest |

## What I work with

Python · Streamlit · FastAPI · SQLite · Splunk (SPL, HEC) · MITRE ATT&CK · NIST CSF 2.0 · ISO 27001:2022 · SOC 2 · HIPAA · PCI DSS v4.0 · PowerShell · Wireshark · Sigma · YARA · GitHub Actions

## Proof, not promises

Every project ships runnable code and a test suite — clone any repo, install the requirements, run `pytest`, and see the results yourself. 214 pytest tests passing across the four flagship apps, 56 SPL queries across the four Splunk packages.

## Contact

Email: akhil.cyg@gmail.com
