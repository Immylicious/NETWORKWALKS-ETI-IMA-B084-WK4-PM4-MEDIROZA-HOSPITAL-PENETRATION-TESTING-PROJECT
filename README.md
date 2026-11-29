
# Mediroza General Hospital | Penetration Testing Project

> **Networkwalks Cybersecurity Training — Week 4 | Batch B084**  
> **Assessment:** Authorized, controlled educational penetration test  
> **Target:** Mediroza General Hospital (training target)  
> **Tester:** Eti-Ima Imo Ebisoh  
> **Date:** 29 November 2026

---

## Project Overview

This project documents an authorized penetration-testing assessment of the Mediroza General Hospital training website. The assessment covered reconnaissance, retrieval and assessment of three designated patient-report PDF files, document metadata review, and investigation of a legacy database backup exposure.

The project was conducted within the controlled educational environment provided by Networkwalks and was organised around four milestones.

| Milestone | Objective | Outcome |
|---|---|---|
| **M1 — Initial Access** | Reconnaissance and retrieval of three designated patient-report PDFs | Three report files were retrieved during the assessment. |
| **M2 — Data Extraction** | Assess and recover access to the protected PDF files | Access to all three PDFs was recovered and their contents reviewed. |
| **M3 — Critical Data Exposure** | Investigate document metadata and review staff and shareholder data | A legacy SQL backup was found accessible without authentication and analysed. |
| **M4 — Reporting** | Produce a detailed penetration-testing report | Findings, evidence, risk ratings and remediation recommendations were consolidated. |

---

## 01. Executive Summary

An authorised penetration-testing assessment was conducted against the Mediroza General Hospital training website. The assessment focused on identifying exposed web resources, retrieving three designated patient-report PDF files, assessing their file protection, and investigating a further exposure indicated by document metadata.

The assessment identified a publicly accessible legacy directory containing a database backup. The backup was downloadable without authentication and contained staff records, including salary information, and shareholder records. Metadata extracted from one of the recovered PDF reports provided an indicator that led to the discovery of the exposed legacy backup.

The engagement also confirmed retrieval of three patient-report PDFs and recovery of access to their contents during the assessment. These observations demonstrate weaknesses involving access controls, sensitive information exposure, legacy-file handling and document metadata.

### Key Findings

| Finding | Severity | Summary |
|---|---|---|
| Publicly accessible legacy database backup | **Critical** | A SQL backup containing staff salary and shareholder records was accessible without authentication. |
| Patient-report file protection | **High** | Three patient-report PDFs were retrieved and access to their contents was recovered. |
| Sensitive document metadata | **Medium** | Document metadata contributed to the discovery of the legacy database backup. |

*Severity ratings are based on the observed exposure and potential impact.*

---

## 02. Scope and Methodology

### Scope and Authorisation

Written permission was granted for the assessment within the Networkwalks controlled educational environment. Testing was limited to the target domain and activities specified in the project brief.

- **Target:** Mediroza General Hospital training website
- **Assessment type:** Authorised educational penetration test
- **Testing constraints:** No social engineering or denial-of-service testing.

### Assessment Objectives

- Conduct reconnaissance against the target website.
- Identify exposed resources and application entry points.
- Retrieve the three designated patient-report PDFs.
- Assess the protection of the retrieved PDF files.
- Examine document properties for indicators of further exposure.
- Review the exposed database backup for staff salary and shareholder information.
- Document findings, evidence, risks and remediation recommendations.

### Tools Used

| Tool | Purpose |
|---|---|
| `curl` | HTTP requests and response-header review |
| WhatWeb | Web-technology identification |
| `dig` / `whois` | DNS and domain-registration information |
| `wget` | Retrieval of an exposed resource during the assessment |
| ExifTool | Document metadata inspection |
| `pdfinfo` | PDF document-property review |
| `qpdf` | PDF validation and handling of password-protected documents |
| John the Ripper | Password-recovery testing |
| `sha256sum` | Hash generation for the downloaded database file |
| `grep` | Text search and database-structure review |

### Methodology

The assessment followed a milestone-based workflow:

1. Reconnaissance and review of exposed website resources.
2. Retrieval of the designated PDF reports.
3. Examination of PDF protection and recovery of access.
4. Inspection of document metadata.
5. Investigation of the legacy directory and database backup.
6. Review of database structure and summarisation of records.
7. Documentation of findings and recommendations.

