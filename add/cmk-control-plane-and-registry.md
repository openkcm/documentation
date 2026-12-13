---
id: ADD-101
title: CMK Control Plane & Registry
type: Architecture Design Document
status: Active
version: 2.0
date: 2026-12-11
implements: ACD-101, ACD-103
verified-against: cmk @ main, registry @ main
---

# ADD-101: CMK Control Plane & Registry

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | First specification. Established the two services' domain models. |
| 2.0 | 2026-12-11 | Added the governance key state machine; added replica keys; added instrumentation and the per-tenant authorization refresh. |

## 1. Scope

The domain models of the two governance services, the governance key state
machine, and the structure of the CMK daemon.

Concepts are in [ACD-101](../acd/cmk-governance-control-plane.md) and
[ACD-103](../acd/registry-tenant-and-system-inventory.md).

## 2. CMK Binaries

| Binary | Purpose |
| :--- | :--- |
| `cmkd` | The governance daemon. |
| `cmkctl` | Command-line administration. |
| `clientData` | Client data handling. |

Krypton has its own operator CLI, `kr`, specified in
[ADD-105](krypton-operator-cli.md). The two are separate tools against separate
services and are not interchangeable.

## 3. Governance Key State Machine

A key's **governance state** records where it stands administratively. It is
distinct from the cryptographic lifecycle state in
[ADD-204](key-lifecycle-states-and-key-tree.md), and the two are not
interchangeable — see [ACD-101 §3.2](../acd/cmk-governance-control-plane.md).

| State | Meaning |
| :--- | :--- |
| `PENDING_CREATION` | Creation requested, not yet complete. |
| `PENDING_REGISTRATION` | Registration of an existing external key in progress. |
| `PENDING_IMPORT` | Import of key material in progress. |
| `IMPORT_FAILED` | An import was attempted and did not succeed. |
| `ENABLED` | Available for use, subject to cryptographic readiness. |
| `DISABLED` | Administratively withheld. |
| `DETACHING` | Being detached from its binding. |
| `DETACHED` | No longer bound. |
| `PENDING_DELETION` | Deletion requested, not yet complete. |
| `DELETED` | Removed. |
| `FORBIDDEN` | Access to the key is not permitted. |
| `ERROR` | A fault state. |
| `UNKNOWN` | State could not be determined. |

### 3.1 Why the pending and failure states exist

Four of the thirteen states (`PENDING_CREATION`, `PENDING_REGISTRATION`,
`PENDING_IMPORT`, `PENDING_DELETION`) represent work in flight, and three
(`IMPORT_FAILED`, `ERROR`, `UNKNOWN`) represent conditions where the outcome is
not success.

This matters operationally. Governance actions reach external systems through
plugins, and an external system can accept a request, take time over it, and
fail. A state model with only success and failure would force an operator to
distinguish "still importing" from "import failed" by waiting. `IMPORT_FAILED`
in particular is distinct from `ERROR` because it says which operation failed,
which is what tells an operator whether to retry the import or investigate the
binding.

`UNKNOWN` is not a defect. A governance record describing an object in an
external system can genuinely lose track of it — and a state that admits this is
safer than one that guesses.

## 4. CMK Domain Model

| Group | Entities |
| :--- | :--- |
| Tenancy | Tenant, tenant configuration, keystore configuration, management configuration |
| Keys | Key, key version, key configuration, key label, base label |
| Replication | Replica key |
| Keystores | Keystore |
| Systems | System, system property, system group, system group coverage, and their joins |
| Identity | Group |
| Certificates | Certificate, client certificate, certificate subject, certificate request arguments |
| Classification | Tag |
| Events | Event |

Keys and key versions appear here as **governance records** — identity,
configuration, labels and governance state — not as key material. Material is
held and operated in Krypton, as described in
[ADD-102](krypton-root-authority-services.md).

**Replica keys** are modelled separately from keys. A replica is a copy of a
key's governance record associated with a different location; keeping it as its
own entity rather than a field on the key means a key and its replicas can carry
independent state, which is necessary when a replica's own creation or import
can fail while the original is healthy.

## 5. CMK Internal Structure

