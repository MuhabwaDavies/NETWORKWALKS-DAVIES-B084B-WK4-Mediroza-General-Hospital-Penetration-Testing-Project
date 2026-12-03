# Mediroza General Hospital – Penetration Testing Project


## Project Overview

This project involved conducting a **Black-Box Penetration Testing and Vulnerability Assessment** against Mediroza General Hospital as part of the NetworkWalks Week 4 cybersecurity training.

The assessment focused on identifying web application vulnerabilities, investigating unauthorized information exposure, analysing encrypted documents, and documenting security weaknesses with appropriate remediation recommendations.

| Project Detail | Description |
|---|---|
| Client | Mediroza General Hospital |
| Project Type | Black-Box Penetration Testing |
| Target | `https://medirozahospital.com` |
| Duration | 5 Days |
| Training Provider | NetworkWalks |
| Batch | B084B |

## Project Objectives

- Identify exposed directories and potential attack surfaces.
- Assess authentication mechanisms and web application security.
- Investigate vulnerabilities affecting access to sensitive documents.
- Analyse PDF encryption and document metadata.
- Identify exposed database backups and sensitive information.
- Prepare a professional penetration testing report.

## Assessment Methodology

### 1. Initial Access & Reconnaissance

- Conducted web reconnaissance using publicly accessible resources.
- Identified exposed directories and application entry points.
- Investigated authentication weaknesses, including username enumeration.
- Identified SQL injection vulnerabilities affecting the login mechanism.
- Successfully accessed the patient portal and retrieved three PDF reports within the authorized scope.

### 2. PDF Encryption Analysis

- Generated PDF hashes using the NetworkWalks Hash Calculator.
- Analysed password protection on the retrieved documents.
- Used the NetworkWalks Password Cracker and supplied wordlists.
- Applied alternative wordlist analysis where initial attempts were unsuccessful.
- Successfully recovered access to all three PDF documents.
- Used QPDF to create an unlocked working copy for further analysis.

### 3. Deep Reconnaissance & Data Exposure

- Examined PDF metadata using ExifTool.
- Identified information within document metadata that pointed to an old database backup.
- Correlated metadata evidence with previously discovered directories.
- Identified directory listing misconfiguration.
- Retrieved and analysed an exposed SQL database backup.
- Examined staff records, monthly salaries, and shareholder information.
- Correlated the metadata evidence with information contained in the database.

### 4. Penetration Testing Report

Documented seven security findings and classified them according to their risk levels.

| No. | Identified Vulnerability | Risk Level |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Login Bypass | Critical |
| 3 | Exposure of Encrypted Patient Reports | High |
| 4 | Weak PDF Password Protection | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Exposed Database Backup Directory | Critical |
| 7 | Confidential Staff and Shareholder Information Exposure | Critical |

## Tools & Technologies Used

| Tool | Application |
|---|---|
| Kali Linux | Penetration testing environment |
| cURL | Web reconnaissance |
| Web Browser | Application assessment |
| NetworkWalks Hash Calculator | PDF hash extraction |
| NetworkWalks Password Cracker | Password recovery analysis |
| John the Ripper (JTR) wordlist | Password analysis |
| QPDF | PDF decryption and document preparation |
| ExifTool | Metadata analysis |
| ChatGPT | SQL data organisation and analysis |

## Security Recommendations

The assessment identified several areas requiring security improvements:

- **Authentication Security:** Implement consistent login error messages to prevent username enumeration.
- **SQL Injection Prevention:** Implement prepared statements and parameterised queries.
- **Document Protection:** Enforce proper access controls for sensitive PDF reports.
- **Password Security:** Use strong, unique passwords for encrypted documents.
- **Metadata Protection:** Remove sensitive metadata before distributing documents.
- **Directory Security:** Disable directory listing on web server directories.
- **Database Security:** Remove exposed backups and store database files outside publicly accessible directories.

## Key Skills Demonstrated

- Black-box penetration testing
- Web application reconnaissance
- Vulnerability assessment
- Authentication security analysis
- SQL injection identification
- PDF encryption analysis
- Digital evidence and metadata analysis
- Database analysis
- Sensitive information exposure assessment
- Risk classification and remediation
- Technical documentation and reporting

## Project Evidence & Screenshots


### 1. Initial Reconnaissance

![Initial Reconnaissance](Initial%20access%20RECON.png)

### 2. Username Enumeration

![Username Enumeration](username%20enumeration.png)

### 3. SQL Injection Vulnerability

![SQL Injection Vulnerability](SQL%20Vulnerability.png)

### 4. Successful Authentication Assessment

![SQL Injection Assessment](SQL%20Injection%202%20success.png)

### 5. PDF Hash Analysis

![PDF Hash Analysis](HASH%20calculator%201.png)

### 6. PDF Encryption Analysis

![PDF Analysis](report%202%20passw%20cracked.png)

### 7. Metadata Investigation

![Metadata Investigation](exiftool%20on%20report%203%20%7BDEEP%20RECONNAISSANCE%7D.png)

### 8. Mediroza Shareholder Sheet

![Mediroza Shareholder Sheet](MEDIROZA%20SHAREHOLDER%20SHEET.png)

### 9. Staff Sheet

![Mediroza Staff Sheet](MEDIROZA%20STAFF%20SHEET.png)


## Key Learning Outcomes

This project strengthened my practical understanding of web application security and demonstrated how multiple security weaknesses can be interconnected.

One of the most important lessons was understanding how seemingly minor issues, such as exposed metadata or directory listing, can contribute to significant information disclosure.

It also reinforced the importance of systematic reconnaissance, evidence correlation, vulnerability prioritisation, and effective security remediation.

## Project Deliverables

The final deliverable was a structured penetration testing report containing:

- Assessment scope and methodology.
- Documented vulnerabilities and supporting evidence.
- Risk ratings for identified weaknesses.
- Findings from all four assessment milestones.
- Practical recommendations and remediation strategies.

---

**Disclaimer:** This project was conducted as an authorised educational exercise under the scope provided by NetworkWalks. All activities were limited to the approved assessment environment. Never conduct security testing against systems without explicit written permission from their owners.

**Training:** NetworkWalks | Week 4 | Batch B084B
# *Author:* MUHABWA DAVIES
