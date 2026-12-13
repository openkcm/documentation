---
id: ACD-101
title: CMK Governance Control Plane
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-11
supersedes: ACD-101 OpenKCM CMK (Customer Master Key) – Governance Control Plane
specified-by: ADD-101, ADD-104, ADD-404
verified-against: cmk @ main
---

# ACD-101: CMK Governance Control Plane

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Established the governance/execution separation and the approval workflow. |
| 2.0 | 2026-12-11 | Added the governance key state machine and its distinction from Krypton's lifecycle states; added replica keys; recorded instrumentation and signed cross-component messaging. |

## 1. Purpose

What CMK governs, how a governance decision is made and recorded, and why the
decision is separated from the execution that follows it.

## 2. Context

Someone must decide which keys exist, who may use them, and under what
conditions. Someone must also perform the cryptographic operations. If those are
the same component, an administrator of policy is implicitly an administrator of
key use, and the audit trail of a decision is produced by the same system that
acts on it.

CMK is the component that decides. Krypton executes. The two are separate
services, connected by a bridge, and the separation is the point rather than a
deployment detail.

## 3. Concept

### 3.1 CMK governs records, not material

CMK's domain is the governance estate: tenants and their configuration, systems
and system groups, keystores and their configuration, keys and key versions as
governed objects, replica keys, certificates, labels and tags, and the groups
that hold access.

These are governance records. A key in CMK is an entry with identity,
configuration, labels and state — the thing policy is written about.
Cryptographic material is protected and operated in Krypton, against providers
the customer controls, as described in
[ACD-202](krypton-root-authority.md) and
[ACD-302](root-of-trust-and-masterkey-bootstrap.md).

The split means a compromise of governance yields the shape of the estate
rather than the ability to decrypt.

### 3.2 Two state machines, not one

This is the distinction most easily missed, and getting it wrong leads to
documents that contradict each other.

```mermaid
flowchart LR
    subgraph CMKSIDE["CMK — governance state"]
        G["Where a key stands<br/>administratively:<br/>pending, enabled, disabled,<br/>detaching, import failed, …"]
    end
    subgraph KRSIDE["Krypton — lifecycle state"]
        K["What a key may do<br/>cryptographically:<br/>pre-activation, active, suspended,<br/>deactivated, compromised, destroyed"]
    end
    CMKSIDE -->|"bridge"| KRSIDE
```

**Governance state** answers *where does this key stand administratively* — has
it been requested, is an import in flight, did that import fail, is it being
detached. It is rich because administration has many intermediate and failure
conditions, and an operator needs to tell them apart.

**Lifecycle state** answers *what may this key do cryptographically*. It is
small, follows NIST SP 800-57 Part 1, and is specified in
[ADD-204](../add/key-lifecycle-states-and-key-tree.md).

A key can be `ENABLED` in governance terms and nonetheless unusable because its
material is not active, and it can fail to arrive at all — which is precisely
what a distinct `IMPORT_FAILED` state exists to express. Collapsing the two
machines would lose the difference between "policy says yes" and "the
cryptography is ready".

The full governance state set is in [ADD-101](../add/cmk-control-plane-and-registry.md).

### 3.3 Changes move through an approval workflow

Administrative changes are not applied directly. They are proposed and then move
through a state machine whose transitions include creation, approval,
confirmation, execution, rejection, revocation, expiry and failure.

Approval and confirmation are distinct transitions. That separation is what
makes multi-party authorisation expressible: the identity that approves a change
need not be the identity that confirms it, and neither is the identity that
proposed it. Expiry means a proposal that nobody acts on lapses rather than
waiting indefinitely.

Workflows exist for actions on keys, on key configurations and on systems, and
emit notifications as they progress. Approver assignment is handled by the
platform rather than left to the proposer to nominate. See
[ACD-102](portal-and-multi-party-authorization.md).

### 3.4 Governance reaches outward through plugins

