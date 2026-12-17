# Security Policy (First Draft)

## Supported Versions

Only the versions listed below currently receive security updates. Older or unlisted versions are unsupported and may contain unpatched vulnerabilities.

| Version | Supported          |
| ------- | ------------------ |

## Reporting a Vulnerability
**Please do not report security vulnerabilities through public GitHub Issues, discussions, or pull requests.**

Instead, please report vulnerabilities privately via one of the following channels:
1. **GitHub Private Vulnerability Reporting:** Use the "Report a vulnerability" button under the repository's **Security** tab (preferred).
2. **Email:** Send details to [security@linuxcompendium.mail]

### What to Include in Your Report
To help us triage quickly, please include:
* Affected version(s) and environment details (OS, runtime, configuration).
* A clear description of the vulnerability and its potential security impact.
* Step-by-step instructions or a minimal reproduction case to trigger the issue.
* Any relevant logs, error messages, or suggested mitigations.

## What to Expect
1. **Acknowledgment:** We aim to acknowledge receipt of your report within `[2–5 business days]`.
2. **Status Updates:** You can expect a status update at least once every `[7–14 days]` until the issue is resolved or closed.
  1. **If Accepted:** We will confirm the vulnerability, assess its severity, and work on a fix. We may reach out for clarification or testing help. Once a patch is ready, we will coordinate disclosure timing with you and credit you in the release notes/advisory unless you prefer to remain anonymous.
  2. **If Declined:** If we determine the report is not a security vulnerability, is already known, cannot be reproduced, or falls outside our scope, we will explain our reasoning and share any relevant context before closing the report.

## Scope & Good-Faith Research
1. **In Scope:** Vulnerabilities in `[project name]` source code, packages, or official configurations that compromise confidentiality, integrity, or availability.
2. **Out of Scope:** Social engineering, denial-of-service/spam/load testing against live infrastructure, issues requiring physical access to an unlocked device, or theoretical best-practice suggestions without a concrete security impact.

We ask that reporters make a good-faith effort to avoid privacy violations, data destruction, or service disruption while investigating.
