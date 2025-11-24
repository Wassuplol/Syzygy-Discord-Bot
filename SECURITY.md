# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | ✅ Yes             |

## Reporting a Vulnerability

**DO NOT CREATE AN ISSUE** for security vulnerabilities. Instead, please report them privately to our security team.

### How to Report

1. Email your findings to [security@project-syzygy.org](mailto:security@project-syzygy.org) (replace with actual email)
2. Include the following information in your report:
   - A brief description of the vulnerability
   - Steps to reproduce the issue
   - Potential impact of the vulnerability
   - Any proof-of-concept code (if applicable)

### Response Timeline

- **Within 48 hours**: Acknowledgment of your report
- **Within 7 days**: Initial assessment and triage
- **Within 30 days**: Resolution or interim mitigation
- **Within 60 days**: Complete fix and public disclosure (if applicable)

### Security Bug Bounty

While this is an open-source project, we greatly appreciate security research that improves our platform. Researchers who responsibly disclose security issues will be acknowledged in our release notes.

### Scope

We welcome reports on:
- Authentication bypasses
- Authorization flaws
- Data exposure issues
- Injection vulnerabilities
- Denial of service possibilities
- Privilege escalation paths

### Out of Scope

We do not consider the following as security vulnerabilities:
- Social engineering attacks
- Physical security issues
- Issues in third-party dependencies that are not actively maintained
- Self-XSS (unless leading to stored XSS)
- Information disclosure of public information

### Preferred Languages

Reports in English are preferred.

### Public Disclosure Timeline

After a fix has been developed and tested, we will:
1. Privately disclose the vulnerability to affected parties
2. Release a security update
3. Publish a public advisory after 90 days from the initial report (or immediately if a public exploit emerges)