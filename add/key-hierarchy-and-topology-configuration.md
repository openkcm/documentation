---
id: ADD-201
title: Key Hierarchy & Topology Configuration Contract
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-201 Hierarchical Envelope Encryption
implements: ACD-301
---

# ADD-201: Key Hierarchy & Topology Configuration Contract

## Scope

The configuration contract for Krypton's key hierarchy and topology: the schema
an operator writes, the rules applied to it at startup, and the diagnostics
emitted when it is rejected.

The architectural concept is in [ACD-301](../acd/key-hierarchy-and-roles.md).
This document is the specification an operator needs before writing a
configuration file.

## Hierarchy Schema

```yaml
hierarchy:
  name: <string>
  key_specs:
    - kind: <string>
      role: root | kek | tek | dek
      algorithm: AES256
      labels_spec: <label schema>
```

| Field | Type | Notes |
| :--- | :--- | :--- |
| `name` | string | Must be non-empty. |
| `key_specs` | ordered list | Must be non-empty. List order defines parentage: each entry's parent is the entry before it. |
| `kind` | string | Arbitrary, unique within the hierarchy. Carries no semantics; `role` does. |
| `role` | enum | One of `root`, `kek`, `tek`, `dek`. |
| `algorithm` | enum | `AES256` is the only accepted value. |
| `labels_spec` | label schema | The label contract keys of this kind must satisfy. |

### Role-derived usage

Usage is derived from `role`, not configured:

| Role | Usage mask |
| :--- | :--- |
| `root`, `kek`, `tek` | Wrap, Unwrap |
| `dek` | Encrypt, Decrypt |
| unrecognised | None |

### Hierarchy validation rules

Applied by `KeyHierarchy.Validate()`:

| Rule |
| :--- |
| `name` is non-empty. |
| `key_specs` is non-empty. |
| The first entry has role `root`. |
| Exactly one entry has role `root`. |
| Where more than one entry exists, the last has role `dek`. |
| Every entry that is neither first nor last has role `kek` or `tek`. |
| All `kind` values are unique. |
| Every `algorithm` is `AES256`. |

A single-entry hierarchy whose one key has role `root` is valid; the
last-entry-must-be-`dek` rule applies only when more than one entry exists.

### Lookup helpers

`KeyHierarchy` exposes `FindKeySpec`, `FindParentKeySpec`, `IndexOf`,
`KindsBetween(start, end)` and `SegmentContains(segment, kind)`. `KindsBetween`
returns the inclusive span between two kinds and is the basis of every segment
range check below.

## Topology Schema

```yaml
topology:
  segments:
    - name: <string>
      segment:
        start_kind: <kind>
        end_kind: <kind>
      key_bindings:
        <kind>:
          cryptor: <cryptor spec>
          sealer: <sealer spec>
          parent_key_provider:
            agent_name: root | <segment name>
```

The root segment is configured separately from `topology.segments`; the latter
holds agent segments only.

| Binding field | Required where |
| :--- | :--- |
| `cryptor` | Every bound kind in every segment. The root key is the sole exception. |
| `sealer` | Mandatory on an agent segment's `start_kind`. |
| `parent_key_provider` | Mandatory on an agent segment's `start_kind`. Optional elsewhere; validated wherever present. |

### Binding coverage

Bindings must cover a segment's inclusive range exactly. A kind inside the range
with no binding and a binding for a kind outside the range are both startup
failures. In the root segment only, a key with role `root` may have no binding.

## Startup Diagnostics

Every rule below is enforced before the process serves traffic. Error
identifiers are the exported sentinels in
`krypton/internal/spec/hierarchy_validation.go:10-32`, and the message column is
what appears in the startup failure.

### Any segment

| Error identifier | Message |
| :--- | :--- |
| `ErrSegmentStartKindNotInHierarchy` | segment start kind not found in hierarchy |
| `ErrSegmentEndKindNotInHierarchy` | segment end kind not found in hierarchy |
| `ErrSegmentStartAfterEnd` | segment start kind must not come after end kind in hierarchy |
| `ErrSegmentBindingsMissing` | key binding missing for key kind in segment range |
| `ErrSegmentBindingsExtra` | key binding found for key kind outside segment range |
| `ErrBindingMissingCryptor` | key binding must have a cryptor |

### Root segment

| Error identifier | Message |
| :--- | :--- |
| `ErrRootSegmentStartNotFirst` | root segment must start at hierarchy's first key |
| `ErrRootSegmentEndIsTek` | root segment end kind must not have role tek |

### Agent segment

| Error identifier | Message |
| :--- | :--- |
| `ErrAgentSegmentStartNotTek` | agent segment must start with a tek role key |
| `ErrAgentSegmentContainsRoot` | agent segment must not contain the root role key |
| `ErrAgentSegmentEndIsRoot` | agent segment end kind must not have role root |
| `ErrAgentSegmentEndIsTek` | agent segment end kind must not have role tek unless single-key segment |
| `ErrAgentSegmentStartMissingParentKeyProvider` | agent segment tek start key must have a parent key provider |
| `ErrTekBindingMissingSealer` | tek key binding must have a sealer |

The end-kind role checks are skipped where `start_kind` equals `end_kind`, which
is how a single-key `tek` segment is permitted.

### Topology

| Error identifier | Message |
| :--- | :--- |
| `ErrTopologyDuplicateSegmentName` | duplicate topology segment name |
| `ErrParentKeyProviderNotResolvable` | parent key provider agent name does not resolve to root or any topology segment |
| `ErrParentKeyProviderKeyNotInParentSegment` | parent key provider's segment does not contain the parent key kind |

Segment-scoped failures are wrapped with the segment name and index; parent
provider failures are wrapped with `root bindings` or the owning segment name.

### Parent provider resolution

For each binding declaring a `parent_key_provider`:

1. `agent_name` must resolve to the literal `root` or to a declared segment
   name. The root segment is registered under the name `root`.
2. The parent kind is the hierarchy entry immediately preceding the bound kind.
   A bound kind at index 0 has no parent and the check is skipped.
3. The parent kind's index must fall within the named provider's inclusive
   segment range.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Roles, usage mask, key spec fields, accepted algorithms | `krypton/internal/spec/keyspec.go` |
| Hierarchy structure, validation, lookup helpers | `krypton/internal/spec/keyhierarchy.go` |
| Segment and topology validation, error sentinels | `krypton/internal/spec/hierarchy_validation.go` |

Entry points: `ValidateSegmentAgainstHierarchy` (line 35), `ValidateRootSegment`
(line 76), `ValidateAgentSegment` (line 109),
`ValidateTopologyAgainstHierarchy` (line 161).

## References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](key-lifecycle-states-and-key-tree.md)
