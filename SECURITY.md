# Security Policy

This policy applies to all repositories in the
[Roofing-Corp-of-America](https://github.com/Roofing-Corp-of-America) organization.

## Reporting a vulnerability

**Do not open a public issue, pull request, or discussion for a security problem.**

Please report suspected vulnerabilities privately using GitHub's private reporting:

- Open a [private security advisory](https://github.com/Roofing-Corp-of-America/.github/security/advisories/new), or
- Contact the RCA IT / Security team through the internal channel.

Please include:

- The repository and component affected
- A description of the issue and its potential impact
- Steps to reproduce or a proof of concept
- Any relevant logs or screenshots (redact secrets and PII)

## What to expect

- We aim to acknowledge a report within **2 business days**.
- We will investigate, confirm the issue, and keep you updated on remediation.
- Please give us reasonable time to fix the issue before any public disclosure.

## Scope

- All code, infrastructure, and services in this organization's repositories.
- This includes exposed secrets or credentials. If you find a leaked secret, report it privately
  and do not use it — we will rotate it.

## Handling secrets

- Never commit secrets, API keys, tokens, connection strings, or customer PII.
- If a secret is exposed in a commit, **rotate it immediately** and notify IT/Security; removing
  it from history is not sufficient on its own.
