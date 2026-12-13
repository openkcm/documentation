---
id: ADD-204
title: Key Lifecycle States & Key Tree Traversal
type: Architecture Design Document
status: Active
version: 3.0
date: 2026-12-13
implements: ACD-301, ACD-304
verified-against: krypton @ 0.4.0
---

# ADD-204: Key Lifecycle States & Key Tree Traversal

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | First specification. |
| 2.0 | 2026-12-10 | Document control and numbered sections. |
| 3.0 | 2026-12-13 | Full reference treatment: complete record definitions with JSON field names, the processing state as a structured type, the traversal API, the state diagram, and the distinction from CMK's governance states. |

## 1. Scope

The runtime state of a key in Krypton: its lifecycle state, the state of
asynchronous work upon it, the versions beneath it, and the structure through
which a chain of keys is traversed.

The concept is in [ACD-301](../acd/key-hierarchy-and-roles.md). Rotation policy
is in [ACD-304](../acd/key-rotation-strategies-and-lifecycle-management.md).

**This document covers Krypton's cryptographic lifecycle states only.** CMK
maintains a separate, larger set of *governance* states answering a different
question; see [ADD-101](cmk-control-plane-and-registry.md) §3 and
[ACD-101](../acd/cmk-governance-control-plane.md) §3.2. Conflating the two is
the most common error in this area.

## 2. The Key Record

| Field | JSON name | Go type | Notes |
| :--- | :--- | :--- | :--- |
| ID | `id` | `string` | Key identity. |
| Name | `name` | `string` | Operator-facing name. |
| TenantID | `tenant_id` | `string` | Owning tenant. Present on every key. |
| Kind | `kind` | `KeyKind` | Which chain position this key occupies. |
| ParentID | `parent_id` | `*string` | Parent key. **Nil for the apex** — the only key without one. |
| ManagedBy | `managed_by` | `string` | Which component manages this key. |
| Labels | `labels` | `Labels` | Per the kind's label specification. |
| LifeCycleState | `life_cycle_state` | `KeyLifeCycleState` | See §3. |
| KeyProcessingState | `key_processing_state` | `KeyProcessingState` | See §4. |
| CreatedAt | `created_at` | `clock.UnixNano` | Creation time. |
| UpdatedAt | `updated_at` | `clock.UnixNano` | Last modification. |

`ParentID` being a pointer rather than a string is how "no parent" is
represented without a sentinel value. Exactly one key per chain — the apex —
carries nil, and that is a structural invariant rather than a convention.

`ManagedBy` records which component is responsible for a key, which is what
makes a span assignment observable on the key itself rather than only in the
topology.

## 3. Lifecycle States

| State | Value | Meaning |
| :--- | :--- | :--- |
| Pre-activation | `pre-activation` | Created, not yet usable. Every new key begins here. |
| Active | `active` | Usable for the operations its role permits. |
| Suspended | `suspended` | Temporarily withheld from use. **Reversible.** |
| Deactivated | `deactivated` | No longer used for new work. |
| Compromised | `compromised` | Marked compromised; not to be used. |
| Destroyed | `destroyed` | Material gone. Terminal. |

```mermaid
stateDiagram-v2
    [*] --> pre_activation: announce
    pre_activation --> active: activate
    active --> suspended: suspend
    suspended --> active: resume
    active --> deactivated
    active --> compromised: mark-compromised
    suspended --> compromised: mark-compromised
    deactivated --> destroyed
    compromised --> destroyed
    destroyed --> [*]
```

These correspond to the key states of NIST SP 800-57 Part 1.

### 3.1 Two states that are frequently confused

`suspended` and `deactivated` are not synonyms. **Suspension is reversible** —
a key is withheld and may return. **Deactivation is not** a pause; the key is
withdrawn from new work. Material describing a single "disabled" state, or
mapping `deactivated` onto a reversible condition, loses the distinction that
makes suspension usable as an incident response.

There is **no `deprecated` state.** Documents mapping a `DEPRECATED` state onto
KMIP's `Deactivated` describe a set that does not match the implementation.

### 3.2 Operator surface

| Command | Transition |
| :--- | :--- |
| `kr announce` | → `pre-activation` |
| `kr activate` | `pre-activation` → `active` |
| `kr suspend` | `active` → `suspended` |
| `kr mark-compromised` | → `compromised` |

See [ADD-105](krypton-operator-cli.md).

## 4. Processing State

A key's lifecycle state says what the key is for. Its **processing state** says
whether asynchronous work upon it is outstanding, and which job is doing it.

`KeyProcessingState` is a structured type, not a bare string:

| Field | JSON name | Go type | Notes |
| :--- | :--- | :--- | :--- |
| Status | `status` | `KeyProcessingStatus` | See below. |
| JobID | `job_id` | `string` | Omitted when empty. Identifies the dispatched job. |

| Status | Value |
| :--- | :--- |
| Pending | `pending` |
| In progress | `in-progress` |
| Completed | `completed` |
| Failed | `failed` |