CMK integrates with external systems through a plugin catalog of six families —
identity management, key management, keystore management, certificate issuance,
notification and system information. The extension model, and the caveat that
built-in implementations are no-ops with one exception, is in
[ACD-401](extension-points-plugins-vaults-and-sealers.md).

### 3.5 Tenant data is separated by schema

Each tenant's governance data lives in its own database schema, with the
connection's search path set for the duration of a transaction and reset
afterwards. This is database-enforced separation of governance records,
specified in [ADD-402](../add/tenant-isolation-and-persistence.md).

Authorization data is refreshed per tenant rather than globally, so a tenant's
allow list is evaluated in that tenant's context.

### 3.6 Cross-component messages are signed

Work dispatched between CMK and the execution layer is signed by the sender and
verified by the receiver. A dispatched task is an instruction to act on key
material; signing establishes that it came from the authority entitled to issue
it rather than from anything that reached the transport. See
[ACD-201](orbital-job-and-task-orchestration.md).

### 3.7 Decisions and operations are observable

CMK audits governance actions, and the approval workflow means the record
includes who proposed a change, who approved it and when it executed — rather
than only its outcome.

CMK is also instrumented: key operations and the keystore connection pool emit
metrics, and database access is traced. This is worth stating because it is not
uniform across the platform — Krypton is not instrumented, and
[ADD-502](../add/metrics-and-health-introspection.md) records that asymmetry
and what follows from it.

## 4. Rationale

**Deciding and executing are separated** because combining them collapses two
different privileges into one administrator, and makes the system that acts the
same system that attests to having acted.

**Governance state is rich and lifecycle state is small** because they answer
different questions. Administration needs to distinguish a pending import from
a failed one; cryptography needs to know only whether a key may be used. Forcing
one vocabulary on both would either coarsen the administrative view or admit
states into the cryptographic path that have no cryptographic meaning.

**Changes are proposed rather than applied** because the actions CMK governs are
consequential and often irreversible in effect. A state machine with distinct
approval and confirmation steps makes multi-party control a property of the
platform rather than a procedure people are asked to follow.

**Governance data is schema-separated** because it is uniform across tenants,
which makes a schema the natural unit, and because enforcement by the database
does not depend on every query being written correctly.

## 5. Implications

**For operators.** Administrative changes have a lifecycle and may require more
than one identity; a proposal can expire. A key's governance state and its
cryptographic readiness are different facts, and diagnosing "the key does not
work" means checking both.

**For integrators.** CMK's interfaces concern governance records. Key material
operations are Krypton's, reached through the bridge rather than through CMK.
Clients must handle governance states that represent work in flight and work
that failed, not only success.

**For compliance.** Multi-party authorisation is expressible in the workflow
state machine; governance data is separated per tenant by the database; actions
are audited with their approval history.

## 6. Boundaries

This concept does not provide:

- **Custody of key material.** CMK governs records about keys.
- **Cryptographic operations.** Encryption, wrapping and sealing are Krypton's.
- **Enforcement of workflow policy by default.** The state machine makes
  multi-party control expressible; whether a given action requires it is
  configuration, and this document does not assert a default.
- **Isolation of Krypton's key data.** CMK's schema separation covers governance
  data only; Krypton's isolation is described in
  [ADD-402](../add/tenant-isolation-and-persistence.md).
- **Working external integrations by default.** See
  [ACD-401](extension-points-plugins-vaults-and-sealers.md).
- **A single key state.** Any document presenting one state machine for both
  governance and cryptography is describing something that does not exist.

## 7. References

- [ACD-102: Portal & Multi-Party Authorization](portal-and-multi-party-authorization.md)
- [ACD-103: Registry — Tenant & System Inventory](registry-tenant-and-system-inventory.md)
- [ACD-201: Orbital — Job & Task Orchestration](orbital-job-and-task-orchestration.md)
- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-401: Extension Points](extension-points-plugins-vaults-and-sealers.md)
- [ADD-101: CMK Control Plane & Registry](../add/cmk-control-plane-and-registry.md)
- [ADD-402: Tenant Isolation & Persistence](../add/tenant-isolation-and-persistence.md)
