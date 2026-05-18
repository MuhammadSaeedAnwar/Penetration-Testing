# Penetration Testing

A comprehensive collection of penetration testing methodologies, tools, reports, and case studies demonstrating security assessment techniques and vulnerability analysis.

## Overview

This repository contains practical penetration testing projects including:
- Network security testing
- Web application security
- Vulnerability assessment
- Exploitation techniques
- Social engineering awareness
- Incident reporting
- Security remediation

## Key Features

✅ **Structured Methodology** - Industry-standard approach
✅ **Real Case Studies** - Practical scenarios
✅ **Detailed Reports** - Professional documentation
✅ **Tools & Techniques** - Security testing tools
✅ **Legal Compliance** - Ethical guidelines
✅ **Remediation Steps** - Fix vulnerabilities

## Testing Phases

### Phase 1: Reconnaissance

Gathering information about the target:
- Passive information gathering
- OSINT (Open Source Intelligence)
- DNS enumeration
- Whois lookups
- Network range identification
- Technology identification

**Tools**: whois, nslookup, dig, TheHarvester

### Phase 2: Scanning & Enumeration

Identifying active hosts and services:
- Network scanning (Nmap)
- Port scanning
- Service enumeration
- Version detection
- Vulnerability scanning
- Firewall detection

**Tools**: Nmap, Masscan, Nessus, OpenVAS

### Phase 3: Vulnerability Assessment

Identifying security weaknesses:
- Configuration vulnerabilities
- Software vulnerabilities
- Authentication weaknesses
- Authorization bypass
- Encryption issues
- Data exposure

**Tools**: Burp Suite, OWASP ZAP, Metasploit

### Phase 4: Exploitation

Proving impact of vulnerabilities:
- Payload development
- Privilege escalation
- Post-exploitation
- Lateral movement
- Data exfiltration
- Persistence

**Tools**: Metasploit, Exploit-DB, Custom scripts

## Technologies

| Category | Tools |
|----------|-------|
| **Network** | Nmap, Wireshark, tcpdump |
| **Web App** | Burp Suite, OWASP ZAP, SQLmap |
| **Exploitation** | Metasploit, Empire, Beacon |
| **Privilege Escalation** | mimikatz, sudo, kernel exploits |
| **Post-Exploitation** | PowerShell, bash, Python |
| **Reporting** | Burp Reporter, Dradis, Excel |

## Prerequisites

```bash
Linux system (Kali/Parrot recommended)
Networking knowledge
System administration basics
Understanding of protocols
Security fundamentals
```

## Installation

```bash
# Clone repository
git clone https://github.com/MuhammadSaeedAnwar/Penetration-Testing.git
cd Penetration-Testing

# Install tools (Kali Linux)
sudo apt update && sudo apt upgrade
sudo apt install nmap burpsuite metasploit-framework
```

## Project Structure

```
Penetration-Testing/
├── 01_Reconnaissance/
│   ├── passive_recon.sh
│   ├── osint_gathering.md
│   └── dns_enumeration.sh
├── 02_Scanning/
│   ├── nmap_scripts.sh
│   ├── port_scanning.md
│   └── service_enumeration.sh
├── 03_Vulnerability_Assessment/
│   ├── vulnerability_scanner.py
│   ├── config_analysis.md
│   └── weakness_identification.md
├── 04_Exploitation/
│   ├── payloads/
│   ├── privilege_escalation.md
│   └── post_exploitation.sh
├── 05_Reports/
│   ├── vulnerability_reports/
│   ├── pentest_report_template.md
│   └── executive_summary.md
├── Tools/
│   ├── custom_scripts/
│   └── payload_generators/
└── README.md
```

## Testing Methodologies

### OWASP Top 10 (Web Applications)

1. **A01:2021 – Broken Access Control**
   - Authorization bypass
   - Privilege escalation
   - Missing access controls

2. **A02:2021 – Cryptographic Failures**
   - Weak encryption
   - Exposed sensitive data
   - Insecure data transmission

3. **A03:2021 – Injection**
   - SQL injection
   - Command injection
   - LDAP injection

4. **A04:2021 – Insecure Design**
   - Missing security controls
   - Design flaws
   - Threat modeling gaps

5. **A05:2021 – Security Misconfiguration**
   - Default credentials
   - Unnecessary services
   - Unpatched systems

6. **A06:2021 – Vulnerable & Outdated Components**
   - Unpatched libraries
   - Known vulnerabilities
   - Deprecated software

7. **A07:2021 – Identification & Authentication Failures**
   - Weak passwords
   - Session management issues
   - Credential stuffing

8. **A08:2021 – Software & Data Integrity Failures**
   - Insecure CI/CD
   - Untrusted updates
   - Deserialization

9. **A09:2021 – Logging & Monitoring Failures**
   - Missing logs
   - Insufficient monitoring
   - No alerting

