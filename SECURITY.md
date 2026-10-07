# Security Policy

QuadShip runs code and holds credentials for the infrastructure of its operators, so we treat security reports as our highest priority.

## Supported versions

| Version | Supported |
|---|---|
| Latest minor release | Yes: features, bug fixes and security fixes |
| Previous minor release | Critical and high security fixes for 3 months after the next minor ships |
| Older releases | No |

Until 1.0 is released, only the latest pre-release receives fixes.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for security problems.**

Report privately through **GitHub Private Vulnerability Reporting**: open the repository's **Security** tab and choose **Report a vulnerability**.

Please include:

- Affected version or commit, and the component (control plane, agent, installer, UI, MCP server, CLI)
- Steps to reproduce, or a proof of concept
- Impact as you understand it, and any suggested fix

## What to expect

| Step | Target |
|---|---|
| Acknowledgement | Within 3 business days |
| Triage and severity (CVSS 4.0) | Within 7 business days |
| Fix for critical | Within 72 hours of triage |
| Fix for high | Within 7 days |
| Fix for medium | Within 30 days |
| Fix for low | Within 90 days or next minor release |

We coordinate disclosure with you. Advisories are published when a fix is available or 90 days after the report, whichever comes first, unless we agree otherwise. We request a CVE when appropriate and credit reporters who want to be credited.

## Safe harbor

We will not pursue legal action against good-faith research that:

- Targets only your own QuadShip installation (or one you are explicitly authorized to test)
- Avoids privacy violations, data destruction and service degradation for others
- Does not access, modify or keep data that is not yours beyond the minimum needed to demonstrate the issue
- Gives us reasonable time to fix the issue before any public disclosure

Testing third-party deployments of QuadShip without the owner's written authorization is not covered and may be illegal in your jurisdiction.

## Scope

In scope: the QuadShip control plane (`quadshipd`), `quadship-agent`, the installer, the web UI, the REST API, the MCP server, the CLI, the `quadship/deploy` GitHub Action and the official release artifacts.

Out of scope: vulnerabilities in applications that users deploy with QuadShip, issues that require a compromised host or root access, rate-limiting reports without demonstrated impact, and missing best-practice headers without a working exploit.

## Verifying releases

Release binaries are signed with Sigstore cosign (keyless) and ship with SLSA provenance and a CycloneDX SBOM. Verify before installing:

```bash
cosign verify-blob \
  --certificate quadshipd.pem --signature quadshipd.sig \
  --certificate-identity-regexp 'https://github.com/.+/quadship/.github/workflows/release.yml@refs/tags/v.+' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  quadshipd
```
