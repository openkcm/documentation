---
id: ACD-301
title: Key Hierarchy, Roles & Topology
type: Architecture Concept Design
status: Active
version: 3.0
date: 2026-12-13
supersedes: ACD-301 Layered Key Hierarchy (L1→L4)
specified-by: ADD-201, ADD-204
verified-against: krypton @ 0.4.0
---

# ACD-301: Key Hierarchy, Roles & Topology

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Replaced the fixed L1→L4 model; moved the schema into ADD-201. |
| 3.0 | 2026-12-13 | Full treatment: worked configuration, selector labels, the certificate binding, the apex invariant, and the design arguments behind each structural rule. |

## 1. Purpose

How Krypton arranges the keys that protect customer data, and how it decides
which components are permitted to operate on each part of that arrangement.

This is the keystone document of the corpus. Every other document about keys
assumes the model described here.

## 2. Context

Krypton serves deployments that differ in shape rather than in kind. A
development cluster needs two keys and one process. A production region needs a
customer-held root, tenant separation, and execution close to the workload for
latency. A sovereign deployment needs the authority that holds the upper keys to
sit in a different jurisdiction from the components that use the lower ones.

These are the same cryptographic idea at different depths, with different
components owning different parts of it. The architecture therefore treats both
the depth of the key chain and the assignment of components to it as deployment
decisions rather than properties of the software.

The alternative — a fixed chain with components named in the architecture —
forces either a build per deployment shape, or a chain long enough for the
largest deployment carrying unused layers everywhere else.

## 3. Concept

### 3.1 A declared chain

Keys form an ordered chain in which each key protects the next. The chain's
length is declared per deployment and is otherwise unconstrained.

Each position has a name chosen by the deployment — a *kind*. Kinds are
vocabulary: they let an operator call a position `tenant`, `service` or `K2`
without the architecture ascribing meaning to the choice. Parentage comes from
position in the chain, not from the name, and the model carries no level
numbers.

```mermaid
flowchart LR
    K0["K0<br/>role: root"] --> K1["K1<br/>role: kek"]
    K1 --> K2["K2<br/>role: tek"]
    K2 --> K3["K3<br/>role: dek"]
    DATA[("application data")]
    K3 -.->|"encrypts"| DATA
    EXT["customer's external provider"] -.->|"protects"| K0
```

### 3.2 Roles carry the meaning

What a key is structurally for is its *role*, and there are four.

| Role | Purpose | May wrap keys | May encrypt data |
| :--- | :--- | :--- | :--- |
| `root` | The apex of the chain. Protected outside Krypton. | Yes | No |
| `kek` | Protects the key beneath it. | Yes | No |
| `tek` | Protects the key beneath it, and marks where authority may be handed to another component. | Yes | No |
| `dek` | Protects data. The chain terminates here. | No | Yes |

Role determines what a key may do, and the usage mask is derived from the role
rather than configured separately. An unrecognised role yields *no* usage at
all rather than a default — so a typo produces a key that can do nothing, which
fails immediately, rather than one that silently inherits wrapping rights.

### 3.3 Structural rules, and why each exists

A chain is rejected at startup unless it satisfies eight rules. Each encodes a
real failure it prevents:

| Rule | Prevents |
| :--- | :--- |
| The first key has role `root` | A chain with no anchor, or one anchored in the middle. |
| Exactly one key has role `root` | Two apexes — which would mean two independent trust anchors presented as one chain. |
| A multi-key chain ends in `dek` | A chain that terminates in a wrapping key, with nothing able to encrypt data. |
| Intermediates are `kek` or `tek` | A data key in the middle, which could encrypt data *and* have children. |
| All kinds are unique | Ambiguous binding lookup — bindings are keyed by kind. |
| Every algorithm is `AES256` | A weaker algorithm entering by configuration. |
| The name is non-empty | Unidentifiable chains in multi-chain deployments. |
| The key list is non-empty | A chain that is not one. |

A single-key, root-only chain is valid: the terminate-in-`dek` rule applies only
when there is more than one key.

### 3.4 Topology assigns authority

The chain says what the positions are. The *topology* says who may operate on
them. It divides the chain into contiguous spans, each assigned to one
component.

```
chain:    K0(root) ── K1(kek) ── K2(tek) ── K3(kek) ── K4(dek)
          └──── central authority ────┘    └────── agent ──────┘
                                   ▲
                       authority handed over at the tek
```

The span containing the apex belongs to the central authority. Every other span
belongs to an agent, and an agent's span never contains the apex.

Spans also carry **selector labels** — free-form key/value metadata such as
`cloud: aws` or `environment: production` — which let a deployment describe
where a span runs without the architecture needing to model placement itself.

### 3.5 Delegation is claimed, not pushed

An agent's span begins at a `tek`. That key carries two declarations: which span
is entitled to provide its parent, and how its own material is protected.

Delegation therefore originates with the component that wants it and is checked
against the topology centrally. The central authority does not hand an
unprotected parent key outward, and an agent cannot widen its span by asserting
a different parent — the claim is validated before the deployment serves
traffic, including that the named provider genuinely holds the parent position.

The agent's identity in that exchange is bound to the certificate it presents:
a span is granted to a name, and the name an agent may claim is fixed by its
certificate. Without that binding, delegation would be an unauthenticated
request.

