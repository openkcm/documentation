---
id: ACD-402
title: Resilience & Component Independence
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-402 Global Resilience & Sovereign Reconciliation
specified-by: ADD-401
---

# ACD-402: Resilience & Component Independence

## Purpose

Which components can continue without which others, and what the architecture
does — and does not — guarantee when they cannot reach one another.

## Context

A key management platform is in the path of every request its customers' systems
make. Its availability is therefore not a quality-of-service matter but a
functional one: a component that cannot operate stops the systems depending on
it.

The architecture's response is to minimise what must be reachable for ordinary
operation, and to make the dependencies that remain explicit rather than
incidental. This document states them plainly, including where no guarantee
exists.

## Concept

### Components hold their own state

CMK, the registry and Krypton are separate services, each with its own
persistence. An agent keeps the records for the keys in its span locally rather
than reading them from the root.

Ordinary operation within a component therefore does not route through another.
A component is unavailable to its own callers when it is down — not when a
different component is.

### Dependencies are explicit and few

| Dependency | Consequence when unavailable |
| :--- | :--- |
| An agent needs the root to **start** | It obtains its configuration at registration, so it cannot start without reaching the root. |
| An agent maintains a **heartbeat** to the root | The root's view of which agents are live becomes stale. |
| Cross-component **work** is dispatched asynchronously | Work is queued and reconciled rather than failing outright. |
| Protection **delegated** to another component | An operation requiring it cannot complete while that component is unreachable. |

The significant asymmetry is between starting and running. An agent that is
already running and holds its configuration is not dependent on the root for
operations within its span; an agent that restarts during an outage cannot come
back until the root is reachable.

### Work survives interruption because progress is recorded

Multi-component operations are dispatched as jobs and tasks whose status is
recorded as they proceed, and a key being re-protected records that it is
mid-operation. An interruption therefore leaves a resumable state with the
outstanding work identifiable, rather than an ambiguous one.

This is the architecture's substantive resilience property: not that failures
do not happen, but that a failure part-way through a multi-key operation does
not require reconstructing what was done.

### Redundancy at the external boundary

The root key may be protected by several permitted providers concurrently, so
the availability of the apex is not bound to any one external dependency. See
[ACD-302](root-of-trust-and-masterkey-bootstrap.md).

## Rationale

**Local state over shared state** because a component that reads another's store
inherits its availability. Giving agents their own persistence is what makes the
start/run asymmetry possible.

**Asynchronous dispatch over synchronous calls** for cross-component work,
because the alternative makes every multi-component operation fail whenever any
participant is briefly unavailable.

**Recorded progress over inferred progress** because the expensive failure is
not the interruption itself but the uncertainty afterwards.

## Implications

**For operators.** Plan for the start/run asymmetry: a rolling restart of agents
during a root outage will not recover. The root is the component whose
availability governs agent startup and administrative operations.

**For integrators.** A component being reachable does not imply its dependencies
are. Operations requiring delegated protection cross a component boundary and
can fail independently of the component being called.

**For compliance.** Interrupted key operations leave an inspectable record of
what completed.

## Boundaries

This concept does not provide:

- **A deadman switch.** No component pauses itself after losing contact with
  another for a configured period. Documents describing a "strict sovereign TTL"
  after which key serving stops describe a control that is not present.
- **State manifest reconciliation.** No component periodically emits an
  inventory of what it holds for another to compare against and correct. Drift
  detection, purge events and revocation triggered by such comparison are not
  implemented.
- **Defined disaster-recovery tiers.** The tiered scenarios and hydration
  sequence described in earlier revisions are not an implemented failover
  mechanism.
- **Cross-region failover.** Routing traffic to a surviving region, and
  rebuilding a chain there, are not provided by the architecture.
- **Autonomous scheduled rotation during a partition.** Whether rotation is
  scheduled at all is outside this concept; see
  [ACD-304](key-rotation-strategies-and-lifecycle-management.md).
- **An availability figure.** No uptime or continuity guarantee follows from
  this design; availability is a property of a deployment.

## References

- [ACD-201: Orbital — Job & Task Orchestration](orbital-job-and-task-orchestration.md)
- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
