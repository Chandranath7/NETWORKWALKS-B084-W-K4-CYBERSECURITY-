# NETWORKWALKS-B084-W-K4-CYBERSECURITY
🛡️ NetworkWalks Cybersecurity Training – Week 4

Black-Box Penetration Testing & Vulnerability Assessment

"Cybersecurity" (https://img.shields.io/badge/Domain-Cybersecurity-blue)
"Assessment" (https://img.shields.io/badge/Activity-Black--Box%20Testing-orange)
"Severity" (https://img.shields.io/badge/Overall%20Risk-CRITICAL-red)
"Training" (https://img.shields.io/badge/Training-Week%204-success)

---

📌 Project Overview

This repository documents the practical knowledge and technical activities covered during Week 4 of Cybersecurity Training at NetworkWalks.

The case study focuses on the concepts of Black-Box Penetration Testing, Web Application Security, Vulnerability Identification, Risk Assessment, and Security Remediation.

Black-box penetration testing is a security assessment methodology in which an application or system is evaluated from an external attacker's perspective, without prior knowledge of its internal architecture, source code, or infrastructure.

The objective is to understand how publicly accessible services and web applications may expose security weaknesses and how these vulnerabilities can affect an organisation's confidentiality, integrity, and availability.

This assessment documents six security findings, their potential impact, severity classification, and recommended remediation measures.

«Note: This repository presents a training case study and documents the findings provided in the reference assessment. It does not independently verify the vulnerabilities or claim that exploitation was performed.»

---

🎯 Objectives

The primary objectives of this case study are:

- Understand the fundamentals of black-box penetration testing.
- Learn DNS enumeration and network service discovery.
- Identify information disclosure through publicly accessible resources.
- Understand SQL injection and authentication bypass vulnerabilities.
- Analyse weaknesses in PDF password protection.
- Recognise the risks associated with exposed database backups.
- Evaluate security risks involving legacy and administrative resources.
- Classify vulnerabilities according to their severity.
- Understand the CIA Triad and its relationship to application security.
- Recommend appropriate security controls and remediation strategies.
- Develop professional vulnerability assessment documentation skills.

---

🔍 Security Assessment Findings

The reference assessment documented six security findings.

ID| Security Finding| Severity
F1| DNS and Network Service Discovery| 🟢 Low
F2| Information Disclosure through robots.txt| 🟡 Medium
F3| SQL Injection and Authentication Bypass| 🔴 Critical
F4| Weak PDF Password Protection| 🟠 High
F5| Exposed Legacy Database Backup| 🔴 Critical
F6| Exposed Legacy and Administrative Resources| 🟡 Medium

F1 – DNS and Network Service Discovery

Severity: 🟢 Low

Description:

DNS enumeration and network service discovery are reconnaissance techniques used to gather information about an externally accessible infrastructure.

DNS records can reveal information about domain configurations, subdomains, mail servers, and other network-related services.

Service discovery helps identify which network services are exposed and potentially accessible from external networks.

Potential Security Impact:

- Exposure of infrastructure-related information.
- Identification of publicly accessible services.
- Increased visibility into the organisation's external attack surface.
- Potential assistance to attackers during further reconnaissance.

Recommended Remediation:

- Review publicly exposed DNS records.
- Remove unnecessary or outdated DNS entries.
- Restrict access to services that do not require public exposure.
- Disable unnecessary network services.
- Monitor DNS configurations periodically.

---

F2 – Information Disclosure Through robots.txt

Severity: 🟡 Medium

Description:

The "robots.txt" file is used to provide web crawlers with instructions regarding which website paths should or should not be crawled.

However, sensitive directory names or internal resource paths mentioned in this file may reveal information about the website's structure.

It is important to understand that "robots.txt" is publicly accessible and does not provide an authentication or access-control mechanism.

Potential Security Impact:

- Disclosure of hidden directory names.
- Exposure of administrative resource paths.
- Identification of potentially sensitive application locations.
- Assistance to attackers during information gathering.

Recommended Remediation:

- Avoid including sensitive resource paths in publicly accessible files.
- Implement proper server-side authentication.
- Restrict access to administrative directories.
- Review website configuration files periodically.
- Ensure that sensitive resources are not publicly accessible.

---

F3 – SQL Injection and Authentication Bypass

Severity: 🔴 Critical

Description:

SQL Injection is a web application vulnerability that occurs when untrusted user input is incorporated into SQL queries without proper validation or parameterisation.

An attacker may manipulate database queries by supplying specially crafted input.

In vulnerable applications, this can potentially affect authentication mechanisms and allow unauthorised access.

Authentication bypass occurs when an application fails to correctly verify the identity or permissions of a user.

Potential Security Impact:

- Unauthorised access to application accounts.
- Exposure of sensitive database records.
- Potential modification or deletion of database information.
- Compromise of authentication mechanisms.
- Possible administrative access, depending on database privileges and application design.

Recommended Remediation:

- Use parameterised SQL queries and prepared statements.
- Avoid directly concatenating user input into SQL queries.
- Implement proper input validation.
- Apply secure authentication mechanisms.
- Enforce role-based access control.
- Follow the principle of least privilege for database accounts.
- Use secure error handling without exposing database details.
- Conduct regular code reviews and security testing.

---

F4 – Weak PDF Password Protection

Severity: 🟠 High

Description:

PDF documents may contain confidential or sensitive organisational information.

Weak password protection can reduce the effectiveness of document security, particularly when documents use easily guessable passwords or outdated encryption mechanisms.

If password protection is insufficient, unauthorised individuals may potentially gain access to confidential document contents.

Potential Security Impact:

- Unauthorised access to confidential documents.
- Exposure of sensitive organisational information.
- Compromise of document confidentiality.
- Potential misuse of disclosed information.

Recommended Remediation:

- Use strong and unique document passwords.
- Apply modern encryption mechanisms.
- Avoid easily guessable passwords.
- Share confidential documents through authenticated portals.
- Restrict document permissions where appropriate.
- Review document-sharing practices.
- Monitor unusual document access and download activities.

---

F5 – Exposed Legacy Database Backup

Severity: 🔴 Critical

Description:

Database backups are important for recovering information after accidental deletion, system failures, or security incidents.

However, storing database backups in publicly accessible directories can expose sensitive organisational information.

Legacy backups may contain historical user records, application data, credentials, or other confidential information.

If these files are accessible without proper authentication, unauthorised individuals may potentially download and analyse their contents.

Potential Security Impact:

- Exposure of confidential database records.
- Disclosure of historical organisational information.
- Potential exposure of sensitive credentials.
- Increased risk of identity theft and data misuse.
- Possible compromise of application security.

Recommended Remediation:

- Remove confidential backups from publicly accessible directories.
- Store backups outside the web root.
- Implement strict access controls.
- Encrypt backup files at rest and during transfer.
- Apply role-based access restrictions.
- Establish secure backup-retention policies.
- Monitor backup access and download activities.
- Regularly audit backup storage locations.

---

F6 – Exposed Legacy and Administrative Resources

Severity: 🟡 Medium

Description:

Legacy application resources and administrative directories may expose information about an application's internal structure and functionality.

Outdated application components and improperly protected administrative resources can increase the externally accessible attack surface.

Such resources may provide information about application versions, directory structures, or administrative interfaces.

Potential Security Impact:

- Disclosure of application structure.
- Exposure of outdated application components.
- Identification of administrative interfaces.
- Increased opportunities for further reconnaissance.
- Potential unauthorised access if additional security weaknesses exist.

Recommended Remediation:

- Remove unused legacy application resources.
- Restrict access to administrative interfaces.
- Apply strong authentication and authorisation.
- Disable unnecessary directory indexing.
- Update outdated software components.
- Review publicly accessible files and directories.
- Perform periodic security assessments.

---

📊 Risk Distribution

The following table summarises the severity distribution of the six documented findings.

Severity| Number of Findings| Percentage
🔴 Critical| 2| 33.33%
🟠 High| 1| 16.67%
🟡 Medium| 2| 33.33%
🟢 Low| 1| 16.67%
Total| 6| 100%

Overall Reference Assessment Risk: CRITICAL

The reference assessment identifies two critical findings:

1. SQL Injection and Authentication Bypass.
2. Exposed Legacy Database Backup.

These findings represent significant potential risks because they may affect authentication security and the confidentiality of organisational database information.

The combination of authentication weaknesses, insufficient access controls, and insecure backup storage highlights the importance of implementing strong application and infrastructure security measures.

---

🛡️ Security Recommendations and Remediation Strategy

Security remediation should prioritise vulnerabilities according to their potential impact and severity.

🔴 Critical Priority

Immediate attention should be given to the following security measures:

- Implement parameterised SQL queries.
- Eliminate unsafe SQL query construction.
- Strengthen authentication and authorisation mechanisms.
- Remove confidential database backups from public directories.
- Implement strict server-side access controls.
- Apply least-privilege database permissions.
- Review potentially exposed credentials and rotate them where necessary.

🟠 High Priority

Recommended improvements include:

- Implement strong and unique document passwords.
- Use modern encryption mechanisms.
- Protect confidential documents through authenticated portals.
- Restrict access to sensitive files.
- Monitor unusual authentication and download activities.

🟡 Medium Priority

Recommended improvements include:

- Disable unnecessary directory indexing.
- Secure legacy application resources.
- Review publicly accessible files.
- Reduce unnecessary information disclosure.
- Restrict access to administrative interfaces.
- Conduct periodic authorised vulnerability assessments.

🔵 General Security Improvements

Long-term security improvements should include:

- Implement defence-in-depth security.
- Follow secure software development practices.
- Maintain updated software and security patches.
- Apply the principle of least privilege.
- Implement centralised security monitoring.
- Maintain secure backup-management policies.
- Establish regular security audits.
- Develop incident response and recovery procedures.

---

🔒 CIA Triad Analysis

The CIA Triad is a fundamental information security model used to evaluate the impact of security vulnerabilities.

It consists of three core principles:

Security Principle| Meaning| Potential Impact
Confidentiality| Ensures information is accessible only to authorised individuals.| Unauthorised disclosure of sensitive information.
Integrity| Ensures information remains accurate and is not modified without authorisation.| Potential unauthorised modification of application data.
Availability| Ensures systems and information remain accessible when required.| Potential disruption of application services.

1. Confidentiality

Confidentiality may be affected by exposed database backups, weak document protection, and information disclosure vulnerabilities.

Unauthorised access to confidential information can result in data exposure and privacy risks.

2. Integrity

Integrity may be affected by SQL injection vulnerabilities that allow unauthorised database modifications.

Appropriate input validation, database permissions, and secure query handling help maintain data integrity.

3. Availability

Availability may be affected if application vulnerabilities are exploited to disrupt database operations or application services.

Regular backups, access controls, system monitoring, and recovery mechanisms help maintain service availability.

---

🧰 Technical Skills Covered

The following technical areas were covered through this cybersecurity case study.

Category| Skills and Concepts
Reconnaissance| DNS enumeration and information gathering
Network Security| Port scanning and service discovery
Web Security| HTTP analysis and authentication security
Vulnerability Assessment| Security weakness identification
SQL Security| SQL injection concepts and secure query practices
Password Security| Password-strength analysis
Information Disclosure| Identifying publicly exposed resources
Python| Automation and data validation
Risk Management| Vulnerability severity classification
Documentation| Professional penetration testing reports
Defensive Security| Remediation and secure configuration

---

📚 Learning Outcomes

This case study helped develop an understanding of the following cybersecurity concepts:

1. Black-Box Penetration Testing: Understanding how external security assessments evaluate publicly accessible applications.

2. Network Reconnaissance: Learning how DNS enumeration and service discovery help identify an application's external attack surface.

3. Web Application Security: Understanding common security weaknesses involving authentication, access control, and information disclosure.

4. SQL Injection: Understanding how improper handling of user input can affect database security.

5. Password Security: Recognising the importance of strong passwords and modern encryption for protecting confidential documents.

6. Database Security: Understanding the risks associated with publicly accessible database backups.

7. Risk Assessment: Learning how vulnerabilities are classified according to their severity and potential impact.

8. Security Remediation: Understanding how appropriate security controls can reduce vulnerabilities and strengthen application security.

9. Professional Documentation: Developing the ability to organise security findings, assess risks, and document remediation recommendations.

---

📝 Conclusion

Black-box penetration testing is an important cybersecurity methodology for evaluating the security of externally accessible applications and infrastructure.

The NetworkWalks Week 4 case study provided an understanding of various security findings involving DNS and network service discovery, information disclosure, SQL injection, authentication weaknesses, document protection, and exposed database backups.

The assessment highlights how multiple security weaknesses can collectively increase organisational security risks.

Particular attention should be given to authentication security, secure database management, access control, encryption, and proper handling of sensitive information.

Regular authorised security assessments, secure development practices, and proactive vulnerability remediation are essential for maintaining a strong cybersecurity posture.

---

⚠️ Disclaimer

This repository is intended strictly for educational and cybersecurity training purposes.

The documented findings are based on the reference assessment used for the training case study. They should not be interpreted as independently verified vulnerabilities in any particular live system.

All penetration testing, vulnerability assessment, and security validation activities must be performed only with proper authorisation and within the permitted scope.

---

🙏 Acknowledgement

I would like to thank NetworkWalks for providing the cybersecurity training opportunity and practical exposure to security assessment concepts.

This Week 4 learning experience helped strengthen my understanding of penetration testing methodologies, web application vulnerabilities, risk assessment, and defensive security practices.

#CyberSecurity #NetworkWalks #PenetrationTesting #BlackBoxTesting #WebSecurity #SQLInjection #VulnerabilityAssessment #EthicalHacking #InformationSecurity #CyberSecurityTraining