### 3.6 Protection has two dimensions

A key's protected form is identified by two independent numbers.

- **Version** — which key material this is.
- **Revision** — which protection of that material is current.

Separating them means re-protecting a key does not require replacing it.
Wrapping existing material under a new parent advances the revision; generating
new material advances the version. Rotating a parent is consequently a
re-protection of its children rather than a regeneration of them, which is what
makes rotation tractable in a deep chain — and what keeps the cost proportional
to chain width rather than to data volume.

Tenant, key, version and revision are bound into the authenticated data of
every protection operation, so a protected key is not transferable between
tenants, keys, versions or revisions.

### 3.7 Lifecycle and reconciliation

Keys progress through six states from creation to destruction, following NIST
SP 800-57 Part 1, including a reversible `suspended` state. Work that spans
components is asynchronous: both a key's state and the identity of the job
acting on it are recorded, so a chain mid-rotation is observable rather than
inferred. The state machine is specified in
[ADD-204](../add/key-lifecycle-states-and-key-tree.md).

Krypton's lifecycle states are distinct from CMK's governance states, which
answer where a key stands administratively. See
[ACD-101 §3.2](cmk-governance-control-plane.md).

## 4. Worked Example

The shipped example configuration declares a four-position chain and one agent:

| Element | Value |
| :--- | :--- |
| Chain | `K0(root) → K1(kek) → K2(tek) → K3(dek)` |
| Root span | `K0 → K1` — ends at a `kek`, so it is not a delegation boundary |
| Agent span | `K2 → K3` — begins at the `tek`, ends at the `dek` |
| `K2` binding | sealer, cryptor, vault, and `parent_key_provider: root` |
| `K3` binding | cryptor and vault only — its parent is local |

Reading it: the root retains the apex and one wrapping key; the agent operates
the traffic and data positions; the handover is at `K2`, which protects its own
material and names `root` as entitled to provide its parent.

The full annotated configuration is in
[ADD-201](../add/key-hierarchy-and-topology-configuration.md) §9.

## 5. Rationale

**Depth is declared because deployments differ in depth.** A fixed chain length
would require either a separate build per deployment shape or a chain long
enough for the largest, carrying unused positions everywhere else.

**Meaning attaches to role rather than to depth.** Usage safety that depended on
a key's position would change if the chain were lengthened. Deriving it from
role keeps the guarantee stable under reconfiguration.

**Delegation is claimed rather than pushed** so that the entitlement is
expressed where it is used and validated where it is granted. The alternative —
a central component distributing parent keys — makes the authority boundary a
property of runtime behaviour rather than of reviewable configuration, and puts
parent material in places that do not need it.

**One algorithm rather than a menu.** A single accepted algorithm removes a
class of downgrade and confusion problems at the cost of flexibility that
envelope encryption does not need.

## 6. Implications

**For operators.** The chain and the topology are configuration, and an invalid
combination prevents startup rather than failing at first use. Agent boundaries
are visible in that configuration, and adding an agent includes issuing it a
certificate whose common name matches its topology entry.

**For integrators.** There are no level numbers in the model or its interfaces.
Kinds are deployment vocabulary and should not be hard-coded by consumers.

**For compliance.** Tenant identity is part of each key's identity and of every
protection operation. Key states map onto NIST SP 800-57 Part 1, and rotation of
an upper key is evidenced as re-protection of its descendants.

## 7. Boundaries

This concept does not provide:

- **Asymmetric keys in the chain.** Chain keys are symmetric AES-256.
- **Database-enforced tenant separation.** Isolation is enforced in the
  application and in key identity. Krypton declares no database row-level
  security, and deployments requiring that as an independent control must add
  it. See [ADD-402](../add/tenant-isolation-and-persistence.md).
- **Threshold reconstruction of the apex.** How the apex is protected is
  addressed in [ACD-302](root-of-trust-and-masterkey-bootstrap.md); no
  split-knowledge scheme forms part of this concept.
- **More than one apex per chain.** Multi-root arrangements are separate
  chains, not one chain with two tops.
- **Judgement of configuration suitability.** The rules check coherence, not
  appropriateness: a chain protected by a test provider is structurally valid.

## Appendix A: The L1–L4 Profile

OpenKCM's business and use-case material describes an L1–L4 arrangement. That is
one configuration of the concept above, not a separate architecture:

| Historical name | Expressed as |
| :--- | :--- |
| **L1** — external customer root | The apex, bound to a key in the customer's external provider. |
| **L2** — tenant key | A `kek` scoped per tenant. |
| **L3** — service key | A `kek`, or a `tek` where the position below is served by an agent. |
| **L4** — data key | The terminating `dek`. |

Where an agent serves the data position, the handoff key is a `tek` carrying a
sealer and a declared parent key provider.

This appendix is the corpus's single mapping of that vocabulary. Other documents
use role and kind terminology and refer here.

## 8. References

- [ACD-101: CMK Governance Control Plane](cmk-governance-control-plane.md)
- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
- [ACD-304: Key Rotation & Lifecycle Management](key-rotation-strategies-and-lifecycle-management.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](../add/key-lifecycle-states-and-key-tree.md)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
