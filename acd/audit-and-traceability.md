---
id: ACD-105
title: Audit & Traceability
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-105 Sovereign Audit & Immutable Logging
specified-by: ADD-501
---

# ACD-105: Audit & Traceability

## Purpose

What OpenKCM records about the decisions it makes, where those records are
produced, and what properties they do and do not have.

## Context

A platform that holds keys on a customer's behalf is asking to be trusted with
the thing the customer most wants control over. Assertions do not settle that;
records might. But records are only worth something if it is clear what is
recorded, by which component, and what would happen if someone wanted to alter
them afterwards.

This document states those three things. Where a property is not provided, it
says so, because an overstated audit guarantee is worse than a modest one: it
is relied upon precisely when it matters.

## Concept

### Decisions are audited where they are made

Auditing is not a single pipeline. Each component records the decisions it is
responsible for:

| Component | Records |
| :--- | :--- |
| CMK | Authorization decisions, key actions, system actions |
| Perimeter authorization service | Access decisions made before a request reaches a service, through an audit path of its own |

A denial at the perimeter is therefore evidence held by the perimeter, not an
absence in CMK's records. Reconstructing a request's full history means reading
both.

### Governance actions carry their approval history

Because administrative change moves through a proposal lifecycle
([ACD-102](portal-and-multi-party-authorization.md)), the record of a change
covers who proposed it, who approved it and when it executed — not only that it
happened. This is the substantive traceability property: it describes a
decision, not merely an effect.

### Task authenticity is cryptographic

Work dispatched between components can be signed by the sender and verified by
the receiver ([ACD-201](orbital-job-and-task-orchestration.md)). Where that is
configured, a component can establish that an instruction came from the
authority entitled to issue it, and the dispatcher can establish that a response
came from the component it addressed.

This is authenticity of the instruction, which is distinct from tamper-evidence
of the record of it.

### Independent verification at the external boundary

Every operation on the chain apex is an operation against an external provider
the customer controls. That provider keeps its own access records.

A customer can therefore compare OpenKCM's account of when the apex was used
against their provider's account of when it was accessed. This is the one
verification that does not require trusting the platform's own records, because
one side of it is held by the customer.

## Rationale

**Auditing happens per component** because the component making a decision is
the one that knows the inputs to it. Routing decisions elsewhere to be recorded
would mean either a synchronous dependency in the decision path or a record
reconstructed from partial information.

**Approval history is the unit of record** because for governance, the useful
question is who decided, not what changed. The latter is recoverable from state;
the former is not.

**External comparison is offered as the strong check** because it is the only
one whose evidence the platform does not produce.

## Implications

**For operators.** A complete picture of a request may require records from more
than one component. Retention and forwarding are deployment concerns.

**For integrators.** Audit records are produced by components, not by a central
service with a single interface.

**For compliance.** Governance changes carry proposer, approver and execution.
Apex usage is independently verifiable against the customer's own provider logs.

## Boundaries

This concept does not provide:

- **Tamper-evident log chaining.** There is no Merkle tree, hash chain or
  signing of log entries at the source that would make retrospective alteration
  detectable. Documents describing signed log chains describe a property that
  is not implemented.
- **WORM storage.** No write-once retention mechanism is provided; satisfying a
  retention obligation is a deployment responsibility.
- **A unified audit pipeline.** Records are produced per component, not merged
  into one stream by the architecture.
- **Routing of audit records to customer-controlled storage.** Separating
  provider-visible operational data from customer-visible security records is
  not an implemented mechanism.
- **A guaranteed correlation identifier across components.** Tracing a portal
  action through to a key operation is not asserted as an architectural
  property.

The independent verification described above is the control to rely on where
tamper-evidence is required, because its evidence is not under the platform's
control.

## References

- [ACD-101: CMK Governance Control Plane](cmk-governance-control-plane.md)
- [ACD-102: Portal & Multi-Party Authorization](portal-and-multi-party-authorization.md)
- [ACD-104: Identity & Authorization](identity-and-zero-trust-authorization.md)
- [ACD-201: Orbital — Job & Task Orchestration](orbital-job-and-task-orchestration.md)
