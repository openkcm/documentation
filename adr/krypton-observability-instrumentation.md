---
id: ADR-904
title: Krypton Observability Instrumentation
type: Architecture Design Record
status: Proposed
date: 2026-11-16
---

# ADR-904: Krypton Observability Instrumentation

## Status

**Proposed.** Raised on 2026-11-16 from a finding in
[ADD-502](../add/metrics-and-health-introspection.md). No decision has been
taken; this record states the problem, the options and a recommendation so that
one can be.

## Context

Instrumentation across the platform is uneven, and it is uneven in the worst
possible direction.

| Service | Instrumentation |
| :--- | :--- |
| CMK | OpenTelemetry, used across the service and as the transport for audit events |
| Perimeter authorization service | Its own metrics and tracing packages |
| **Krypton (root and agents)** | **None** — no OpenTelemetry and no Prometheus in `internal/` or `cmd/` |

Krypton is the component that holds key material, performs every cryptographic
operation, and sits in the path of the requests its customers' systems make. It
is the component whose latency and error rate matter most, and it is the one
that reports neither.

Three consequences follow, each already visible:

1. **Diagnosis depends on callers.** A slow or failing key operation is not
   observable from the component performing it. An operator learns about it from
   whatever is downstream, which is also the slowest path to a cause.
2. **Performance claims have no basis.**
   [ADR-604](sub-millisecond-latency-kpis-and-measurement.md) had to be
   superseded rather than amended precisely because there is no apparatus
   against which its targets could be established. Any future latency
   commitment is unfounded until this is addressed.
3. **Asynchronous work is observable only through its own state.** Job and task
   progress can be read through the orchestration layer
   ([ADD-401](../add/orbital-library-and-task-dispatch.md)) and through key
   processing state ([ADD-204](../add/key-lifecycle-states-and-key-tree.md)).
   That is state, not telemetry: it answers "what is outstanding" but not "how
   long is this taking, and is that changing".

## Options

### 1. Adopt OpenTelemetry in Krypton

Matches CMK, which already uses it and already carries audit events over OTLP.
The platform would have one observability transport, and a collector deployed
for CMK would serve Krypton without additional infrastructure.

### 2. Instrument Krypton with Prometheus directly

A simpler scrape model and a smaller dependency surface. It would, however,
leave the platform with two observability stacks and two things for an operator
to deploy and correlate.

### 3. Leave it, and rely on caller-side measurement

Zero cost now. It keeps diagnosis dependent on downstream components, leaves
performance targets unfounded, and means the gap is rediscovered by whoever next
needs to answer a latency question under pressure.

## Recommendation

**Option 1.** The deciding consideration is not technical merit but
consistency: CMK's audit path already rides OTLP, so a collector exists in any
complete deployment. Adding a second stack to serve one component is cost
without compensating benefit.

## Proposed Initial Metric Set

Enough to answer the questions that are currently unanswerable, and no more:

| Area | Measures |
| :--- | :--- |
| gRPC interfaces | Request count, latency distribution and error rate per service and method — admin, agents, sealer at the root; keys, key versions, tenants, sealer at agents. |
| KMIP | The same, where the listener is enabled. |
| Protection operations | Seal and unseal count and latency, by sealer type. |
| Re-wrap | Jobs started, completed and failed; duration; the number of key versions currently in `re-wrapping`. |
| Agents | Registered agent count; time since last heartbeat per agent name. |
| Vaults | Operation count, latency and error rate by vault type. |
| Startup | Whether chain and topology validation passed, and which rule failed when it did not. |

### Cardinality and disclosure constraint

**Tenant identifiers, key identifiers and key names must not appear as metric
labels or span attributes.** Two reasons, either sufficient on its own: they are
unbounded, so they would make cardinality grow with the customer base; and
telemetry from a key management service is itself sensitive — a metrics endpoint
carrying tenant and key identifiers discloses the shape of the estate to anyone
who can read it.

This constraint is the part most easily lost in implementation, because adding a
tenant label is the obvious thing to do when debugging. It should be enforced in
review, not left to discipline.

## Consequences

**Positive.** Latency, throughput and error rate become measurable at the
component that determines them. A performance record can be written against real
data, replacing the superseded ADR-604. One observability transport across the
platform. Re-wrap progress becomes observable as rate and duration rather than
only as outstanding state.

**Negative.** Instrumentation sits in the cryptographic hot path and has a cost
that must be measured rather than assumed. The disclosure constraint above adds
a review burden. Adopting OpenTelemetry adds dependencies to a component whose
dependency surface is deliberately small — a consideration that deserves weight
in a service holding key material.

**Neutral.** Health probing stays with the service that provides it today; this
record does not propose moving it.

## References

- [ADD-502: Metrics & Health Introspection](../add/metrics-and-health-introspection.md)
- [ADD-401: Orbital Library & Task Dispatch](../add/orbital-library-and-task-dispatch.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](../add/key-lifecycle-states-and-key-tree.md)
- [ADR-604: Sub-Millisecond Latency KPIs and Measurement](sub-millisecond-latency-kpis-and-measurement.md) — superseded
