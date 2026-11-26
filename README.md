 <div align="center">

# 🔐 Week 4 — Web Application Penetration Testing
### Mediroza General Hospital — Web Infrastructure Reconnaissance & Security Assessment

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Week-04-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Batch-B084C-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/NetworkWalks-Academy-0070C0?style=flat-square&labelColor=000000" />
</p>

## 📌 Overview

This Week 4 project was completed as part of the NetworkWalks Academy Cybersecurity Training Program (Batch B084C). The assessment focused on black-box reconnaissance and a limited security assessment of Mediroza General Hospital's web infrastructure.

The practical work involved domain and DNS enumeration, HTTP service inspection, web technology fingerprinting, network port scanning, and metadata analysis of a PDF document available through the patient portal.

## 🎯 Objectives

- Perform domain registration and DNS reconnaissance.
- Identify web server technologies and HTTP response behaviour.
- Enumerate exposed network services and commonly used ports.
- Examine metadata and encryption properties of patient-portal PDF documents.
- Identify potential security risks and assess their impact.
- Document findings and recommend appropriate security improvements.

## 🛡️ Scope & Ethical Use

The assessment was conducted as an educational exercise against the assigned training target. My independently performed testing was limited to passive and low-impact reconnaissance, a top-100 TCP port scan, and PDF metadata analysis.

Collaborator-reported findings are separately identified as unverified. No confidential patient, employee, or shareholder information is included in this repository.

## 🧰 Tools & Technologies

- **Kali Linux:** Penetration-testing environment.
- **WHOIS:** Domain registrar and registration information.
- **Dig:** DNS A, MX, and NS record enumeration.
- **cURL:** HTTP response headers and server behaviour.
- **WhatWeb:** Web server and technology fingerprinting.
- **Nmap:** Limited TCP port and service discovery.
- **ExifTool:** PDF metadata and encryption analysis.

## 🔎 Key Activities

1. **Domain Reconnaissance:** Retrieved registrar information, domain registration dates, name servers, and registrant privacy status using WHOIS.
2. **DNS Enumeration:** Identified the target IP address and examined MX and NS records using Dig.
3. **HTTP Inspection:** Retrieved HTTP response headers and reviewed server response behaviour using cURL.
4. **Technology Fingerprinting:** Identified LiteSpeed web server technology and hosting information using WhatWeb.
5. **Network Scanning:** Performed a limited top-100 TCP port scan using Nmap to identify reachable services.
6. **PDF Metadata Analysis:** Examined a patient-portal PDF using ExifTool to identify its encryption method and document permissions.

## 📊 Findings & Vulnerabilities

### F-01: Domain and Registrar Information Disclosure
- **Severity:** Informational
- **Status:** Confirmed
- **Finding:** WHOIS revealed domain registration information, registrar details, registration dates, and name-server configuration.
- **Impact:** Provides publicly available infrastructure information that may assist reconnaissance. Registrant privacy protection was enabled and is not itself a vulnerability.

### F-02: Multiple Exposed Network Services
- **Severity:** Low–Medium
- **Status:** Confirmed
- **Finding:** The limited Nmap scan identified several reachable TCP services, including FTP, SMTP, DNS, HTTP, HTTPS, POP3, and IMAP-related ports. A number of other scanned ports were filtered.
- **Impact:** An unnecessarily broad network service footprint can increase the attack surface and maintenance requirements.
- **Recommendation:** Disable unnecessary services, restrict access through firewall rules, and ensure exposed services are securely configured and updated.

### F-03: Server and Technology Disclosure
- **Severity:** Informational
- **Status:** Confirmed
- **Finding:** HTTP headers and WhatWeb output disclosed LiteSpeed web server technology and hosting information.
- **Impact:** Technology disclosure can help an attacker identify the underlying infrastructure, although it does not independently establish an exploitable vulnerability.
- **Recommendation:** Suppress or generalise server-version banners where practical and keep server software updated.

### F-04: Password-Protected Patient Portal PDF Documents
- **Severity:** Low
- **Status:** Confirmed
- **Finding:** Metadata analysis using ExifTool confirmed that a downloaded patient-portal PDF used Standard V2.3 (128-bit) PDF encryption and was password protected.
- **Impact:** The encryption method and password strength determine the document's actual level of protection. Password strength was not evaluated in my assessment.
- **Recommendation:** Prefer modern AES-256 PDF encryption where supported and use strong, unique passwords distributed through a separate secure channel.

### F-05: Reported SQL Error / Portal Access Behaviour
- **Severity:** High (provisional)
- **Status:** Reported — Not Independently Verified
- **Finding:** SQL-error behaviour and portal-access concerns were reported by a collaborator.
- **Impact:** If confirmed, unsafe input handling or access-control weaknesses could expose application functionality or sensitive information.
- **Recommendation:** Independently validate the issue in an authorised test environment, use parameterised queries, implement server-side access controls, and suppress detailed database errors.

### F-06: Reported Database Backup Exposure
- **Severity:** High (provisional)
- **Status:** Reported — Not Independently Verified
- **Finding:** A collaborator reported an exposed database backup containing staff and shareholder information. This exposure was not independently confirmed through my own testing.
- **Impact:** A genuinely exposed backup could disclose confidential employee and financial information.
- **Recommendation:** Store backups outside the public web root, enforce strict access controls, encrypt backup files, and investigate any suspected exposure.

## 🔐 Recommendations

- Minimise externally exposed network services.
- Keep web server software and network services updated.
- Reduce unnecessary server and technology information disclosure.
- Use modern PDF encryption and strong document passwords.
- Apply parameterised SQL queries and secure input validation.
- Enforce server-side authorisation for restricted documents.
- Store database backups securely outside publicly accessible directories.
- Retest reported security issues before assigning confirmed vulnerability status.

## 🧠 What I Learned

This practical strengthened my understanding of web infrastructure reconnaissance, DNS enumeration, HTTP analysis, technology fingerprinting, network service discovery, and document security. I also gained experience using Kali Linux tools and organising technical evidence into a structured penetration-testing report.

It reinforced the importance of distinguishing confirmed findings from reported issues, assessing security risks accurately, and following responsible testing practices.

## 🔗 Resources

- [Kali Linux](https://www.kali.org/)
- [Nmap](https://nmap.org/)
- [WhatWeb](https://github.com/urbanadventurer/WhatWeb)
- [ExifTool](https://exiftool.org/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

## 👤 Author

**Krrish Sachin Kathe**

Cybersecurity Intern  
NetworkWalks Academy — Batch B084C

**Assessment:** Week 4 Practical Project  
**Date:** 26 November 2026
