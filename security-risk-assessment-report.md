# Security Risk Assessment Report

**Activity:** Analysis of Network Hardening
**Course:** Google Cybersecurity Professional Certificate — Course 3
**Platform:** Coursera (DICT Sector D Google Learning Program)
**Date Submitted:** July 14, 2026
**Grade:** 100%

---

## Scenario

A social media organization recently experienced a major data breach that compromised the safety of customers' personal information, including names and addresses. After inspecting the organization's network, four major vulnerabilities were identified:

| # | Vulnerability |
|---|---|
| 1 | Employees share passwords |
| 2 | The admin password for the database is set to the default |
| 3 | Firewalls have no rules in place to filter traffic coming in and out of the network |
| 4 | Multifactor authentication (MFA) is not used |

This report documents selected network hardening tools and methods, along with recommendations for addressing these vulnerabilities.

---

## Part 1: Select Up to Three Hardening Tools and Methods to Implement

Three network hardening tools and methods are recommended to address the identified vulnerabilities:

### 1. Multifactor Authentication (MFA)

MFA requires users to verify their identity using two or more authentication factors before gaining access to systems or data. This addresses both the shared password vulnerability and the absence of MFA. Even if a password is compromised or shared, an attacker cannot gain access without the additional verification factor (such as a one-time code sent to a registered device).

### 2. Firewall Rules Configuration and Port Filtering

Configuring firewall rules means establishing clear policies about what traffic is allowed in and out of the network. Port filtering blocks unauthorized or unnecessary ports and protocols from being used on the network. This directly addresses the vulnerability of firewalls having no filtering rules in place, reducing the attack surface and preventing unauthorized traffic from reaching internal systems.

### 3. Password Policies and Privileged Access Management (PAM)

Strong password policies enforce the use of unique, complex passwords and prohibit password sharing. Combined with privileged access management (PAM), default admin credentials are immediately changed and access is limited to only those who need it. This addresses both the shared password vulnerability and the default admin database password.

---

## Part 2: Explain Your Recommendations

### Recommendation 1: Multifactor Authentication (MFA)

MFA is one of the most effective security controls available because it provides an additional layer of protection beyond passwords alone. In this scenario, employees sharing passwords creates a significant risk — if one person's credentials are exposed (through phishing, social engineering, or accidental disclosure), an attacker gains access to every system that person can reach.

By requiring a second factor of authentication (such as a one-time passcode via SMS or an authenticator app), MFA ensures that a stolen or shared password alone is not sufficient to compromise an account. Even if an attacker obtains valid credentials, they cannot complete the login without the second factor.

**How often:** MFA should be implemented immediately across all employee accounts and administrative systems. It should be enforced as an ongoing, permanent control — not a one-time fix. All new accounts must also be required to enroll in MFA upon creation.

### Recommendation 2: Firewall Rules Configuration and Port Filtering

Firewalls without rules provide no meaningful protection — they are essentially open doors. Configuring proper inbound and outbound firewall rules ensures that only authorized traffic is permitted on the network. Port filtering specifically blocks traffic on ports that are not required for business operations, reducing the number of entry points an attacker can exploit.

For a social media organization that handles large volumes of customer personal information, controlling network traffic is critical. Unauthorized inbound connections could allow attackers to probe internal systems, exploit open services, or exfiltrate data. Unauthorized outbound connections could indicate malware communicating with a command-and-control server.

Rules should follow the **principle of least privilege**: deny all by default, and only allow explicitly approved traffic.

**How often:** Firewall rules should be configured immediately and reviewed regularly — at minimum, every quarter or whenever a significant change is made to the network infrastructure.

### Additional Note: Password Policy and Default Credential Remediation

The default admin password for the database must be changed immediately. Default credentials are widely known and are among the first things attackers attempt when targeting systems. A strong password policy should enforce minimum length, complexity, and regular rotation for all privileged accounts. Password sharing must be explicitly prohibited through policy, and user accounts must be individualized so that actions can be traced to specific users through audit logs.

---

## Vulnerability-to-Control Mapping

| Vulnerability | Selected Control | Implementation Frequency |
|---|---|---|
| Employees share passwords | MFA + Password Policy (prohibit sharing) | Immediate + Ongoing |
| Default admin database password | Password Policy + PAM | Immediate |
| No firewall filtering rules | Firewall Rules Configuration + Port Filtering | Immediate, review quarterly |
| No MFA | Implement MFA organization-wide | Immediate + Ongoing |

---

*This report was completed as part of the Google Cybersecurity Professional Certificate program on Coursera.*