### Limitations

This report reflects observations and evidence available from the authorised educational assessment. It does not represent a full audit of the hospital's infrastructure, internal network, hosting provider or all application functionality.

Metadata alone does not establish attribution to a particular individual. The SHA-256 hash identifies the downloaded copy and does not independently establish that the copy is identical to a server-side original.

---

## 03. Findings and Proof of Exploitation

# Milestone 1 (M1) — Initial Access

### Reconnaissance

The website was reviewed using HTTP requests and web-technology identification. The website's `robots.txt` file listed paths associated with patient, staff and legacy resources.

Review of the patient-related directory revealed exposed application resources, including a reports directory, download and login-related PHP files, a portal file and an error-log file. Direct access to the reports directory returned a forbidden response.

### Evidence
<img width="952" height="960" alt="Screenshot 2026-11-25 212448" src="https://github.com/user-attachments/assets/38e9fbaf-c653-4855-a481-2fcda6d99464" />


*Figure 1. Reconnaissance results and exposed application resources.*

### Retrieval of Patient Report Files

During the authorised assessment, the three designated patient-report PDF files were retrieved and retained for the subsequent file-protection assessment.

### Evidence

<img width="942" height="843" alt="Screenshot 2026-11-25 214908" src="https://github.com/user-attachments/assets/a8faeb66-0bd4-4e16-8c3e-791ca815acb6" />

*Figure 2. Evidence of retrieval of the designated patient-report files.*

---

# Milestone 2 (M2) — Data Extraction

The three retrieved PDF files were examined to identify their protection mechanisms. Password-recovery testing was conducted against the downloaded files.

Access to all three files was successfully recovered and their contents could be opened and reviewed.

The third report was subjected to additional validation and document-property inspection. `qpdf` was used to validate and produce an unlocked working copy for metadata review.

### Evidence

<img width="1912" height="978" alt="Screenshot 2026-11-25 220724" src="https://github.com/user-attachments/assets/ed15bb33-f7c0-4879-937d-8edbc89f9e91" />

<img width="1918" height="961" alt="Screenshot 2026-11-25 221046" src="https://github.com/user-attachments/assets/f855e6e2-9aa7-4de4-8814-9aa6fd968445" />

<img width="1918" height="1008" alt="Screenshot 2026-11-27 220444" src="https://github.com/user-attachments/assets/5098b3be-2f24-4a4d-b05c-342be6467d11" />


*Figure 3. Evidence of successful access to recovered PDF report contents.*

The original files and working copies were retained separately during the assessment.

---

# Milestone 3 (M3) — Critical Data Exposure

### Metadata Disclosure

Inspection of the unlocked working copy of the third PDF revealed a document metadata comment that referenced the location of a legacy database backup.

The metadata disclosure provided an indicator that directed the assessment toward further investigation of an exposed legacy directory.

### Evidence

<img width="952" height="960" alt="Screenshot 2026-11-25 212448" src="https://github.com/user-attachments/assets/6dc52938-bbc3-41f7-ab2d-1a69373fbb44" />


*Figure 4. Document metadata analysis identifying an indicator of further exposure.*

### Publicly Accessible Database Backup

Following the metadata investigation, a legacy directory was examined within the permitted scope.

A database backup was found available for download without authentication. The file was successfully retrieved during the authorised assessment.

### Evidence

<img width="971" height="1007" alt="Screenshot 2026-11-27 233433" src="https://github.com/user-attachments/assets/0fa0cd00-7cff-420f-a9e0-355de9ddfa76" />


<img width="1080" height="917" alt="Screenshot 2026-11-27 233453" src="https://github.com/user-attachments/assets/12707f6b-02cd-4880-934d-2aec21468959" />

*Figure 5. Evidence of the publicly accessible legacy database backup.*

### Database Contents

Review of the downloaded SQL file identified two tables containing sensitive information:

- **Staff table:** Included employee names, job titles, departments, contact details, national identifiers, monthly salaries and joining dates.
- **Shareholders table:** Included shareholder names, percentage ownership, shares held and share class.

The requested analysis was performed using the downloaded dataset. Personal identifiers and individual contact details are not reproduced in this public report.

