# Activity: Analysis of Network Hardening

**Course:** Google Cybersecurity Professional Certificate — Course 3: Connect and Protect: Networks and Network Security

**Platform:** Coursera (DICT Sector D Google Learning Program)

**Status:** Completed — 100% Score

**Submitted:** July 14, 2026

---

## Scenario Overview

A social media organization recently experienced a major data breach that compromised the personal information of customers, including names and addresses. As a security analyst, I was tasked with inspecting the network and identifying vulnerabilities, then recommending network hardening tools and methods to prevent future breaches.

### Identified Vulnerabilities

| # | Vulnerability |
|---|---|
| 1 | Employees share passwords |
| 2 | Admin password for the database is set to the default |
| 3 | Firewalls have no rules to filter inbound or outbound traffic |
| 4 | Multifactor authentication (MFA) is not used |

---

## Part 1: Selected Network Hardening Tools and Methods

Three network hardening tools and methods were selected to address the identified vulnerabilities:

### 1. Multifactor Authentication (MFA)
Requires users to verify identity using two or more factors before gaining access. Addresses the shared password vulnerability and the absence of MFA across the organization.

### 2. Firewall Rules Configuration and Port Filtering
Establishes clear policies controlling what traffic is allowed in and out of the network. Blocks unauthorized or unnecessary ports and protocols. Directly addresses the vulnerability of firewalls with no filtering rules.

### 3. Password Policies and Privileged Access Management (PAM)
Enforces the use of strong, unique passwords and prohibits password sharing. Ensures default admin credentials are changed immediately and that access is limited to those who need it.

---

## Part 2: Recommendations Explained

### Recommendation 1: Multifactor Authentication (MFA)

**Why it's effective:**
MFA adds a critical second layer of protection beyond passwords. In this scenario, employees sharing passwords creates a compounding risk — one exposed credential can give an attacker access to multiple systems. MFA ensures that even a correctly guessed or shared password cannot be used without the second factor (e.g., a one-time code sent to a registered device).

**Frequency:** Immediate implementation across all employee and admin accounts. Ongoing, permanent control. Required for all new account enrollments.

### Recommendation 2: Firewall Rules Configuration and Port Filtering

**Why it's effective:**
Firewalls without rules offer zero protection — all traffic passes through unchecked. Proper inbound/outbound rules ensure only authorized traffic is permitted, following the principle of **least privilege** (deny all by default, allow only what is explicitly approved). Port filtering reduces the attack surface by closing unused entry points.

**Frequency:** Configure immediately. Review quarterly, or after any significant network infrastructure change.

### Additional: Password Policy and Default Credential Remediation

Default admin credentials are among the most exploited weaknesses in any environment. They are publicly documented and among the first things attackers try. The database admin password must be changed immediately. A formal password policy should enforce minimum length, complexity, and rotation schedules for all privileged accounts, while explicitly prohibiting password sharing.

---

## Vulnerability-to-Remediation Mapping

| Vulnerability | Recommended Control |
|---|---|
| Employees share passwords | MFA + Password Policy (prohibit sharing) |
| Default admin database password | Password Policy + PAM (change immediately) |
| No firewall filtering rules | Firewall Rules Configuration + Port Filtering |
| No MFA | Implement MFA organization-wide |

---

## Files in This Repository

| File | Description |
|---|---|
| `README.md` | Project overview, scenario, vulnerabilities, and remediation summary |
| `security-risk-assessment-report.md` | Full completed Security Risk Assessment Report (Parts 1 & 2) |

---

## Skills Demonstrated

- Network vulnerability identification and analysis
- Security risk assessment writing
- Network hardening tools and methods selection
- Firewall policy design (principle of least privilege)
- MFA and access management recommendations
- Privileged Access Management (PAM) concepts
- Cybersecurity documentation and reporting

---

## Course Context

This activity is part of the **Google Cybersecurity Professional Certificate** on Coursera, under the DICT Sector D Google Learning Program. It simulates a real-world scenario where a security analyst must assess vulnerabilities after a data breach and recommend concrete, prioritized network hardening measures.
