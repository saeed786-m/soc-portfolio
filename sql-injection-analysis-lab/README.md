# SQL Injection Lab Journal & Remediation Notes

Lab journal documenting hands-on investigation of SQL injection mechanics—covering authentication bypass, column enumeration, `UNION`-based data extraction, blind SQLi concepts, and defensive mitigations—completed on **22 April 2026** via the TryHackMe SQL Injection Lab.

## Repository Contents
* `Saeed_Muqri_SQL_Injection_Lab_Journal.pdf` — Complete lab journal covering walkthroughs, query/payload analysis, concept examples, defensive perspective, and lessons learned.

## Lab Highlights
* **Authentication Bypass & Boolean Logic:** Tested query manipulation (`' OR '1'='1` and `admin' OR 1=1--`) to observe how unsanitized input alters query evaluation and bypasses login checks.
* **Column Discovery & `UNION`-Based Extraction:** Identified column counts (`'UNION SELECT 1,2,3--`) and practiced extracting data and schema metadata (`information_schema.tables`, `information_schema.columns`, and `GROUP_CONCAT`) when column counts align.
* **Blind SQLi & Defensive Perspective:** Documented boolean/time-based blind SQLi concepts alongside defensive controls including parameterized queries (`?`), strict input validation, least-privilege database access, and query/input monitoring.
