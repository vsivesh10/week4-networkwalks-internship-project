
# Mediroza General Hospital – Penetration Testing Project

## Project Overview
As part of my **Week 4 Cybersecurity Internship at Networkwalks**, I completed a hands-on penetration testing project on the Mediroza General Hospital web application.

The objective was to identify security vulnerabilities, demonstrate their impact through an authorized assessment, and suggest suitable remediation measures.

## Key Activities
- Reconnaissance and directory discovery
- Username enumeration
- SQL Injection and authentication bypass
- PDF hash extraction and password recovery
- File metadata analysis
- Discovery of exposed database backups
- Vulnerability assessment and report preparation

## Tools & Technologies
- Kali Linux
- curl
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper (JTR)
- qpdf
- ExifTool
- wget

## Vulnerabilities Identified
1. Username Enumeration – Medium
2. SQL Injection Login Bypass – Critical
3. Insecure PDF Access – High
4. Weak PDF Passwords – High
5. Sensitive PDF Metadata Exposure – Medium
6. Directory Listing Misconfiguration – Critical
7. Exposed Database Backup – Critical

## Security Recommendations
- Use prepared statements to prevent SQL Injection.
- Display generic login error messages.
- Implement proper authentication and access controls.
- Use strong, unique file passwords.
- Remove sensitive metadata before sharing files.
- Disable directory listing.
- Store database backups outside publicly accessible directories.

## Learning Outcomes
- Gained practical exposure to web application penetration testing.
- Understood common authentication and database security weaknesses.
- Learned file hash analysis and metadata inspection.
- Improved vulnerability documentation and report-writing skills.

## Internship Details
- **Organization:** Networkwalks
- **Project:** Mediroza General Hospital
- **Week:** 4
- **Activity:** Penetration Testing

## ⚖️ Disclaimer
This project was conducted as part of an authorized educational security assessment provided by Networkwalks. These techniques must only be used on systems with explicit permission.
