# Security Policy

**Project:** nice-framework-mapper
**Maintainer:** TedCraft, a product of Edulis Secure Systems Hub Limited
**Security Contact:** ted@tedcraft.dev (https://tedcraft.dev)

---

## 1. Supported Versions

Security fixes are prioritized for the latest tagged release on `main` and the active pre-release soak branch (`beta/unstable-nightly`). Older versions may receive backported patches only for critical (`P0`) vulnerabilities at the discretion of Edulis Secure Systems Hub Limited.

| Branch / Track | Supported |
|---|---|
| Latest tagged release (`main`) | Yes |
| Active soak branch (`beta/unstable-nightly`) | Yes |
| Historical / archived releases | Best-effort only |

---

## 2. Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub/GitLab issues, pull requests, or discussion boards.

Instead, report vulnerabilities privately through one of the following channels:

1. **GitHub Security Advisories** (preferred when hosted on GitHub): Use the **Security -> Advisories -> Report a vulnerability** workflow on this repository.
2. **Direct Encrypted / Private Email**: Send a detailed report to **ted@tedcraft.dev (https://tedcraft.dev)** with the subject line `[SECURITY] nice-framework-mapper - <concise summary>`.

### What to Include
- Affected component, file path, commit SHA, or release tag.
- Step-by-step reproduction instructions or a minimal local proof-of-concept.
- Assessment of reachability, attacker control, and security impact (privilege escalation, data exposure, code execution, etc.).
- Any suggested remediation or mitigation patch (optional).

---

## 3. Response & Disclosure Timeline

- **Acknowledgement:** Within **48 hours** of receipt.
- **Initial Triage & Severity Confirmation:** Within **5 business days**.
- **Remediation & Coordinated Disclosure:** Targeted within **30–90 days** depending on severity and complexity. We coordinate disclosure dates with the reporter before publishing advisories.

---

## 4. Scope & Safe Harbor

- Only test against your own local loopback instances (`127.0.0.1` / `localhost`) or environments you explicitly own.
- Do **not** perform active scanning, denial-of-service, social engineering, or unauthorized access against hosted infrastructure, third-party services, or other users' data.
- Edulis Secure Systems Hub Limited supports good-faith security research conducted in compliance with this policy and applicable law.
