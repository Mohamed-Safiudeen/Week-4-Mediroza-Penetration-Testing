# Week-4-Mediroza-Penetration-Testing
Authorized black-box penetration testing of Mediroza General Hospital, focusing on reconnaissance, PDF password recovery, metadata analysis, and exposed database investigation.
# Week 4 – Mediroza General Hospital | Penetration Testing

## Project Overview
As part of my cybersecurity internship at **Networkwalks**, I performed an authorized black-box penetration testing assessment of the Mediroza General Hospital website.

The five-day assessment focused on identifying exposed resources, analyzing password-protected PDF documents, examining file metadata, and investigating a publicly accessible database backup.

## Project Details
- **Organization:** Networkwalks
- **Client:** Mediroza General Hospital
- **Pentester:** Mohamed Safiudeen N
- **Batch:** B084 – Networkwalks
- **Target:** `https://medirozahospital.com`
- **Assessment Type:** Authorized Black-Box Penetration Testing
- **Duration:** 5 Days

## Objectives
1. Perform reconnaissance and gather information about the target domain.
2. Recover access to the provided password-protected PDF samples.
3. Examine document metadata and identify potential information disclosure.
4. Investigate exposed directories and analyze the discovered database backup.
5. Document findings and provide security recommendations.

## Tools Used
| Tool | Purpose |
|---|---|
| WHOIS | Domain registration information |
| Nslookup / Dig | DNS enumeration |
| cURL | HTTP header analysis |
| WhatWeb | Web technology identification |
| John the Ripper | PDF password recovery |
| ExifTool | Metadata analysis |
| QPDF | PDF decryption and inspection |
| MariaDB / MySQL | Local database analysis |
| Kali Linux | Security testing environment |

## Key Findings

### 1. Information Gathering
- Collected domain registration and DNS information.
- Identified the target server's IP address and web server technology.
- Examined `robots.txt` and `sitemap.xml`.
- Identified patient and staff portal paths.

### 2. PDF Password Recovery
- Analyzed three password-protected sample PDF documents.
- Successfully recovered their passwords using John the Ripper and the provided password-cracking tool.
- Decrypted working copies for further examination.

### 3. Metadata Analysis
- Examined PDF metadata using ExifTool.
- Identified a comment in the third document referencing a database backup stored in the `/old` directory.
- Used this clue to investigate the exposed directory.

### 4. Exposed Database Backup
- Identified a publicly accessible directory listing under `/old`.
- Discovered and downloaded `mediroza_db_backup_2019.sql`.
- Imported the backup into a local MariaDB analysis database.
- Examined the staff and shareholders tables.

**Analysis Summary:**
- Staff records examined: 30
- Shareholder records examined: 10
- Lowest recorded salary: ZAR 19,000
- Highest recorded salary: ZAR 160,000
- Average recorded salary: ZAR 67,566.67
- Total shareholder ownership: 100%

## Recommendations
- Restrict public access to backup and archive directories.
- Remove database backups from publicly accessible web locations.
- Apply proper access controls to sensitive files.
- Avoid storing internal operational clues in document metadata.
- Review web server directory listing configurations.
- Regularly audit exposed files and server configurations.

## Conclusion
This project provided practical experience in web reconnaissance, PDF password recovery, metadata investigation, exposed-resource identification, and database analysis.

The assessment demonstrated how seemingly harmless document metadata can reveal information that leads to the discovery of exposed resources.

All activities were conducted within the authorized challenge environment provided by Networkwalks.

## Disclaimer
This project was performed for educational and authorized cybersecurity training purposes. The target environment and challenge data were provided with permission. No unauthorized systems were accessed.

---

**Internship:** Networkwalks  
**Week:** 04  
**Project:** Mediroza General Hospital – Penetration Testing
