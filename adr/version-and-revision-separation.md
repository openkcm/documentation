---
id: ADR-305
title: Version & Revision as Separate Dimensions
type: Architecture Design Record
status: Active
date: 2026-11-16
supersedes: ADR-301
---

# ADR-305: Version & Revision as Separate Dimensions

## Status

Active. Records the decision implemented in `krypton`, and supersedes the IVK
architecture of [ADR-301](ivk-architecture.md).

## Context

Rotating a key in an envelope chain has an obvious failure mode. If rotating a
key means replacing its material, and every key beneath it is protected by that
material, rotation near the top cascades into regenerating everything below —
and re-encrypting the data the bottom layer protects. Rotation frequency then
becomes bounded by data volume, which inverts the relationship between hygiene
and scale that rotation exists to serve.

[ADR-301](ivk-architecture.md) proposed solving this with an additional key
layer, the Internal Versioned Key, inserted between application keys and the
external provider. That layer was never built.

## Decision

A key's protected form carries **two independent numbers**:

- **Version** — which key material this is.
- **Revision** — which wrapping of that material is current.

Generating new material advances the version. Re-protecting existing material
under a new parent advances the revision and leaves the material untouched.

A key version is identified by the composite `(tenant_id, key_id, version,
revision)`, and that tuple is bound into the authenticated data of every
protection operation. A key version also records **which version of its parent**
protected it, which is what makes a required re-wrap decidable rather than
inferred.

## Consequences

**Positive.** Rotating a parent costs work proportional to the number of keys
directly beneath it, not to data volume. Data encrypted under a data key is
never implicated by an upper rotation. The parent-version record means
outstanding re-wraps are identifiable, so an interrupted re-protection is
resumable rather than ambiguous. Binding the full composite into authenticated
data means a protected value cannot be replayed under a different tenant, key,
version or revision — including an older revision of the same key.

**Negative.** Two numbers where callers may expect one. A cached reference to a
key version can be superseded by a re-protection without the key's material
having changed, which clients must tolerate.

**Neutral.** No additional key layer is introduced, so the chain's depth remains
purely a deployment decision.

## References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ACD-304: Key Rotation & Lifecycle Management](../acd/key-rotation-strategies-and-lifecycle-management.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](../add/key-version-revision-and-rewrap.md)
- [ADR-301: The IVK Architecture](ivk-architecture.md) — superseded
