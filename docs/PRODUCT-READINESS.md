# GovernanceWeft implementation readiness

**Disposition: repository creation and shared-service engineering are owner-authorized. Production readiness and consumer adoption are not established.**

## Authorized capability scope

Reusable audit events, source provenance, authorization/policy hooks, human approvals, retention/deletion semantics, and model-governance references. Consumers retain domain policy, UX, data ownership, and final decisions.

## First implementation milestones

1. Threat model covering tenant boundaries, actor identity, privileged operations, tampering, replay, retention, legal holds, export, and deletion propagation.
2. Versioned audit-event schema and stable correlation/idempotency model.
3. Source-provenance contract with content hashes and source-reference access controls.
4. RBAC/ABAC policy hooks with fail-closed behavior and consumer-owned policy evaluation.
5. Human-approval records with reviewer, rationale, evidence, and immutable history.
6. Retention/deletion contract with verifiable propagation and legal-hold semantics.
7. Minimal audit/provenance vertical slice, contract tests, cross-tenant denial tests, replay/idempotency tests, and tamper-evidence verification.

## Adoption and production gates

- Planned consumer mappings are not adopters; require named consumer maintainers, contracts, and integration tests.
- Demonstrate no shared database requirement and least-privilege tenant isolation.
- Complete security review, SBOM/provenance, self-hosting guidance, compatibility/support policy, operational runbooks, and recovery evidence.
- Do not claim compliance certification, legal sufficiency, or GRC replacement.
