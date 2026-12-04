# Week4_Internship_Task_NetworkWalks
🔐 Web Application Penetration Testing – Mediroza General Hospital

NETWORKWALKS Cybersecurity Program | Week 4

A practical web application penetration testing exercise conducted using Kali Linux as part of my Cybersecurity and Ethical Hacking Program at Networkwalks.

This project focused on identifying authentication vulnerabilities, analyzing password-protected PDF documents, performing metadata investigation and discovering exposed database backup information.

---

📌 Project Overview

The objective of this exercise was to assess the security of the Mediroza General Hospital training environment and understand how multiple security weaknesses can be connected during a penetration testing assessment.

The practical work was divided into four milestones:

1. Initial Access
2. PDF Password Cracking
3. Deep Reconnaissance
4. Penetration Testing Report

Through these activities, I explored how weaknesses in authentication, document security, metadata handling and backup management can expose sensitive organizational information.

🎯 Objectives

- Identify publicly discoverable directories and application entry points.
- Examine authentication weaknesses and SQL injection.
- Analyze password-protected PDF documents.
- Extract PDF hashes and evaluate password strength.
- Investigate document metadata using ExifTool.
- Identify exposed database backup files.
- Analyze database records and understand their security implications.
- Document vulnerabilities and recommend appropriate remediation measures.

🛠️ Tools & Technologies

Tool| Purpose
Kali Linux| Penetration testing environment
Firefox| Web application assessment
curl| HTTP requests and reconnaissance
Networkwalks Hash Calculator| PDF hash extraction
Networkwalks Password Cracker| Password strength assessment
qpdf| PDF decryption
ExifTool| Document metadata analysis
wget| Downloading the exposed backup file
ChatGPT| SQL data interpretation and documentation

🔍 Activities Performed

1. Initial Access & Web Application Testing

- Examined the target's "robots.txt" file.
- Identified application directories and the patient portal.
- Tested login functionality and identified username enumeration.
- Observed SQL injection through database error responses.
- Demonstrated the authentication weakness in the authorized training environment.
- Accessed the patient portal and identified three PDF reports.

Key Learning: Authentication weaknesses and improper handling of user input can expose restricted application functionality.

2. PDF Password Cracking

- Downloaded the three PDF reports available in the training portal.
- Extracted password-protected PDF hashes using the Networkwalks Hash Calculator.
- Tested the hashes using the Networkwalks Password Cracker.
- Successfully recovered passwords for the first two reports using the built-in wordlist.
- Used an instructor-provided JTR wordlist when the initial attempt failed on the third report.
- Decrypted the third PDF using qpdf.

Command used to decrypt the third PDF:

qpdf --password='<REDACTED>' --decrypt patient_report_3.pdf report3_open.pdf

Key Learning: Password complexity and appropriate encryption practices are important for protecting confidential documents.

3. Deep Reconnaissance & Metadata Analysis

- Examined the decrypted PDF using ExifTool.
- Identified metadata containing an author reference and a comment about a database backup.
- Connected the metadata information with the previously discovered "/old/" directory.
- Identified directory listing enabled on the exposed folder.
- Retrieved the database backup file for analysis.
- Examined the SQL backup and interpreted the staff and shareholders tables.
- Connected the metadata clue with the corresponding staff record.

Tools and commands:

exiftool report3_open.pdf

wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql

Key Learning: Metadata can unintentionally disclose internal information, while publicly accessible backups can expose confidential organizational records.

4. Vulnerability Assessment & Reporting

Documented the identified security issues and their potential impact.

No.| Finding| Risk
1| Username Enumeration| Medium
2| SQL Injection Login Bypass| Critical
3| Unauthorized Access to PDF Reports| High
4| Weak PDF Passwords| High
5| Sensitive PDF Metadata Exposure| Medium
6| Exposed Backup Directory| Critical
7| Confidential Database Information Exposure| Critical

📊 Key Security Recommendations

- Implement parameterized SQL queries and prepared statements.
- Use consistent authentication error messages.
- Strengthen authentication and session management.
- Restrict access to confidential PDF documents.
- Use strong and unique document passwords.
- Remove sensitive metadata before distributing documents.
- Disable directory listing on web server directories.
- Store database backups outside the publicly accessible web root.
- Apply appropriate access controls and encryption to database backups.
- Regularly review web application security configurations.

📚 Skills Gained

- Web Application Penetration Testing
- Web Reconnaissance
- Authentication Vulnerability Assessment
- SQL Injection Identification
- PDF Security Analysis
- Password Hash Extraction
- Wordlist-based Password Testing
- Metadata Investigation
- Database Backup Exposure Analysis
- Vulnerability Assessment and Reporting

🎓 Learning Outcome

This practical exercise helped me understand how multiple security weaknesses can form a chain of exposure within a web application.

I gained hands-on experience with web application testing, PDF security analysis, metadata investigation and database exposure assessment.

It also improved my ability to analyze technical evidence, connect individual findings and document security risks with appropriate remediation recommendations.

---

⚠️ Disclaimer

This repository documents an educational penetration testing exercise conducted as part of the Networkwalks Cybersecurity Program.

All testing was performed within the authorized training environment. The techniques demonstrated here must not be used against systems without explicit permission from their owners.

Confidential patient information, passwords and database backup contents are intentionally excluded from this public repository.

---

Program: Networkwalks Cybersecurity & Ethical Hacking Program
Week: 04
Student: Mohammed Riyaan
Batch: B084-Networkwalks
