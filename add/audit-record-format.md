---
id: ADD-501
title: Audit Record Format
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-501 Cryptographic Audit & Traceability
implements: ACD-105
---

# ADD-501: Audit Record Format

## Scope

How audit events are produced and emitted, which components produce them, and
what properties the resulting records have.

The concept is in [ACD-105](../acd/audit-and-traceability.md).

## Emission Mechanism

CMK's auditor emits audit events as **OpenTelemetry log records**. An event is
constructed with its metadata and sent as structured log data through an OTLP
audit path.

Two consequences follow. Audit records travel the same transport as other
telemetry, so any OTLP-capable collector can receive them without a bespoke
integration. And an audit record is a log record rather than a database row,
which means retention, routing and immutability are properties of the collector
and its storage, not of CMK.

## Structure

| Element | Role |
| :--- | :--- |
| Auditor | Constructed with configuration; holds the emission path and is closed on shutdown. |
| Event metadata | Resolved from the request context at emission time. |
| Event construction | A per-event function builds the log record from the metadata. |
| Send | Emits the constructed record. |

Metadata is resolved from context rather than supplied by callers, so a caller
cannot omit or falsify the contextual fields of an event it raises.

## Audited Subjects

| Subject | File |
| :--- | :--- |
| Authorization decisions | `cmk/internal/auditor/authz.go` |
| Key actions | `cmk/internal/auditor/key.go` |
| System actions | `cmk/internal/auditor/system.go` |

Because administrative change moves through the approval lifecycle of
[ADD-104](workflow-and-portal-contracts.md), the record of a governance change
covers who proposed it, who approved it and when it executed — not only that
state changed.

## Other Producers

The perimeter authorization service maintains its own audit path with queueing,
described in [ADD-302](transport-identity-and-authorization.md). A denial there
never reaches CMK and so never appears in CMK's records.

There is no merged stream. Reconstructing a request's full history means reading
records from each component that handled it.

## Properties Not Provided

Stated explicitly, because audit guarantees are relied upon precisely when they
matter:

- **No tamper-evidence.** Records are not hash-chained, Merkle-tree committed or
  individually signed at the point of production. Retrospective alteration of
  stored records is not detectable by any mechanism in this system.
- **No WORM storage.** Write-once retention is a property of whatever receives
  the OTLP stream, not of the platform.
- **No guaranteed cross-component correlation identifier.** Tracing a portal
  action through to a key operation is not asserted.
- **No routing split between provider-visible and customer-visible records.**

Where tamper-evidence is required, the control to rely on is the independent
comparison described in [ACD-105](../acd/audit-and-traceability.md): operations
against the chain apex appear in the customer's own external provider logs,
which the platform does not control.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Auditor construction, metadata resolution, emission | `cmk/internal/auditor/auditor.go` |
| Audited subjects | `cmk/internal/auditor/authz.go`, `key.go`, `system.go` |
| Perimeter audit path | `extauthz/internal/audit/`, `auditqueue/` |

## References

- [ACD-105: Audit & Traceability](../acd/audit-and-traceability.md)
- [ADD-104: Workflow & Portal Contracts](workflow-and-portal-contracts.md)
- [ADD-302: Transport Identity & Authorization Mapping](transport-identity-and-authorization.md)
- [ADD-502: Metrics & Health Introspection](metrics-and-health-introspection.md)
