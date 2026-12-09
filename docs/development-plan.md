# Roadmap

Scope: a synthetic healthcare MCP prototype. It does not use real PHI and is not a production deployment.

## Done

- Audit output goes to stderr or an explicitly configured file, never to stdout.
- Fixed, safe tool errors with no upstream path or exception text.
- Runtime validation of FHIR responses, a minimal field projection and bounded pagination.
- Schema rejections and unknown-tool calls are audited with fixed labels in stdio and HTTP.
- Server metadata uses the package version.
- Concurrent HTTP callers keep separate identities.
- Shared Kubernetes gateway with SPIRE mTLS, resource-bound OAuth and request-local caller context. See [shared Kubernetes integration](kubernetes-lab.md).
- Per-patient authorization before FHIR dispatch, with the allowed patient taken from a verified caller context ([#37](https://github.com/tanya-ok/hipaa-fhir-mcp/pull/37)).

## Next

- Document and test which component establishes caller identity and the patient grant in each mode (stdio demo, HTTP gateway, shared lab); deny by default when the context is missing.
- SMART Backend Services client authentication ([SMART App Launch 2.2](https://hl7.org/fhir/smart-app-launch/STU2.2/backend-services.html)) against a lab-local synthetic SMART server.
- HMAC key rotation and JWKS refresh behavior, specified and tested.
- Offline synthetic demo with fixed fixtures and audit assertions.
- KMS envelope encryption, once persistent payload storage has a defined need.