Carrying the job identifier alongside the status is what makes an in-flight
operation **attributable**. Without it, "in-progress" is an assertion that
something is happening somewhere; with it, the operation can be located in the
orchestration layer ([ADD-401](orbital-library-and-task-dispatch.md)) and its
progress read rather than guessed.

`KeyProcessingStatus.IsOneOf(...)` is provided for state tests, and the valid
set is enumerated so an unrecognised value is detectable rather than silently
treated as unknown-but-acceptable.

## 5. Key Versions

A key has versions; a version has revisions. The full record and the re-wrap
orchestration are in [ADD-203](key-version-revision-and-rewrap.md). The parts
needed here:

| Field | Purpose |
| :--- | :--- |
| `version` | Which key material. |
| `revision` | Which wrapping of that material. |
| `parent_key_id`, `parent_key_version` | Which parent, and which of its versions, performed the protection. |
| `processing_state` | `usable`, `activating`, or `re-wrapping`. |

A key's lifecycle state and its versions' processing states answer different
questions, and both can be in motion at once: a key can be `active` while one
of its versions is `re-wrapping`.

## 6. The Key Tree

A chain of keys is materialised as `KeyTree`, defined as `[][]Key` — an ordered
collection in which each element is the set of keys at one chain position.

The outer index is the chain position; the inner slice is every key at that
position. This shape is what makes layer-scoped work natural: a whole position
is one element, not a filtered scan.

### 6.1 Traversal API

`KeyTree` exposes four iterators, returning Go iterator sequences:

| Method | Yields | Direction |
| :--- | :--- | :--- |
| `IterKeysByLayerAsc()` | `[]Key` per layer | Apex → data keys |
| `IterKeysByLayerDsc()` | `[]Key` per layer | Data keys → apex |
| `IterLayerAsc()` | `KeyKind` per layer | Apex → data keys |
| `IterLayerDsc()` | `KeyKind` per layer | Data keys → apex |

The `KeyTreeTraverser` interface abstracts these so that code needing a
direction need not depend on the concrete tree type.

### 6.2 Why direction is a correctness concern

Direction matters for correctness, not convenience.

**Re-protection after a parent rotation proceeds downward.** Each child's new
protection depends on its parent's new material already being in place;
processing a child before its parent would seal it under material that is about
to be superseded.

**Resolving a data key to its apex proceeds upward.** Each unwrap needs its
parent, so the chain is walked toward the root.

Two of the four iterators exist because both orders are needed, and the pair
that yields kinds rather than keys exists because some operations plan over
positions before touching any key.

### 6.3 Operator surface

`kr get parent-keys` and `kr get descendant-keys` expose the two directions as
commands. See [ADD-105](krypton-operator-cli.md) §4.3.

## 7. Key Layers as Units of Work

Operations affecting a whole chain position are dispatched as jobs addressing a
*key layer*:

| Type | Field | JSON name | Notes |
| :--- | :--- | :--- | :--- |
| `KeyLayer` | `Identifiers` | `identifiers` | The keys at one position. |
| `KeyIdentifier` | `ID` | `id` | Key identity. |
| `KeyIdentifier` | `TenantID` | `tenant_id` | Owning tenant. |

This is the unit crossing the component boundary. A layer-wide operation is one
job carrying one layer's identifiers rather than one job per key.

**Tenant travels with every identifier.** A job therefore carries no implicit
tenant context, and a task processed in the wrong place cannot resolve to
another tenant's key. In a system whose isolation is enforced in the
application rather than by the database
([ADD-402](tenant-isolation-and-persistence.md)), that explicitness is the
control.

Dispatch and delivery semantics are in
[ADD-401](orbital-library-and-task-dispatch.md).

## 8. Failure Modes

| Condition | Observable as |
| :--- | :--- |
| Asynchronous work failed | `key_processing_state.status = failed`, with `job_id` identifying the job. |
| Work dispatched but not started | `pending`, with `job_id`. |
| Re-wrap interrupted mid-chain | Affected versions in `re-wrapping` with revisions not advanced; identifiable and resumable. |
| Unrecognised processing status | Detectable — the valid set is enumerated. |
| Key with nil `parent_id` that is not the apex | Structural inconsistency; the apex is the only key permitted no parent. |

## 9. Source of Truth

| Subject | File |
| :--- | :--- |
| Key record, lifecycle states, processing state and status, key tree and traversal | `krypton/pkg/model/key.go` |
| Key version record, version and revision, version processing state, AAD | `krypton/pkg/model/keyversion.go` |
| Key layer and key identifier as dispatched job data | `krypton/internal/orchestrator/keylayer.go` |
| Operator commands over these transitions | `krypton/cli/cmd/` |

## 10. References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ACD-304: Key Rotation & Lifecycle Management](../acd/key-rotation-strategies-and-lifecycle-management.md)
- [ADD-101: CMK Control Plane & Registry](cmk-control-plane-and-registry.md) — governance states
- [ADD-105: Krypton Operator CLI](krypton-operator-cli.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](key-version-revision-and-rewrap.md)
- [ADD-401: Orbital Library & Task Dispatch](orbital-library-and-task-dispatch.md)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
