# TryHackMe SOC Simulator – Phishing & Post-Exploitation Investigation Reports

Formal SOC incident investigation reports covering two TryHackMe SOC Simulator scenarios (**Scenario 1: Phishing & URL Triage** and **Scenario 2: Suspicious Execution, Share Mapping & DNS Activity on `WIN-3450`**), including SIEM log investigation, Indicators of Compromise (IOCs), verdicts, and remediation recommendations.

## Repository Contents
* `Saeed_Muqri_TryHackMe_SOC_Phishing_Reports.pdf` — Full incident reports, IOCs, verdicts, remediation steps, and log screenshots across both scenarios.

## Investigation Highlights

### Scenario 1 – Inbound Phishing & Blocked URLs
* **Alerts Reviewed:** Alerts `8814`, `8815`, `8816`, `8817`, and `8818` involving suspicious external links and blocked/monitored web activity.
* **Key Findings:** Distinguished legitimate internal HR onboarding activity (`hrconnex.thm`, alerts `8814` and `8818`) from phishing/malicious activity (`microsoftsupport.co` / `no-reply@microsoftsupport.co` in alert `8817`, alert `8815`, and blocked URL activity in alert `8816`).
* **Outcome:** Classified True Positives vs. False Positives, verified firewall blocks prevented outbound compromise, and documented mailbox/blocklist/awareness recommendations.

### Scenario 2 – Suspicious Process Execution & Post-Exploitation Triage (`WIN-3450`)
* **Alerts Reviewed:** Correlated alerts `1021` and `1022` on host `WIN-3450` involving `svchost.exe` → `taskhostw.exe` (`KEYROAMING`), `powershell.exe` launching `net.exe use Z: \\FILESRV-01\SSF-FinancialRecords`, and `Invoke-Expression` / `nslookup` queries to `*.haz4rdw4re.io` (including `8AAAAAAAAAAQ2xpZW50U9ydGZvbGlv.haz4rdw4re.io`).
* **Verdict & Severity:** **True Positive** (**Medium** severity) based on correlated process creation, network share mapping, and suspicious DNS/PowerShell command activity.
* **Key Remediation Steps:** Isolate `WIN-3450`, terminate suspicious PowerShell sessions, audit access to `\\FILESRV-01\SSF-FinancialRecords` and user `SSF\michael.ascot`, block suspicious domains, run endpoint scans, and rotate credentials if compromise is confirmed.
