---
id: ADD-204
title: Key Lifecycle States & Key Tree Traversal
type: Architecture Design Document
status: Active
date: 2026-11-16
implements: ACD-301, ACD-304
---

# ADD-204: Key Lifecycle States & Key Tree Traversal

## Scope

The runtime state of a key: its lifecycle state, the state of asynchronous work
upon it, and the structure through which a chain of keys is traversed.

The concept is in [ACD-301](../acd/key-hierarchy-and-roles.md). Rotation policy
is in [ACD-304](../acd/key-rotation-strategies-and-lifecycle-management.md).

## The Key Record

| Field | Notes |
| :--- | :--- |
| `id` | Key identity. |
| `name` | Operator-facing name. |
| `tenant_id` | Owning tenant. Present on every key. |
| `kind` | Which chain position this key occupies. |
| `parent_id` | Parent key. Absent for the apex. |
| `managed_by` | Which component manages this key. |
| `labels` | Per the kind's label specification. |
| `life_cycle_state` | See below. |
| `key_processing_state` | Asynchronous work state and job identifier. |
| `created_at`, `updated_at` | Unix-nanosecond timestamps. |

## Lifecycle States

| State | Value | Meaning |
| :--- | :--- | :--- |
| Pre-activation | `pre-activation` | Created, not yet usable. Every new key begins here. |
| Active | `active` | Usable for the operations its role permits. |
| Suspended | `suspended` | Temporarily withheld from use. Reversible. |
| Deactivated | `deactivated` | No longer used for new work. |
| Compromised | `compromised` | Marked compromised; not to be used. |
| Destroyed | `destroyed` | Material gone. Terminal. |

These correspond to the key states of NIST SP 800-57 Part 1. The set contains no
`deprecated` state; `deactivated` serves that purpose.

## Processing State

A key's lifecycle state says what the key is for. Its processing state says
whether asynchronous work upon it is outstanding.

| Value | Meaning |
| :--- | :--- |
| `pending` | Work accepted, not started. |
| `in-progress` | Work running. |
| `completed` | Work finished successfully. |
| `failed` | Work finished unsuccessfully. |

The processing state is recorded together with the identifier of the job
performing the work, which is how an in-flight operation is attributed to a
dispatched job rather than inferred from timing.

### Key version processing state

A key version carries its own, narrower processing state:

| Value | Meaning |
| :--- | :--- |
| `usable` | The version may be used. |
| `activating` | The version is being brought into use. |
| `re-wrapping` | The version's material is being re-protected under a new parent. |

A version is created `active` in lifecycle terms and `usable` in processing
terms, at revision 1.

## The Key Tree

A chain of keys is materialised as a tree of layers: an ordered collection in
which each element is the set of keys at one chain position.

Traversal is layer-wise and available in both directions:

| Traversal | Use |
| :--- | :--- |
| Keys by layer, ascending | Walk individual keys from apex toward data keys. |
| Keys by layer, descending | Walk individual keys from data keys toward the apex. |
| Layers, ascending | Walk whole layers from apex downward. |
| Layers, descending | Walk whole layers from data keys upward. |

Direction matters for correctness, not convenience. Re-protecting a chain after
a parent rotation proceeds from the rotated key downward, because each child's
new revision depends on its parent's new material. Resolving a data key to its
apex proceeds upward.

## Key Layers as Units of Work

Operations affecting a whole chain position are dispatched as jobs addressing a
*key layer*: a set of key identifiers, each pairing a key id with its tenant id.

This is the unit crossing the component boundary. A layer-wide operation is one
job carrying one layer's identifiers, rather than one job per key, and the pair
is serialised as the job's data. Tenant id travels with every identifier, so a
job carries no implicit tenant context.

Dispatch and delivery semantics are in
[ADD-401](orbital-library-and-task-dispatch.md).

## Source of Truth

| Subject | File |
| :--- | :--- |
| Key record, lifecycle states, processing state, key tree and traversal | `krypton/pkg/model/key.go` |
| Key version, version and revision, version processing state, AAD | `krypton/pkg/model/keyversion.go` |
| Key layer and key identifier as dispatched job data | `krypton/internal/orchestrator/keylayer.go` |

## References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](key-hierarchy-and-topology-configuration.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](key-version-revision-and-rewrap.md)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
