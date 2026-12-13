---
id: ADD-302
title: Transport Identity & Authorization Mapping
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-302 mTLS & Identity Mapping
implements: ACD-104
---

# ADD-302: Transport Identity & Authorization Mapping

## Scope

The two authorization checks a request passes, and what each is composed of.

The concept is in
[ACD-104](../acd/identity-and-zero-trust-authorization.md).

## Perimeter Authorization

An external authorization service sits behind the gateway and answers whether a
request may proceed, before it reaches the service it addresses.

| Package | Responsibility |
| :--- | :--- |
| `extauthz` | The authorization check itself. |
| `policies` | Policy definition and evaluation. |
| `oauth2client` | OAuth2/OIDC client handling. |
| `session` | Session handling. |
| `clientdata` | Caller data extraction. |
| `ratestore` | Request-rate state. |
| `audit`, `auditqueue` | Recording decisions, with queueing. |
| `handler`, `apierrors`, `metric`, `tracing` | Serving, errors and observability. |

Policy is evaluated with **Cedar**, a declarative policy language, rather than
expressed in code. This is what makes the platform's access surface reviewable
as a policy set by people who are not reading the application.

Rate limiting and session handling sit here for the same reason authorization
does: they concern whether a request should proceed at all, independently of
what it asks for.

Decisions are recorded through this service's own audit path. **A denial at the
perimeter is evidence held here, not an absence in CMK's records** —
reconstructing a request's history means reading both.

## Application Authorization

CMK performs the second check against its own authorization data.

| File | Responsibility |
| :--- | :--- |
| `api_endpoint_mapping.go` | Maps API endpoints to the policies governing them. |
| `api_policies.go`, `policies.go` | Policy definitions. |
| `authorization_data.go` | The data a decision is evaluated against. |
| `check.go` | The decision itself. |
| `handler.go` | Integration into request handling. |
| `loader/` | Loading policy and authorization data. |
| `logging.go` | Decision logging. |

This check can express what the perimeter cannot, because it is the only point
that knows which tenant's resources are in scope and what the caller is entitled
to do with them. Entitlement is carried by group membership, held as governance
records.

## Why Both

The two levels answer different questions with different information:

| Question | Answered where | Using |
| :--- | :--- | :--- |
| May this caller reach this endpoint? | Perimeter | The request and caller identity |
| May this caller perform this operation on this tenant's resources? | CMK | Governance data |

A request must pass both. A gateway misconfiguration leaves the application
check standing; an application defect leaves the perimeter standing. Neither
substitutes for the other, and a perimeter able to answer the second question
would require governance data at the edge.

## Administration

Perimeter policy is infrastructure configuration, maintained by whoever operates
the platform. Group membership and entitlement are governance data, maintained
by tenant administrators through the portal. The separation of levels is also a
separation of who must be trusted with what.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Perimeter authorization packages | `extauthz/internal/` |
| Cedar dependency | `extauthz/go.mod` |
| Application authorization | `cmk/internal/authz/` |

## References

- [ACD-104: Identity & Authorization](../acd/identity-and-zero-trust-authorization.md)
- [ADD-101: CMK Control Plane & Registry](cmk-control-plane-and-registry.md)
- [ADD-501: Audit Record Format](audit-record-format.md)