10. **A10:2021 – Server-Side Request Forgery (SSRF)**
    - Internal network access
    - Cloud metadata abuse
    - Port scanning

## Common Vulnerabilities

| CVE | CVSS | Severity | Details |
|-----|------|----------|---------|
| SQL Injection | 9.8 | Critical | Database compromise |
| XSS | 6.1 | Medium | Client-side code execution |
| CSRF | 6.5 | Medium | Unauthorized actions |
| XXE | 9.0 | Critical | Data extraction |
| SSRF | 8.6 | High | Internal network access |
| Path Traversal | 7.5 | High | File access |
| RCE | 9.8 | Critical | System compromise |

## Severity Classification

| Severity | CVSS | Action Required |
|----------|------|-----------------|
| **Critical** | 9.0-10.0 | Immediate patching |
| **High** | 7.0-8.9 | Patch within 1 week |
| **Medium** | 4.0-6.9 | Patch within 30 days |
| **Low** | 0.1-3.9 | Patch in next cycle |

## Example: SQL Injection Testing

```bash
# Basic SQL injection test
curl "http://target.com/login?username=admin' OR '1'='1&password=anything"

# Using Burp Suite
# 1. Intercept request
# 2. Send to Intruder
# 3. Mark payload position
# 4. Use SQL injection payload list
# 5. Analyze responses

# Using SQLmap
sqlmap -u "http://target.com/login.php?id=1" --dbs
sqlmap -u "http://target.com/login.php?id=1" -D database --tables
sqlmap -u "http://target.com/login.php?id=1" -D database -T users --dump
```

## Example: Network Scanning

```bash
# Nmap scanning
nmap -sV -sC -O target.com                # Aggressive scan
nmap -p- target.com                       # All ports
nmap -sV --script vuln target.com         # Vulnerability check
nmap -sU target.com                       # UDP scan
nmap -A -T4 target.com                    # Full scan

# Export results
nmap -sV target.com -oN report.txt        # Normal output
nmap -sV target.com -oX report.xml        # XML output
```

## Example: Web Application Testing

```bash
# OWASP ZAP automated scan
zaproxy -cmd -quickurl http://target.com -quickout report.html

# Burp Suite
# 1. Configure proxy
# 2. Set scope
# 3. Spider website
# 4. Run active scan
# 5. Review findings

# Manual testing
# - Test authentication
# - Check authorization
# - Test input validation
# - Review API endpoints
```

## Report Template

```markdown
# Penetration Testing Report

## Executive Summary
- Overview of findings
- Risk assessment
- Key recommendations

## Scope
- Target systems
- Testing period
- Methodology

## Findings
### Critical Issues
- Issue 1
- Issue 2

### High Issues
- Issue 1

## Remediation
- Fix for each vulnerability
- Timeline
- Resources needed

## Conclusion
- Overall security posture
- Next steps
```

## Best Practices

✅ **Legal Authorization** - Always get written permission
✅ **Scope Definition** - Clearly define testing scope
✅ **Non-Destructive** - Don't damage systems
✅ **Documentation** - Record all activities
✅ **Confidentiality** - Protect sensitive data
✅ **Professional** - Maintain integrity
✅ **Ethical** - Follow responsible disclosure

## Legal Requirements

⚠️ **Authorization Required**
- Get explicit written permission
- Define scope and rules of engagement
- Establish timeline

⚠️ **Compliance Standards**
- OWASP Testing Guide
- NIST SP 800-115
- PCI DSS Assessment
- ISO 27001

## Tools Reference

| Tool | Purpose | URL |
|------|---------|-----|
| **Nmap** | Network scanning | https://nmap.org/ |
| **Burp Suite** | Web app testing | https://portswigger.net/burp |
| **Metasploit** | Exploitation | https://www.metasploit.com/ |
| **Wireshark** | Traffic analysis | https://www.wireshark.org/ |
| **OWASP ZAP** | Web scanning | https://www.zaproxy.org/ |

## Incident Response

### When Vulnerability Found
1. Document findings
2. Establish severity
3. Notify stakeholder
4. Assign remediation
5. Track resolution
6. Verify fix
7. Close ticket

## Resources

- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST Cybersecurity](https://www.nist.gov/cyberframework)
- [HackTheBox](https://www.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)

## Disclaimer

This repository is for **educational and authorized security testing only**. Unauthorized access to computer systems is illegal. Always obtain written permission before testing.

## Contributing

1. Fork repository
2. Add new testing technique
3. Include case study
4. Document thoroughly
5. Submit Pull Request

## License

MIT License - See LICENSE file

## Author

**Muhammad Saeed Anwar**
- GitHub: [@MuhammadSaeedAnwar](https://github.com/MuhammadSaeedAnwar)
- Email: malik.saed555@gmail.com

---

**Status**: Active  
**Last Updated**: 2026  
**Compliance**: OWASP, NIST  
**License**: MIT
