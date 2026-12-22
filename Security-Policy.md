# Security Policy

## Scope

Security reports are welcome for the Nevaarize compiler, JIT runtime, garbage collector, standard library, reference services, packaging pipeline, documentation, and build scripts. The canonical threat model, trust boundaries, residual risks, deployment checklist, and verification mapping are in [Security Model](Security-Model) and in [docs/SECURITY.md](https://github.com/gtkrshnaaa/nevaarize/blob/main/docs/SECURITY.md).

## Supported Versions

Security fixes target the `main` branch and the most recent release. Older commits and local forks are not guaranteed to receive fixes.

## Reporting a Vulnerability

Please do not open a public issue for an undisclosed vulnerability. Report privately through GitHub's private vulnerability reporting for this repository when available, or contact the maintainer through GitHub at [@gtkrshnaaa](https://github.com/gtkrshnaaa). Include:

- A clear description of the issue and the affected component.
- Steps to reproduce with a minimal script, request, or command.
- Expected and observed behavior, including crash, leak, capability bypass, or resource exhaustion details.
- Nevaarize version, build mode, operating system, and relevant `NEVAARIZE_*` configuration.
- Whether the issue has been disclosed elsewhere.

## Coordinated Disclosure

This is a public repository maintained by a single author, so response times may vary. Please allow reasonable time for review and remediation before public disclosure. Good-faith research that respects privacy, avoids destructive testing against shared infrastructure, and does not exfiltrate data is appreciated.

## Out of Scope

- Issues that require a compromised kernel, privileged co-tenant, speculative execution attack, or physical host access.
- Missing features intentionally outside the runtime boundary, such as in-process TLS, database drivers, or namespace creation. See [Security Model](Security-Model) for explicit non-goals and residual risks.
- Findings in third-party reverse proxies, compilers, or operating-system components themselves.

## Security-Related Verification

The repository includes capability and sandbox tests, HTTP parser rejection tests, crypto RFC vectors and tamper rejection, monotonic mask tests, environment scrubbing checks, allocation fault injection, fuzzing, ASan/LSan/UBSan/TSan, and dependency policy enforcement. Run `./scripts/test.sh verify` inside the sandbox to reproduce the full gate.

## Related Pages

- [Security Model](Security-Model)
- [Dependency Policy](Dependency-Policy)
- [Backend Deployment](Backend-Deployment)
- [Product Harness](Product-Harness)
- [Testing and Verification](Testing-and-Verification)
