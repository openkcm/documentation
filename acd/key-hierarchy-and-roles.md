---
id: ACD-301
title: Key Hierarchy, Roles & Topology
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-301 Layered Key Hierarchy (L1→L4)
specified-by: ADD-201, ADD-204
---

# ACD-301: Key Hierarchy, Roles & Topology

## Purpose

How Krypton arranges the keys that protect customer data, and how it decides
which components are permitted to operate on each part of that arrangement.

## Context

Krypton serves deployments that differ in shape rather than in kind. A
development cluster needs two keys and one process. A production region needs a
customer-held root, tenant separation, and execution close to the workload for
latency. A sovereign deployment needs the authority that holds the upper keys to
sit in a different jurisdiction from the components that use the lower ones.

These are the same cryptographic idea at different depths, with different
components owning different parts of it. The architecture therefore treats both
the depth of the key chain and the assignment of components to it as deployment
decisions rather than properties of the software.

## Concept

### A declared chain

Keys form an ordered chain in which each key protects the next. The chain's
length is declared per deployment and is otherwise unconstrained.

Each position in the chain has a name chosen by the deployment — a *kind*. Kinds
are vocabulary: they let an operator call a layer `tenant` or `service` or `K2`
without the architecture ascribing meaning to the choice. Parentage comes from
position in the chain, not from the name, and the model carries no level
numbers.

### Roles carry the meaning

What a key is structurally for is its *role*, and there are four.

| Role | Purpose |
| :--- | :--- |
| `root` | The apex of the chain. Protected outside Krypton. |
| `kek` | Protects the key beneath it. |
| `tek` | Protects the key beneath it, and marks where authority may be handed to another component. |
| `dek` | Protects data. The chain terminates here. |

Role determines what a key may do. Keys in wrapping roles cannot encrypt data,
and keys in the data role cannot wrap keys; this follows from the role and is
not separately configurable. A chain has exactly one apex, and where it is more
than one key long it terminates in a data key.

### Topology assigns authority

The chain says what the layers are. The *topology* says who may operate on them.
It divides the chain into contiguous spans, each assigned to one component.

```
chain:    K0(root) ── K1(kek) ── K2(tek) ── K3(kek) ── K4(dek)
          └──── central authority ────┘    └────── agent ──────┘
                                   ▲
                       authority handed over at the tek
```

The span containing the apex belongs to the central authority. Every other span
belongs to an agent, and an agent's span never contains the apex.

### Delegation is claimed, not pushed

An agent's span begins at a `tek`. That key carries two declarations: which span
is entitled to provide its parent, and how its own material is protected.

Delegation therefore originates with the component that wants it and is checked
against the topology centrally. The central authority does not hand an
unprotected parent key outward, and an agent cannot widen the span it operates
on by asserting a different parent — the claim is validated before the
deployment serves traffic.

### Protection has two dimensions

A key's protected form is identified by two independent numbers.

- **Version** — which key material this is.
- **Revision** — which protection of that material is current.

Separating them means re-protecting a key does not require replacing it.
Wrapping existing material under a new parent advances the revision; generating
new material advances the version. Rotating a parent is consequently a
re-protection of its children rather than a regeneration of them, which is what
makes rotation tractable in a deep chain.

Tenant, key, version and revision are bound into the authenticated data of every
protection operation, so a protected key is not transferable between tenants,
keys, versions or revisions.

### Lifecycle and reconciliation

Keys progress through a defined sequence of states from creation to destruction,
following NIST SP 800-57 Part 1. Work that spans components is asynchronous:
both a key's state and the progress of work upon it are recorded, so a chain
mid-rotation is observable rather than inferred. The state machine is specified
in [ADD-204](../add/key-lifecycle-states-and-key-tree.md).

## Rationale

**Depth is declared because deployments differ in depth.** A fixed chain length
would require either a separate build per deployment shape or a chain long
enough for the largest, carrying unused layers everywhere else.

**Meaning attaches to role rather than to depth.** Usage safety that depended on
a key's position would change if the chain were lengthened. Deriving it from
role keeps the guarantee stable under reconfiguration.

**Delegation is claimed rather than pushed** so that the entitlement is
expressed where it is used and validated where it is granted. The alternative —
a central component distributing parent keys — makes the authority boundary a
property of runtime behaviour rather than of reviewable configuration.

## Implications

**For operators.** The chain and the topology are configuration, and an invalid
combination prevents startup rather than failing at first use. Agent boundaries
are visible in that configuration.

**For integrators.** There are no level numbers in the model or its interfaces.
Kinds are deployment vocabulary and should not be hard-coded by consumers.

**For compliance.** Tenant identity is part of each key's identity and of every
protection operation. Key states map onto NIST SP 800-57 Part 1, and rotation of
an upper key is evidenced as re-protection of its descendants.

## Boundaries

This concept does not provide:

- **Asymmetric keys in the chain.** Chain keys are symmetric AES-256. Asymmetric
  material served to clients is outside this concept.
- **Database-enforced tenant separation.** Isolation is enforced in the
  application and in key identity. Krypton declares no database row-level
  security, and deployments requiring that as an independent control must add it.
- **Threshold reconstruction of the apex.** How the apex is protected is
  addressed in [ACD-302](root-of-trust-and-masterkey-bootstrap.md); no
  split-knowledge scheme forms part of this concept.
- **More than one apex per chain.** Multi-root arrangements are separate
  hierarchies, not one hierarchy with two tops.

## Appendix A: The L1–L4 Profile

OpenKCM's business and use-case material describes an L1–L4 arrangement. That is
one configuration of the concept above, not a separate architecture:

| Historical name | Expressed as |
| :--- | :--- |
| **L1** — external customer root | The apex, protected against the customer's external provider. |
| **L2** — tenant key | A `kek` scoped per tenant. |
| **L3** — service key | A `kek`, or a `tek` where the layer below is served by an agent. |
| **L4** — data key | The terminating `dek`. |

This appendix is the corpus's single mapping of that vocabulary. Other documents
use role and kind terminology and refer here.

## References

- [ACD-302: Root of Trust & Sealing](root-of-trust-and-masterkey-bootstrap.md)
- [ACD-304: Key Rotation & Lifecycle Management](key-rotation-strategies-and-lifecycle-management.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](../add/key-lifecycle-states-and-key-tree.md)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