### Staff Salary Summary

| Metric | Observed Value |
|---|---:|
| Staff records reviewed | 30 |
| Total monthly payroll | R2,027,000 |
| Highest monthly salary | R160,000 |
| Lowest monthly salary | R19,000 |
| Average monthly salary | R67,566.67 |
| Median monthly salary | R45,000 |

### Shareholder Summary

The shareholder table contained 10 records, representing a total of 100% ownership and 1,000,000 shares.

The records included ownership percentages, share counts and share-class information.

### Evidence

<img width="1080" height="917" alt="Screenshot 2026-11-27 233453" src="https://github.com/user-attachments/assets/17b61466-c063-43e9-aff6-ae37e4fd0a32" />


*Figure 6. Database structure and summary evidence.*

### File Integrity

A SHA-256 hash was generated for the downloaded database backup to identify the retained copy.

**SHA-256:**

```text
15d8b49ae104b073d5b0a7289189bdc3940bbab96168e9bdac882ac59feed257
```

This hash serves as a fingerprint of the downloaded file retained during the assessment.

---

# Milestone 4 (M4) — Reporting

The findings from M1, M2 and M3 were consolidated into this penetration-testing report, including the observed exposures, evidence, severity ratings and remediation recommendations.

---

## 04. Risk Rating

| Finding | Severity | Justification |
|---|---|---|
| Publicly accessible legacy SQL backup | **Critical** | Sensitive staff salary and shareholder information was accessible without authentication. |
| Retrieval and recovery of patient-report files | **High** | Three patient-report files were retrieved and access to their contents was recovered during the assessment. |
| Sensitive metadata disclosure | **Medium** | A metadata disclosure contributed to the discovery of the legacy database backup. |

---

## 05. Recommendations and Remediation

### Finding 1 — Publicly Accessible Legacy SQL Backup

1. Remove the database backup from the publicly accessible web directory and confirm that no duplicate copies remain exposed.
2. Store backups outside the web root and restrict access to authorised administrators and approved backup processes.
3. Review hosting-server access controls and directory configuration to prevent directory browsing and direct access to sensitive files.
4. Rotate or reset credentials and review access logs for possible unauthorised access or download.
5. Establish a retention and secure-disposal policy for legacy backup files.
6. Review other web-accessible backups, archives, error logs and obsolete directories for similar exposure.

### Finding 2 — Patient-Report File Protection

1. Review the access-control mechanism governing patient-report retrieval and enforce authentication and authorisation checks server-side.
2. Ensure patient-report files are not stored in public directories and use controlled download handlers or private storage.
3. Use robust password and encryption controls where file-level protection is required; avoid relying on easily recoverable passwords as the sole security measure.
4. Review logs for report access and downloads, and assess whether the exposure requires incident-response or privacy procedures.

### Finding 3 — Sensitive Metadata Disclosure

1. Remove operational comments, internal paths and other sensitive metadata from documents before release.
2. Apply a document-sanitisation process to PDFs and other files generated or published by the organisation.
3. Review templates and document-generation systems for metadata that may reveal internal users, infrastructure paths or operational notes.
4. Educate staff on document metadata and establish a document-publication review process.

---

## Conclusion

The authorised assessment identified material weaknesses involving retrieval of patient-report files, file protection, document metadata and exposure of a legacy SQL database backup.

The database exposure represents the most significant observed risk because it made sensitive staff and shareholder information available without authentication.

The hospital should prioritise the removal and protection of exposed backups, review the affected access controls, and apply the remediation measures outlined in this report.

---

## Disclaimer

This project was conducted within an authorised, controlled educational environment as part of the Networkwalks cybersecurity training programme. The target was approved for testing within the project scope.

The techniques and findings documented here must not be applied to systems without explicit permission from their owners.

---

## Author

**Eti-Ima Imo Ebisoh**

Cybersecurity Training Participant — Networkwalks, Batch B084

[LinkedIn](https://www.linkedin.com/in/eti-ima-imo-ebisoh-03b56b2a34)

---

## Project Information

- **Programme:** Networkwalks Cybersecurity Training
- **Project:** Mediroza General Hospital Penetration Testing
- **Week:** 04
- **Batch:** B084
- **Report type:** Educational penetration-testing assessment
