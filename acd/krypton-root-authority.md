---
id: ACD-202
title: Krypton Root Authority
type: Architecture Concept Design
status: Active
version: 3.0
date: 2026-12-13
supersedes: ACD-202 Crypto (Krypton) – Regional Governance & KMIP Unsealing
specified-by: ADD-102, ADD-201
verified-against: krypton @ 0.4.0
---

# ACD-202: Krypton Root Authority

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Replaced the Core/Gateway model. |
| 3.0 | 2026-12-13 | Full treatment: the root as the single place a deployment's shape is decided, the configuration asymmetry, the operator surface, and the consequences of concentrating authority. |

## 1. Purpose

What the Krypton root process is responsible for, and why authority over the
upper part of a key chain is concentrated in one component.

## 2. Context

A key chain has an apex that must be protected outside Krypton, and leaves that
must be reachable from wherever workloads run. Those requirements pull in
opposite directions: the apex wants to sit in one well-guarded place under one
set of credentials, while the leaves want to sit close to the applications
using them.

Krypton resolves this by separating **authority** from **execution reach**. One
process — the root — holds the top of the chain and everything not explicitly
delegated. Agents hold delegated spans and reach the workloads. This document
covers the root; [ACD-203](krypton-agent.md) covers the agent.

## 3. Concept

### 3.1 The root holds the top span

The root owns the span of the chain containing the apex. By construction that
span begins at the first key, and it cannot end at a key marked as a delegation
boundary — the boundary key belongs to whichever agent takes over there.

Consequently there is exactly one component in a deployment that can reach the
apex, and the extent of what it retains is whatever has not been delegated.

### 3.2 The root is where a deployment's shape is decided

The configuration asymmetry between the two roles is the architecture made
literal.

```mermaid
flowchart LR
    subgraph R["Root — carries the whole model"]
        direction TB
        R1["its own segment and bindings"]
        R2["the hierarchy"]
        R3["the topology — every agent's span"]
        R4["the apex specification"]
        R5["connections · identity · KMIP listeners"]
    end
    subgraph A["Agent — carries almost nothing"]
        direction TB
        A1["its own name"]
        A2["where to find the root"]
    end
    A -->|"Register"| R
    R -->|"delivered configuration"| A
```

Changing what an agent may do is an edit to the root's topology, not to
anything on the agent's host. There is no local file on an agent that grants
authority, which is why a compromised agent host yields that agent's span and
no more.

### 3.3 The apex is protected under an allow-list

The apex is sealed rather than held in the clear. Protection is performed
through a vault resolved from the apex's own specification, and the
specification names which protection mechanisms are permitted for it.

The allow-list matters more than the vault choice. It means the set of
mechanisms acceptable for the most sensitive key in the deployment is declared
configuration, reviewable before the system runs, rather than a consequence of
whatever a caller requests at runtime.

What the allow-list does **not** do is judge its own contents. A deployment
naming a test provider starts normally. Suitability is a review responsibility,
and this is the single most likely way for a Krypton deployment to be
structurally valid and operationally wrong.

### 3.4 Sealing may itself be delegated

Protection is expressed through one interface regardless of where it happens.
The root may perform protection locally against a vault, or delegate it to a
remote agent across the network; both are the same interface to the code that
calls it.

Delegation is therefore not a special mode of operation. A span whose
protection lives elsewhere differs from one protected locally only in which
implementation is bound to it.

### 3.5 Governance and operator surfaces are the root's

The root serves the administrative surface of the deployment: tenant
administration, key administration, apex provider administration, and the
dispatch of operations acting on whole chain positions. It also serves the
agent lifecycle, and may serve KMIP listeners.

Operators reach it through `kr` ([ADD-105](../add/krypton-operator-cli.md)),
whose command structure mirrors these services — including `kr yok`, the
surface over external key bindings.

Work that spans components is asynchronous and reconciled rather than performed
inline, and an action's state is retrievable so that progress is read rather
than inferred.

## 4. Rationale

**Authority is concentrated because the apex cannot be divided.** Any component
able to reach the apex is able to reach everything beneath it. Limiting that to
one process makes the blast radius of a compromise a property of deployment
topology rather than of how many components happen to be running.

**Configuration is distributed from the root because spans must agree.** A
chain's division into spans is a single consistent decision. If each agent
carried its own copy, two agents could claim overlapping authority and the
disagreement would surface at runtime; serving configuration centrally means
the division is validated once, where it is defined.

**Protection is one interface so that topology can change without code
changing.** Making local and delegated protection interchangeable is what allows
a deployment to move a boundary without altering the components either side of
it — and what allowed a new external provider to be added without any caller
changing.

## 5. Implications

**For operators.** The root is the component whose availability governs
administrative operations and agent startup. An agent cannot start without
reaching it. Apex provider changes are made here, and removing the last
provider that can recover the apex is irreversible.

**For integrators.** The administrative surface is the root's. KMIP
availability is a deployment choice on both roles, so an integration assuming
KMIP should confirm a listener is configured where it expects one.

**For compliance.** The mechanisms permitted to protect the apex are declared,
the set of components able to reach it is one, and the authority each other
component holds is defined centrally and tied to its certificate.

## 6. Boundaries

This concept does not provide:

- **A second component with apex access.** No agent holds the apex; enforced
  when the topology is validated, not by convention.
- **Threshold reconstruction of the apex.** Apex protection is vault-backed
  under an allow-list; no split-knowledge scheme forms part of this concept.
  See [ACD-302](root-of-trust-and-masterkey-bootstrap.md).
- **Autonomous agents.** An agent with no route to the root has no
  configuration, so offline agent startup is outside this concept.
- **Judgement of provider suitability.** The allow-list is enforced; whether its
  contents are appropriate for production is not checked.
- **Rotation of apex key material.** No such operation exists at any surface.

## 7. References

- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
- [ACD-303: KMIP Interface](kmip-interface.md)
- [ADD-102: Krypton Root Authority Services](../add/krypton-root-authority-services.md)
- [ADD-105: Krypton Operator CLI](../add/krypton-operator-cli.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
