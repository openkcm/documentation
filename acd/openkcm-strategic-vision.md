---
id: ACD-100
title: OpenKCM Strategic Vision & Governance Model
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-11
supersedes: ACD-100 OpenKCM Strategic Vision & Cryptographic Governance Model
verified-against: krypton @ 0.4.0, cmk @ main, registry @ main
---

# ACD-100: OpenKCM Strategic Vision & Governance Model

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Removed unverified technical claims; replaced the stale architecture image with an inline diagram. |
| 2.0 | 2026-12-11 | External key binding and AWS KMS are now implemented, so customer custody is a mechanism rather than an intention; added the operator surface. |

## 1. Purpose

What OpenKCM is for, how it is divided, and which properties of that division
are the ones worth selling.

## 2. Context

A platform that encrypts customer data on the customer's behalf holds a
contradiction. The customer wants to be able to withdraw access unilaterally and
to be certain the provider cannot read their data; the provider wants
encryption to be fast enough to sit in the path of ordinary requests.

Satisfying only the first produces a system that is safe and unusable.
Satisfying only the second produces a system whose sovereignty claims rest on
the provider's good behaviour. OpenKCM is organised around resolving this by
separating the authority to decide from the ability to execute — and by ensuring
the top of every key chain is held somewhere the provider cannot reach.

## 3. Concept

### 3.1 Governance is separate from execution

```mermaid
flowchart TB
    subgraph GOV["CMK — governance"]
        direction TB
        GOVCORE["tenants · policy · key governance state"]
        GOVDB[("PostgreSQL<br/>one schema per tenant")]
        GOVPLUG["plugins ×6"]
        GOVCORE --- GOVDB
        GOVCORE --- GOVPLUG
    end

    REG["Registry — tenants, systems,<br/>regional placement"]

    subgraph EXE["Krypton — execution"]
        direction TB
        ROOT["root<br/>holds the chain apex and every undelegated span<br/>admin · agent lifecycle · sealing · KMIP when configured"]
        AGENT["agent<br/>holds a delegated span beginning at a tek<br/>gRPC: keys · key versions · tenants · sealing"]
        ROOT -->|"configuration"| AGENT
        AGENT -->|"register · heartbeat"| ROOT
    end

    EXT["Customer's external provider<br/>holds the key the apex is bound to"]
    WORKLOAD["workloads"]
    OPS["operators — kr CLI, portal"]

    GOV -->|"cmk-krypton-bridge<br/>signed tasks"| EXE
    GOV --- REG
    ROOT <-->|"seal · unseal the apex"| EXT
    WORKLOAD -->|"gRPC"| AGENT
    OPS --> GOV
    OPS --> ROOT
```

**CMK** decides. It holds tenants, their metadata and the policy governing them,
tracks where each key stands administratively, and extends to external systems
through plugins. Its governance data is isolated one database schema per tenant.

**The registry** records which tenants and systems exist and where they are
placed.

**Krypton** executes. Its root process holds the apex of each key chain and
every span not delegated; its agents hold delegated spans and serve the
workloads. See [ACD-202](krypton-root-authority.md) and
[ACD-203](krypton-agent.md).

**The bridge** connects them, carrying signed tasks rather than bare messages.

### 3.2 The apex is held outside the platform — and this is now a mechanism

Every key chain terminates upward at an apex bound to a key in a provider the
customer controls. The platform operates the chain; it does not own the thing
the chain hangs from.

Four operations exist over that binding — bind, rotate the credentials, rotate
the external key, unbind — and they are exposed to operators directly rather
than through a support request. The customer can also withdraw the platform's
access in their own provider without involving the platform at all.

This is what makes withdrawal credible. A customer who removes the platform's
access has not asked the platform to delete anything; the material beneath
simply stops being recoverable. Erasure is achieved by withdrawing protection
rather than by trusting the provider to overwrite data. See
[ACD-302](root-of-trust-and-masterkey-bootstrap.md).

### 3.3 Keys are a declared chain, not a fixed ladder

