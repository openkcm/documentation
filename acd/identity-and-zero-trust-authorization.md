---
id: ACD-104
title: Identity & Authorization
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-11
supersedes: ACD-104 Identity & Zero-Trust Authorization
specified-by: ADD-302
verified-against: cmk @ main, extauthz @ main
---

# ACD-104: Identity & Authorization

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Established the two-level model; removed the enumerated twelve-check chain, which was not verifiable. |
| 2.0 | 2026-12-11 | Added per-tenant authorization refresh and the request-path diagram; recorded the permission-completeness failure mode. |

## 1. Purpose

Where authorization decisions are made, why there are two places rather than
one, and what each is able to decide.

## 2. Context

Two different questions are asked of every request, and they are answerable by
different parties with different information.

*May this caller reach this endpoint at all?* is answerable at the perimeter,
from the request and the caller's identity, before any application code runs.
*May this caller perform this operation on this tenant's resources?* requires
the governance data that says what the caller is entitled to — which only the
application holds.

Collapsing these into one check forces a choice: either the perimeter needs a
copy of governance data, or the application becomes the only line of defence.

## 3. Concept

### 3.1 Authorization happens at two levels

```mermaid
flowchart LR
    C["Caller"] --> GW["Gateway"]
    GW --> PERIM{"Perimeter check<br/>declarative policy<br/>· identity · rate · session"}
    PERIM -->|"denied — recorded here"| D1["403"]
    PERIM -->|"allowed"| APP{"Application check<br/>entitlement in this<br/>tenant's context"}
    APP -->|"denied — recorded here"| D2["403"]
    APP -->|"allowed"| OP["Operation"]
```

| Level | Where | Decides |
| :--- | :--- | :--- |
| Perimeter | An external authorization service behind the gateway | Whether the caller may reach the endpoint |
| Application | CMK | Whether the caller may perform the operation |

A request must pass both. Neither substitutes for the other.

### 3.2 The perimeter evaluates declarative policy

The gateway delegates its decision to an external authorization service, which
evaluates policy written in a declarative policy language rather than in code.
A denial is returned before the request reaches the service behind it, so an
unauthorized caller never touches application logic.

Writing perimeter policy declaratively is what makes it reviewable. A policy
set can be read and reasoned about on its own, by people who are not reading
the application.

### 3.3 The perimeter also handles identity and request hygiene

The same component establishes caller identity through OAuth2/OIDC and session
handling, and applies request-rate controls. These belong at the perimeter for
the same reason authorization does: they concern whether a request should
proceed at all, independently of what it asks for.

Authorization decisions are recorded through an audit path of their own, so a
denial at the perimeter is evidence rather than a silent drop — and evidence
held *there*, not in CMK's records.

### 3.4 The application decides in the tenant's context

CMK performs the second check against its own authorization data: a mapping of
API endpoints to the policies governing them, evaluated against the caller's
entitlements and the tenant in scope. Group membership, held as governance
records, is what carries entitlement.

The allow list this check consults is refreshed **per tenant, in that tenant's
context**, rather than globally. A single global refresh would evaluate one
tenant's entitlements while connected in another's scope — which in a
schema-per-tenant design is not merely imprecise but reads the wrong data.

### 3.5 The two are administered by different people

Perimeter policy is infrastructure configuration, maintained by whoever operates
the platform. Group membership and entitlement are governance data, maintained
by tenant administrators. Separating the levels separates these
responsibilities, so neither party has to be trusted with the other's.

## 4. Rationale

**There are two levels because there are two questions**, and the information
needed to answer them lives in different places. A perimeter that could answer
the second would need governance data at the edge; an application that answered
the first would have to be reached before it could deny anything.

**Perimeter policy is declarative** so that the platform's access surface can be
reviewed as a policy set rather than inferred from code paths.

**Both checks run on every request** because defence in depth is the point: a
gateway misconfiguration leaves the application check standing, and an
application defect leaves the perimeter standing.

## 5. Failure Modes

| Condition | Consequence |
| :--- | :--- |
| A permission is missing from the application's policy set | A legitimate operation is refused. This fails closed, which is correct, but it surfaces as a confusing denial rather than as a configuration error — see below. |
| Authorization data refreshed outside the tenant's context | Entitlements are evaluated against the wrong tenant's data. |
| Perimeter misconfigured permissively | The application check still applies. |
| Application check defective | The perimeter still applies. |

The first row deserves emphasis. A policy set that omits a permission needed by
a legitimate flow produces a denial indistinguishable, to the caller, from a
genuine lack of entitlement. Permission completeness is therefore something to
test deliberately; it is not self-reporting.

## 6. Implications

**For operators.** Perimeter policy and tenant entitlement are separate
administrative surfaces with different owners. A request denied at the perimeter
never reaches CMK and is recorded there, not in CMK's logs — reconstructing a
request's history means reading both.

**For integrators.** Callers need both endpoint access and entitlement.
Receiving a perimeter denial and an application denial are different conditions.

**For compliance.** Access decisions are made at two independent points and
recorded; entitlement is held as governance data with an approval workflow over
changes to it (see [ACD-102](portal-and-multi-party-authorization.md)).

## 7. Boundaries

This concept does not provide:

- **Authorization inside Krypton's key services.** The levels described here
  govern access to governance APIs. Krypton's own interfaces are reached
  through the components and transport described in
  [ACD-202](krypton-root-authority.md).
- **A single policy language across both levels.** The perimeter and the
  application evaluate different things with different mechanisms.
- **A quantified count of enforcement layers.** Documents enumerating a fixed
  number of sequential checks, or naming additional policy engines, overstate
  what this concept fixes.

## 8. References

- [ACD-101: CMK Governance Control Plane](cmk-governance-control-plane.md)
- [ACD-102: Portal & Multi-Party Authorization](portal-and-multi-party-authorization.md)
- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ADD-302: Transport Identity & Authorization Mapping](../add/transport-identity-and-authorization.md)