| Package | Responsibility |
| :--- | :--- |
| `api`, `apiregistry`, `handlers` | Served interfaces. |
| `authz` | Application-level authorization, with per-tenant allow-list refresh. See [ADD-302](transport-identity-and-authorization.md). |
| `workflow` | The approval lifecycle. See [ADD-104](workflow-and-portal-contracts.md). |
| `auditor` | Audit emission. See [ADD-501](audit-record-format.md). |
| `multitenancy` | Schema-per-tenant provisioning and search path handling. See [ADD-402](tenant-isolation-and-persistence.md). |
| `plugins`, `pluginregistry` | The plugin catalog. See [ADD-404](plugin-catalog.md). |
| `notifier` | Outbound notification. |
| `async`, `event-processor` | Asynchronous and event-driven work, including signed task dispatch and reconciliation. |
| `manager` | Domain operations, including key metrics. |
| `daemon` | Process structure, including keystore pool monitoring. |
| `controllers`, `operator` | Reconciliation. |
| `db`, `repo`, `model` | Persistence, tracing and domain types. |
| `config`, `featureflags`, `constants` | Configuration. |
| `errs`, `apierrors`, `log`, `middleware` | Cross-cutting concerns. |

### 5.1 Instrumentation

CMK emits metrics for key operations and monitors the keystore connection pool,
and database access is traced. Audit events are emitted as OpenTelemetry log
records ([ADD-501](audit-record-format.md)).

This is one half of an asymmetry worth knowing about: Krypton has no equivalent
instrumentation. [ADD-502](metrics-and-health-introspection.md) records the gap
and what it costs.

### 5.2 Tenant scoping of asynchronous work

Tenant identity is validated in batch and fan-out task payloads rather than
assumed from the dispatching context. Asynchronous work crosses process
boundaries, and a task that carried an implicit tenant would be a task whose
scope depended on where it was processed.

## 6. Registry Domain Model

The registry is a separate service with its own persistence.

| Entity | Purpose |
| :--- | :--- |
| Tenant | The customer entity. |
| Tenant configuration | Settings under which a tenant operates. |
| Tenant status | Operational readiness, tracked apart from configuration. |
| System | The unit of inventory. |
| Regional system | A system's presence in a particular region. |
| Auth | Authorization data needed to serve the above. |

There is **no service or application entity**. Systems are the inventory unit,
and nothing maps inventory levels onto key chain positions.

Regional system is where data residency lives. Krypton's own tenant records
carry no region, because regional scope is not Krypton's decision.

### 6.1 Registry internal structure

| Package | Responsibility |
| :--- | :--- |
| `model` | Domain types. |
| `repository` | Persistence. |
| `service` | Served operations. |
| `validation` | Input validation. |
| `interceptor` | Request interception. |
| `config` | Configuration. |

## 7. Source of Truth

| Subject | File |
| :--- | :--- |
| CMK binaries | `cmk/cmd/` |
| Governance key states | `cmk/internal/api/cmk/generated/api.go` |
| CMK domain model | `cmk/internal/model/` |
| Replica keys | `cmk/internal/model/replica_key.go` |
| Key metrics | `cmk/internal/manager/key_metrics.go` |
| Keystore pool monitoring | `cmk/internal/daemon/keystore_pool_monitor.go` |
| Database tracing | `cmk/internal/db/tracing.go` |
| Signed task dispatch and reconciliation | `cmk/internal/event-processor/reconciler.go` |
| Registry domain model | `registry/internal/model/` |
| Registry internal packages | `registry/internal/` |

## 8. References

- [ACD-101: CMK Governance Control Plane](../acd/cmk-governance-control-plane.md)
- [ACD-103: Registry — Tenant & System Inventory](../acd/registry-tenant-and-system-inventory.md)
- [ADD-104: Workflow & Portal Contracts](workflow-and-portal-contracts.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](key-lifecycle-states-and-key-tree.md)
- [ADD-402: Tenant Isolation & Persistence](tenant-isolation-and-persistence.md)
- [ADD-502: Metrics & Health Introspection](metrics-and-health-introspection.md)
