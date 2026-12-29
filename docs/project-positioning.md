# GovernanceWeft — Project Positioning and Repository Metadata

This document records the authorized product position and public discovery metadata for GovernanceWeft. Keep it aligned with the [README](../README.md) and [implementation-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

GovernanceWeft provides reusable governance primitives for software systems, including audit events, source provenance, authorization/policy hooks, human approvals, retention/deletion semantics, and model-governance references.

**Maturity:** owner-authorized shared-service engineering scope; production readiness and consumer adoption are not yet established. This repository does not certify compliance or replace a complete GRC platform.

## The problem space

Software systems need traceable records of actions, source evidence, authorization decisions, human approvals, data retention, and model changes. These concerns can be implemented inconsistently across products, creating gaps in auditability, privacy, and accountability.

A reusable governance capability may provide stable technical primitives while leaving each consumer responsible for its domain rules, user experience, data ownership, and final decisions. A shared component must not become a central policy authority for unrelated products.

## Authorized capability scope

1. **Audit events:** actor, action, target, time, reason, correlation, and integrity metadata.
2. **Provenance:** source references, content hashes, model/version identifiers, and transformation lineage.
3. **Authorization:** RBAC/ABAC hooks scoped by purpose, tenant, resource, and action.
4. **Human approvals:** reviewer identity, decision, rationale, supporting evidence, and timestamps.
5. **Retention:** retention schedules, legal holds, export, deletion propagation, and auditable outcomes.
6. **Model governance:** model identity, evaluation status, confidence references, and change history.

These define the authorized engineering scope. They do not imply that every capability is implemented, deployed, or accepted by consumers.

## Integration and security principles

- Versioned APIs, events, and SDKs; consumers do not share a database.
- Tenant isolation and least-privilege authorization by default.
- Append-only or tamper-evident audit semantics with verifiable integrity metadata.
- Explicit retention, legal-hold, export, and deletion behavior.
- Idempotent event ingestion, stable correlation IDs, replay controls, and documented failure behavior.
- Consumer-owned policy decisions; shared primitives do not infer domain-specific compliance outcomes.

The threat model must cover tenant boundaries, actor identity, privileged operations, tampering, replay, retention, legal holds, export, and deletion propagation.

## Intended audience

Candidate consumers include software products and platform teams that need reusable governance primitives. Planned consumer mappings are not verified adopters. Adoption requires named consumer maintainers, versioned contracts, permitted data, security review, and integration tests.

## What GovernanceWeft is not

- Not a regulatory compliance certification service.
- Not legal advice or a determination of legal sufficiency.
- Not a replacement for a complete GRC platform.
- Not a central owner of consumer-specific policy, UX, data, or final decisions.
- Not a claim of tamper-proof behavior without a defined and independently tested threat model.
- Not a production-ready or adopted service until operational evidence exists.

## First implementation milestones

1. Threat model covering tenant boundaries, actor identity, privileged operations, tampering, replay, retention, legal holds, export, and deletion propagation.
2. Versioned audit-event schema and stable correlation/idempotency model.
3. Source-provenance contract with content hashes and source-reference access controls.
4. RBAC/ABAC policy hooks with fail-closed behavior and consumer-owned policy evaluation.
5. Human-approval records with reviewer, rationale, evidence, and immutable history.
6. Retention/deletion contract with verifiable propagation and legal-hold semantics.
7. Minimal audit/provenance vertical slice, contract tests, cross-tenant denial tests, replay/idempotency tests, and tamper-evidence verification.

## Adoption and production gates

Before claiming consumer adoption or production readiness:
- Require named consumer maintainers, explicit contracts, and integration tests.
- Demonstrate no shared-database requirement and least-privilege tenant isolation.
- Complete security review, SBOM/provenance, self-hosting guidance, compatibility/support policy, operational runbooks, and recovery evidence.
- Validate retention, deletion propagation, legal-hold, export, and audit semantics under realistic failure conditions.
- Do not claim compliance certification, legal sufficiency, or GRC replacement.

## Deferred decisions

Do not infer the following from the repository name or engineering scaffold:
- Canonical API/event schemas and compatibility guarantees.
- Consumer tenancy, identity, and authorization delegation model.
- Integrity guarantees and threat-model assumptions.
- Retention, legal-hold, export, and deletion propagation semantics.
- Model-governance metadata and evaluation evidence requirements.
- Distribution, support, and operational deployment model.

## Recommended GitHub About metadata

### Description

Proposed description:

> Reusable governance primitives for audit events, provenance, authorization, approvals, retention, and model governance.

This describes the authorized engineering scope only; it must not imply compliance certification or production adoption.

### Website

Do not set a separate website until a dedicated, maintained GovernanceWeft documentation site or demo exists.

### Topics

Suggested topics:
- `audit-logging`
- `data-provenance`
- `authorization`
- `policy-engine`
- `human-approval`
- `data-retention`
- `model-governance`

Avoid tags implying compliance certification or a complete GRC platform.

## Public messaging

**Short:** Reusable governance primitives for software systems.

**Medium:** GovernanceWeft provides shared patterns for audit events, provenance, authorization hooks, human approvals, retention/deletion, and model-governance references while preserving consumer-owned policy and decisions.

**Technical differentiator to validate:** A consistent event/provenance/approval contract may make governance evidence easier to verify across independent systems. This remains a hypothesis until consumer integration tests and security evidence exist.

## Evidence required for stronger claims

Do not claim compliance certification, legal sufficiency, tamper-proof guarantees, production readiness, consumer adoption, or measurable risk reduction without corresponding independent evidence.
