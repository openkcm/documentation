---
id: ACD-103
title: Registry — Tenant & System Inventory
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-11
supersedes: ACD-103 CMK Registry & Global Tenant Governance
specified-by: ADD-101
verified-against: registry @ main
---

# ACD-103: Registry — Tenant & System Inventory

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Established that the registry is a separate service and removed the service/L3 inventory tier, which does not exist. |
| 2.0 | 2026-12-11 | Added the configurable system classification and the boundary diagram. |

## 1. Purpose

What the registry service holds, why tenant existence is recorded separately
from tenant governance, and where regional placement is decided.

## 2. Context

Two questions look similar and are not. *Does this tenant exist, and where is it
entitled to operate?* is a question about the estate. *What may this tenant's
keys be used for, and who may approve a change to them?* is a question about
governance.

The first has to be answerable before the second can be asked, it changes
rarely, and it is needed by components that have no business reading governance
policy. OpenKCM therefore answers it in a service of its own.

## 3. Concept

### 3.1 The registry is a separate service

`registry` is its own service, not a module of CMK. It holds a small, stable
domain: tenants, their configuration and their status; systems; regional
systems; and the authorisation data needed to serve them.

```mermaid
flowchart LR
    CALLER["A component asking<br/>'does this tenant exist,<br/>and where?'"]
    REG["Registry<br/>tenants · systems · regional systems"]
    CMK["CMK<br/>policy · key governance · approvals"]

    CALLER -->|"answered here"| REG
    CALLER -.->|"no access needed"| CMK

    style CMK stroke-dasharray: 4 3
```

Keeping it separate means a component that needs to know whether a tenant exists
does not acquire the ability to read that tenant's governance policy. That is
the whole argument for the split, and it is a confidentiality argument rather
than a performance one.

### 3.2 Tenancy has configuration and status as distinct concerns

A tenant is recorded with configuration — the settings under which it operates —
and with status, tracked independently.

The distinction matters because a tenant can exist and be configured without
being operable, and the transition between those conditions is an operational
event rather than a configuration change. Treating them as one field would mean
an operational transition looked like an edit to intent.

### 3.3 Systems are the inventory unit, and classification is configurable

A system is the unit of inventory. How systems are classified is configuration
rather than a fixed enumeration in code, so an organisation can describe its
estate in its own terms without the software needing to know those terms in
advance.

This mirrors the decision made for key chains, where a position's *kind* is an
operator-chosen name carrying no semantics. In both places the architecture
supplies structure and lets the deployment supply vocabulary.

### 3.4 Placement is explicit

Alongside a system, a *regional system* records that system's presence in a
particular region.

Regional placement is therefore a modelled relationship rather than an attribute
inferred from configuration. This is where data residency is decided: the
registry records which regions a system is present in, and that record is the
reference for placement decisions made elsewhere. Krypton's own tenant records
carry no region, because regional scope is not Krypton's to decide.

### 3.5 The registry holds no key material

The registry records the existence and placement of tenants and systems. It
holds no key material and no cryptographic policy. A compromise yields an
inventory of what exists and where, not the ability to use anything in it.

## 4. Rationale

**Existence is separated from governance** because they have different read
audiences, different change rates and different sensitivities. Collapsing them
would require every component needing a tenant lookup to be trusted with
governance policy.

**Placement is modelled rather than derived** because residency is a legal
constraint, and a constraint that must be enforced should be a record that can
be inspected and audited rather than a property computed at runtime.

**Status is tracked apart from configuration** so that operational readiness is
not conflated with intent.

**Classification is configurable** because an inventory taxonomy is the
organisation's, and encoding it in the software makes every new category a
release.

## 5. Implications

**For operators.** Tenant existence and regional placement are registry
concerns; policy and key governance are CMK's. Residency questions are answered
from the registry.

**For integrators.** A tenant lookup does not require access to governance data.
Systems, not services, are the inventory unit, and system classification values
are deployment configuration rather than a fixed set to code against.

**For compliance.** Regional placement is an explicit, auditable record rather
than a derived property.

## 6. Boundaries

This concept does not provide:

- **A service or application inventory tier.** The model has tenants and
  systems. Documents describing a third inventory level mapped to per-service
  keys describe entities that do not exist.
- **A mapping of inventory levels onto key layers.** Systems are not "L2 keys"
  and there is no "L3 service" entity. Key structure is described in
  [ACD-301](key-hierarchy-and-roles.md).
- **Key material or cryptographic policy.** Neither is held here.
- **Routing of management traffic.** The registry records placement; this
  document does not assert that it routes requests.
- **Enforcement of residency.** Placement is recorded. Whether an operation is
  refused because it would cross a boundary is not a property of this service.

## 7. References

- [ACD-101: CMK Governance Control Plane](cmk-governance-control-plane.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ADD-101: CMK Control Plane & Registry](../add/cmk-control-plane-and-registry.md)
- [ADD-402: Tenant Isolation & Persistence](../add/tenant-isolation-and-persistence.md)
