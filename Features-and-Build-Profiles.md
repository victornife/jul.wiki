# Features and Build Profiles

Jul.IA groups a broad gateway surface into a core binary plus optional build-time capabilities.

## Capability areas

- HTTP serving, routing, redirects, static files, and reverse proxying.
- Backend pools, load balancing, health checks, and service discovery.
- TLS, mutual TLS, authentication, policy, limits, and request protection.
- Response caching and content compression.
- FastCGI, uWSGI, native gRPC, and gRPC-JSON gateway behavior.
- Metrics, logs, traces, health endpoints, and an optional operations Console.
- Optional HTTP/3, L4 stream proxying, WAF, and WASM extensions.

This is an orientation list, not a maturity claim. Check the [feature status matrix](https://github.com/victornife/jul/blob/main/docs/status.md) and [known limitations](https://github.com/victornife/jul/blob/main/docs/known-limitations.md) before choosing a capability for production.

## Lean and full profiles

- **Lean** keeps the default binary focused on core functionality.
- **Full** compiles the supported optional integrations into one binary.

A configuration that activates a capability missing from the binary is rejected rather than ignored.

## Build tags

Optional features use Go build tags. Examples include console, ACME, gRPC, HTTP/3, OpenTelemetry, WAF, WASM plugins, L4 streams, alternate compression codecs, and external discovery providers.

Do not maintain a copied tag matrix in automation or this wiki. Use the current [build-tags reference](https://github.com/victornife/jul/blob/main/docs/index.md#build-tags) and the release artifacts as the authority.

## Choosing a profile

Choose **full** when operational simplicity matters more than minimizing the binary surface. Choose **lean** when you deliberately want fewer compiled capabilities and can control the configuration accordingly.

Before deployment:

```bash
jul version
jul check -config server.toml
```

The first identifies the build; the second verifies that the selected binary can construct the configured runtime.

## Deep dives

Use the [feature guides index](https://github.com/victornife/jul/blob/main/docs/index.md#feature-guides)
for the current capability list and maturity links. For the two recently
expanded operational areas, go directly to the [response-cache guide](https://github.com/victornife/jul/blob/main/docs/cache.md)
for cache behavior and invalidation, and the [WAF guide](https://github.com/victornife/jul/blob/main/docs/waf.md)
for global and per-location policy, route-level disable, evaluation, tuning,
and operational visibility. Check the [feature status matrix](https://github.com/victornife/jul/blob/main/docs/status.md)
before assuming a capability is in a published release.
