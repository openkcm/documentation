---
id: ADD-502
title: Metrics & Health Introspection
type: Architecture Design Document
status: Active
date: 2026-11-16
---

# ADD-502: Metrics & Health Introspection

## Scope

What observability each service provides, and where it is absent.

## Current State

Instrumentation is **not uniform across the platform**, and that asymmetry is
the most important thing this document records.

| Service | Instrumentation |
| :--- | :--- |
| CMK | OpenTelemetry, used across the service and as the transport for audit events |
| Perimeter authorization service | A metrics package and a tracing package of its own |
| Krypton (root and agents) | **None found** — no OpenTelemetry and no Prometheus instrumentation in `internal/` or `cmd/` |

## The Krypton Gap

Krypton is the component that holds key material and performs cryptographic
operations, and it is the one without instrumentation. An operator cannot
currently obtain latency, throughput or error-rate telemetry from it by any
mechanism documented here.

This has three practical consequences worth stating plainly:

1. **Operational blindness where it matters most.** A key operation that is slow
   or failing is not observable from the component performing it. Diagnosis
   depends on what callers report.
2. **Performance claims are unfounded.** Any latency target for Krypton is
   currently unmeasurable in-process. This is why
   [ADR-604](../adr/sub-millisecond-latency-kpis-and-measurement.md) was
   superseded rather than amended: there is no apparatus to establish its
   targets against.
3. **Asynchronous work is observable only through its own records.** Job and
   task progress is readable through the orchestration layer
   ([ADD-401](orbital-library-and-task-dispatch.md)) and through key processing
   state ([ADD-204](key-lifecycle-states-and-key-tree.md)), not through metrics.

What *is* available from Krypton for operational purposes is state rather than
telemetry: key processing state with its job identifier, key version processing
state, and the startup validation that refuses an invalid configuration before
serving.

## Health Introspection

Health probing is provided by a separate service in the ecosystem rather than
by endpoints specified here. Its contract is not described in this document and
should be documented alongside that service.

## Proposed Remedy

The gap is raised for decision in
[ADR-904](../adr/krypton-observability-instrumentation.md), which sets out the
options, recommends adopting OpenTelemetry to match CMK, and proposes an initial
metric set together with a constraint against tenant and key identifiers
appearing in metric labels or span attributes.

## What This Document Needs Next

This is the one ADD whose subject is largely a gap rather than a mechanism. To
become a specification rather than a statement of absence, it needs:

- A metric set for Krypton: operation counts, latencies and error rates per
  interface, and the state of asynchronous work.
- A decision on whether Krypton adopts OpenTelemetry, as CMK has, so that the
  platform has one observability transport rather than two.
- The health probe contract, stated against the service that provides it.

Until then, an operator planning a deployment should assume Krypton is not
observable through metrics and provision accordingly.

## Source of Truth

| Subject | Basis |
| :--- | :--- |
| CMK OpenTelemetry usage | `cmk/internal/` — OpenTelemetry present across the service |
| CMK audit over OTLP | `cmk/internal/auditor/auditor.go` |
| Perimeter metrics and tracing | `extauthz/internal/metric/`, `extauthz/internal/tracing` |
| Absence in Krypton | `krypton/internal/`, `krypton/cmd/` — no OpenTelemetry or Prometheus instrumentation found on 2026-11-16 |

## References

- [ACD-105: Audit & Traceability](../acd/audit-and-traceability.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](key-lifecycle-states-and-key-tree.md)
- [ADD-401: Orbital Library & Task Dispatch](orbital-library-and-task-dispatch.md)
- [ADD-501: Audit Record Format](audit-record-format.md)
