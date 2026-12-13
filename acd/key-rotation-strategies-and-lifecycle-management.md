---
id: ACD-304
title: Key Rotation & Lifecycle Management
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-304 Key Rotation Strategies & Lifecycle Management
specified-by: ADD-203, ADD-204
---

# ACD-304: Key Rotation & Lifecycle Management

## Purpose

How a key enters service, how it leaves it, and what rotating a key high in a
chain costs the keys and data beneath it.

## Context

Rotation in a deep key chain has an obvious failure mode. If rotating a key
means replacing its material, and every key beneath it is protected by that
material, then rotating near the top of a chain cascades into regenerating
everything below — and re-encrypting the data protected by the bottom layer.
Under that model, rotation frequency is bounded by the volume of data in the
system, which inverts the intended relationship between hygiene and scale.

The architecture avoids this by separating the material of a key from its
protection, so that rotation upward propagates as re-protection rather than
regeneration.

## Concept

### Keys enter service in two steps

A key becomes usable through two distinct operations: it is first announced,
then activated. Both are addressed at a tenant, a key, or a specific key
version.

Separating them means the existence of a key and its usability are independent
facts. A key can be present, known to the components that will use it, and not
yet in service — so the moment it enters service is an explicit act rather than
a side effect of creation. This matters most when a key must exist in several
places before any of them begins using it.

### Lifecycle is a defined sequence of states

A key progresses through states from creation to destruction, including a
reversible withheld state and terminal states for compromise and destruction.
The states and their meanings are specified in
[ADD-204](../add/key-lifecycle-states-and-key-tree.md), and follow NIST
SP 800-57 Part 1.

### Rotating a parent re-protects its children

A key's protected form is identified by two numbers: which material it is, and
which protection of that material is current. Generating new material advances
the first; re-protecting existing material under a new parent advances the
second.

Rotating a key therefore has a bounded consequence. Its children keep their
material and gain a new protection; their children are untouched, because
nothing about them changed. Data encrypted under a data key is never implicated,
because the data key's material is the same material it always was.

This is the property that makes rotation independent of data volume. The work of
rotating a key is proportional to the number of keys directly beneath it, not to
the amount of data in the system.

### Re-protection is ordered, asynchronous, and observable

Re-protection proceeds downward from the rotated key, because each child's new
protection depends on its parent's new material being in place. It is dispatched
as work scoped to a chain position rather than to individual keys, and a key
whose re-protection is in flight records that fact.

An interrupted re-protection is therefore a resumable state rather than an
ambiguous one: the affected keys are identifiable, and the work can be retried
from where it stopped. The orchestration is specified in
[ADD-203](../add/key-version-revision-and-rewrap.md).

### Withdrawing protection erases what it protected

A key whose protection is withdrawn — by destroying the material that protected
it, or by destroying a tenant's vault contents — becomes unrecoverable without
any operation on the data beneath it. Erasure is achieved at the top of the
chain and inherited downward. See
[ACD-302](root-of-trust-and-masterkey-bootstrap.md).

## Rationale

**Material and protection are separated** so that rotation cost tracks chain
width rather than data volume. The alternative couples a security practice to a
capacity property, which means the practice degrades exactly as a deployment
grows.

**Introduction is two-phase** because in a distributed topology a key must be
present in more than one place before any of them relies on it. A single
create-and-use operation would make the window between those two conditions
invisible.

**Re-protection is asynchronous and recorded** because it is a multi-key
operation that can fail part-way. Recording progress per key makes partial
completion a state the system can reason about, instead of something inferred
by comparing timestamps.

## Implications

**For operators.** Rotating a key high in a chain does not require a data
migration. Rotation progress is observable per key, and an interrupted rotation
is resumable.

**For integrators.** A key's identity includes which protection of it is
current, so a cached reference to a key version may be superseded by a
re-protection without the key's material having changed.

**For compliance.** Rotation of an upper key is evidenced as re-protection of
its descendants, and cryptographic erasure is achieved by withdrawing
protection rather than by overwriting data.

## Boundaries

This concept does not provide:

- **A `deprecated` state.** The lifecycle has no such state; the withdrawn-from-
  new-work state is `deactivated`. Documents mapping a `DEPRECATED` state onto
  KMIP's `Deactivated` describe a set of states that does not match the
  implementation, which also includes a reversible `suspended` state they omit.
- **Distribution of key material to agents.** Rotation does not push new key
  material outward to agents for caching. Protection crosses component
  boundaries as an operation, not as a key; see
  [ACD-203](krypton-agent.md).
- **Data re-encryption.** Re-encrypting data under a new data key is an
  application concern. The architecture's rotation mechanism deliberately leaves
  data untouched.
- **A rotation policy engine.** How rotation is scheduled or triggered — by
  time, by policy, or by an operator — is outside this concept, which defines
  what rotation does rather than when it happens.
- **Rotation of the chain apex.** The apex's material is not rotated; its
  protection is. See [ACD-302](root-of-trust-and-masterkey-bootstrap.md).

## References

- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](../add/key-version-revision-and-rewrap.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](../add/key-lifecycle-states-and-key-tree.md)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
