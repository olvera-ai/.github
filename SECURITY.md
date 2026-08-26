# Security policy

## Reporting a vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

If you believe you've found a security issue in any Olvera AI repo, please report it privately:

- **Email**: `hey@olvera.ai` (a dedicated `security@` alias will replace this before public alpha)
- **GitHub Security Advisories**: use the "Report a vulnerability" button on the affected repo's Security tab

Include:
- Affected repo + version (or commit SHA)
- Step-by-step reproduction
- Impact assessment from your perspective
- Any proof-of-concept code or data (please do not commit PoCs against production data)

## Our response

| Stage | Target |
|---|---|
| Acknowledgement of receipt | within 48 hours |
| Initial triage and severity assessment | within 5 business days |
| Patch released for critical vulnerabilities | within 14 days where feasible |
| Patch released for non-critical | within 30 days where feasible |
| Public disclosure (coordinated with reporter) | after a fix is available, or 90 days from receipt, whichever comes first |

## Scope

In scope:
- All public repos under [github.com/olvera-ai](https://github.com/olvera-ai)
- The hosted cloud product at `olvera.ai` (once launched)
- The plugin contract and any first-party plugins

Out of scope:
- Third-party plugins published by other authors (report directly to the plugin author)
- Issues in the prior `freya-ai` codebase (archived, no longer maintained)
- Social-engineering or physical-security findings

## Privacy and data handling

If a vulnerability could expose user data, please **stop your testing immediately** and report what you found without further probing. Do not access, copy, or share any user data you encountered. Olvera AI's privacy model is the foundation of the product, and we treat data-exposure findings as P0.

## Recognition

We currently don't run a paid bug bounty. We will publicly acknowledge contributors (with permission) in release notes for the version that contains the fix.
