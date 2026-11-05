# Security and Hardening

## Trust model

Jul.IA sits between untrusted clients and operator-selected services.

- Client requests, headers, paths, bodies, tokens, and client certificates are untrusted.
- The configuration, binary, host filesystem, and private keys are trusted operator assets.
- Upstreams are selected by configuration and should be authenticated according to the deployment's risk.

The core security invariant is that request input must not widen configuration-controlled destinations or privileges.

## Production baseline

- Terminate TLS at the edge and choose an appropriate minimum version.
- Set request body and timeout bounds for internet-facing listeners.
- Authenticate sensitive routes at the edge.
- Keep the admin listener on loopback or behind a strong protected boundary.
- Use a strong admin secret or the supported scoped access model.
- Prefer `${env:...}`, `${file:...}`, or `${secret:...}` references over inline credentials.
- Run Jul.IA as an unprivileged account with narrowly scoped writable directories.
- Persist and protect certificate, configuration, and history state.
- Consider an egress allow-list for configuration-driven auxiliary fetches.
- Validate the exact binary/configuration pair with `jul check` before deployment.

## Build and supply chain

Release verification, checksums, SBOMs, and provenance are documented in the [release guide](https://github.com/victornife/jul/blob/main/docs/release.md). Dependency and CI policy are maintained in the repository rather than repeated here.

## Feature-specific threat notes

Security behavior differs across TLS, authentication, mTLS, caching, WAF, plugins, discovery, gRPC, and the admin plane. Follow the threat-note index in [SECURITY.md](https://github.com/victornife/jul/blob/main/SECURITY.md#per-feature-threat-notes) before enabling a security-sensitive capability.

## WAF operations

The current [WAF guide](https://github.com/victornife/jul/blob/main/docs/waf.md)
explains global and per-location policy, including explicitly disabling
inspection for a route when needed. It also covers policy evaluation and asset
verification, reviewable tuning exceptions, bounded outcome investigation, and
serving-policy visibility. Use the [security posture guide](https://github.com/victornife/jul/blob/main/docs/security-posture.md)
for the wider gateway review and its [external monitoring signals](https://github.com/victornife/jul/blob/main/docs/security-posture.md#current-findings-for-external-monitoring).
Check the [feature status matrix](https://github.com/victornife/jul/blob/main/docs/status.md)
for the release maturity of newer operational capabilities.

## Vulnerability reporting

Do not report vulnerabilities in a public issue. Use the repository Security tab and its private vulnerability-reporting flow. Include the affected version or commit, build profile/tags, a minimal reproducer, and observed impact.

## Canonical references

- [Security policy and trust model](https://github.com/victornife/jul/blob/main/SECURITY.md)
- [Security posture checklist](https://github.com/victornife/jul/blob/main/docs/security-posture.md)
- [WAF guide](https://github.com/victornife/jul/blob/main/docs/waf.md)
- [Authentication](https://github.com/victornife/jul/blob/main/docs/auth.md)
- [TLS and ACME](https://github.com/victornife/jul/blob/main/docs/tls-acme.md)
- [Mutual TLS](https://github.com/victornife/jul/blob/main/docs/mtls.md)
- [Secrets](https://github.com/victornife/jul/blob/main/docs/secrets.md)
- [Egress controls](https://github.com/victornife/jul/blob/main/docs/egress.md)