Chain depth and the division of spans between components are deployment
configuration, validated before a deployment serves traffic. The mechanism is in
[ACD-301](key-hierarchy-and-roles.md), which also maps the L1–L4 vocabulary used
in business material onto it.

## 4. Strategic Position

Each row names what it rests on, so a claim can be checked rather than taken.

| Advantage | What it rests on |
| :--- | :--- |
| Access to regulated segments | The apex is bound to a key in a provider the customer controls; the platform holds credentials to use it, never the material. |
| Credible revocation | Withdrawing protection — by the platform or by the customer in their own provider — renders material beneath unrecoverable without a data operation. |
| Per-tenant isolation of governance data | CMK gives each tenant its own database schema, enforced by the database rather than by query discipline. |
| Tenant-bound key identity | Tenant forms part of every key version's identity and of every protection operation, so protected material is not transferable between tenants. |
| Deployment flexibility without forks | Chain depth and component topology are configuration; one build serves a development cluster and a multi-region deployment. |
| Separation of powers over change | Approval and confirmation are distinct transitions, so multi-party control over administrative change is expressible in the platform rather than in procedure. |
| Extensibility at the edges | CMK integrates through six plugin families; Krypton's protection layer took on a new external provider without any caller changing. |

## 5. Rationale

**Governance and execution are separate services** because the authority to
decide who may use a key and the ability to use it are different powers, and
combining them means an administrator of one is implicitly an administrator of
the other.

**The apex sits outside the platform** because sovereignty claims that depend on
provider behaviour are not sovereignty claims. Placing the top of the chain in
the customer's own provider makes withdrawal a mechanical consequence rather
than a request.

**Depth and topology are configuration** because deployments differ in shape
more than in kind, and a build per shape multiplies the surface that has to be
assured.

## 6. Implications

**Commercially.** The properties worth selling are the ones that hold without
trusting the operator: external apex custody, withdrawal by protection removal,
database-enforced separation of governance data, and multi-party control over
change. Claims about latency or availability are deployment outcomes, not
architectural guarantees.

**Operationally.** Governance availability and execution availability are
distinct. Agents depend on the root for configuration at startup.

**For compliance.** Tenant identity participates in key identity and in every
protection operation; CMK's governance data is separated by schema; the
mechanisms permitted to protect an apex are enumerated in configuration.

## 7. Boundaries

This document does not claim:

- **Threshold protection of a sealing key.** No Shamir or other (M,N) scheme is
  implemented, and nothing here satisfies dual control over *key recovery*. See
  [ACD-302](root-of-trust-and-masterkey-bootstrap.md).
- **Distribution of service keys to edge components.** Protection crosses a
  component boundary as an operation, not as key material handed outward.
- **A KMIP interface at the edge.** KMIP is served by the Krypton root, only
  when configured, and implements two read operations. See
  [ACD-303](kmip-interface.md).
- **Uninterrupted operation during a control-plane outage.** Availability under
  partition is a deployment property and is not asserted here.
- **Latency figures.** No throughput or latency guarantee is an architectural
  property of this design, and Krypton is not instrumented to measure one. See
  [ADD-502](../add/metrics-and-health-introspection.md).
- **Database-enforced isolation of key data.** CMK's governance data is
  schema-separated; Krypton's key data is separated in the application and in
  key identity. See [ADD-402](../add/tenant-isolation-and-persistence.md).
- **A catalogue of supported external providers.** One is implemented.

## 8. Note on Diagrams

The architecture diagram above is authored inline as Mermaid rather than kept as
an image, so that it is reviewable in a pull request and cannot drift from the
text around it without that drift being visible.

Two raster assets remain in `acd/.images/` and neither is referenced:

- `high-level-architecture.png` depicts the superseded Core/Gateway
  arrangement, with KMIP interfaces at both tiers and four CMK plugin families.
  It contradicts this document and should not be reused as it stands.
- `key-chain-representation.png` lost its only referrer when the L1→L4
  hierarchy document was retired.

## 9. References

- [ACD-101: CMK Governance Control Plane](cmk-governance-control-plane.md)
- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
- [ADD-105: Krypton Operator CLI](../add/krypton-operator-cli.md)
