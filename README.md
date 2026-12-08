# SOC Analyst Portfolio

## Cloudora Phishing & Account Compromise Investigation (`CLD-IR-0002`)
* **What I did:** Investigated a payroll-themed phishing campaign (`CLD-IR-0002`) across email headers, mail message trace logs, and Entra ID sign-in logs.
* **Key findings:** Identified phishing variants and lookalike portal activity, cleared a forwarded marketing newsletter as legitimate, separated clickers from credential submitters, confirmed two compromised accounts accessed from Amsterdam (`198.18.7.200`), and documented NIST-ordered response steps.
* **Files:** See the `Cloudora-investigation` folder for the investigation screenshots and incident report artifacts.

## TryHackMe SOC Simulator – Phishing & Post-Exploitation Reports
* **What I did:** Investigated two SOC Simulator scenarios using SIEM logs, covering inbound phishing/URL alerts (`8814`–`8818`) and correlated endpoint, PowerShell, network share mapping (`\\FILESRV-01\SSF-FinancialRecords`), and DNS (`*.haz4rdw4re.io`) activity on `WIN-3450` (`1021`/`1022`).
* **Key findings:** Separated legitimate internal HR onboarding activity (`hrconnex.thm`) from phishing/malicious activity (`microsoftsupport.co` and blocked URLs), verified firewall blocks prevented outbound compromise, and classified `WIN-3450` as a True Positive (Medium severity).
* **Files:** See the `tryhackme-soc-phishing` folder for `README.md` and `Saeed_Muqri_TryHackMe_SOC_Phishing_Reports.pdf`.

## SQL Injection Lab Journal & Remediation Notes
* **What I did:** Completed and documented a hands-on SQL injection lab (`22 April 2026`) analyzing authentication bypass, column enumeration, `UNION`-based extraction, schema discovery, and defensive controls.
* **Key findings:** Demonstrated how unsanitized input enables login bypass (`' OR '1'='1`, `admin' OR 1=1--`) and data/schema extraction (`UNION SELECT`, `information_schema`, `GROUP_CONCAT`), and documented mitigations using parameterized queries (`?`), input validation, least privilege, and monitoring.
* **Files:** See the `sql-injection-analysis-lab` folder for `README.md` and `Saeed_Muqri_SQL_Injection_Lab_Journal.pdf`.

## Core Skills & Training
* **SOC & Investigation:** Alert triage, log correlation, timeline reconstruction, IOC identification, verdict & severity justification, remediation reporting, and SQL injection/query security fundamentals.
* **Tools & Platforms:** Elastic / Kibana, Splunk, Microsoft Defender, threat intelligence fundamentals, Python, `n8n`, GitHub.
* **Education & Training:** Cybersecurity Bootcamp at **Zaio Institute of Technology**, security/compliance/identity training via **YES AI Skills**, and ongoing preparation for **CompTIA Security+**.
