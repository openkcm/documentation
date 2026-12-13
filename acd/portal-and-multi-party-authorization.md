---
id: ACD-102
title: Portal & Multi-Party Authorization
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-11
supersedes: ACD-102 OpenKCM CMK & Sovereign Portal
specified-by: ADD-104
verified-against: cmk @ main
---

# ACD-102: Portal & Multi-Party Authorization

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Established the proposal lifecycle; removed quorum rules that were not implemented. |
| 2.0 | 2026-12-11 | Added platform-assigned approvers and the lifecycle diagram; sharpened the separation-of-duties claim. |

## 1. Purpose

How an administrative decision is proposed, reviewed and executed, and what the
platform does and does not enforce about who may do each.

## 2. Context

Key management concentrates power. An administrator who can withdraw a key can
deny a customer access to their own data, and an administrator who can grant one
can expose it. Both are single actions with large consequences, and both are
attractive to anyone who compromises a privileged account.

The usual mitigation is procedural: a rule that two people must agree. A rule
that lives only in a runbook is not a control, because the system will execute a
single administrator's instruction regardless. Making it a control means the
platform has to represent a decision as something separable from its execution.

## 3. Concept

### 3.1 A decision is an object, not an API call

An administrative change is proposed rather than applied. The proposal is a
record with a lifecycle, and execution is a transition within that lifecycle
rather than the immediate effect of the request that created it.

This is the structural move that makes everything else possible. Once a decision
exists as an object, it can be reviewed, approved by someone other than its
author, recorded with both identities, and allowed to lapse.

### 3.2 The lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed: create
    Proposed --> Approved: approve
    Approved --> Confirmed: confirm
    Confirmed --> Executed: execute
    Proposed --> Rejected: reject
    Approved --> Rejected: reject
    Proposed --> Expired: expire
    Approved --> Expired: expire
    Proposed --> Revoked: revoke
    Approved --> Revoked: revoke
    Confirmed --> Failed: fail
    Executed --> [*]
    Rejected --> [*]
    Expired --> [*]
    Revoked --> [*]
    Failed --> [*]
```

Approval and confirmation being separate transitions is what allows more than
one identity to be required before anything happens: the identity that approves
need not be the identity that confirms, and neither need be the proposer.

A proposal that nobody acts on expires rather than waiting indefinitely, which
prevents an abandoned proposal from being executed much later in a context
nobody reviewed.

`REJECT` and `FAIL` are deliberately distinct. Rejection is a decision; failure
is an outcome. An auditor asking "why did this not happen?" needs to know which.

### 3.3 Approvers are assigned by the platform

Who may approve a proposal is determined by the platform from the permissions
in force, not nominated by the proposer.

This closes the obvious hole. If a proposer chose their own approver, the
two-identity requirement would be satisfiable by one person with two accounts
or one cooperative colleague — the control would be present in form and absent
in substance.

### 3.4 Workflows cover the consequential objects

The mechanism applies to actions on keys, on key configurations and on systems,
and emits notifications as a proposal progresses. Notification routing is a
plugin boundary, so where alerts are delivered is a deployment choice rather
than a fixed integration — see
[ACD-401](extension-points-plugins-vaults-and-sealers.md).

### 3.5 The portal is the human surface

Administrators interact with governance through a web interface. It is the
surface through which proposals are raised and reviewed, and through which the
groups that hold entitlement are administered.

The portal is a client of the governance API, not a separate authority.
Anything it can do is available through the API, and the checks described in
[ACD-104](identity-and-zero-trust-authorization.md) apply equally to both.

## 4. Rationale

**Decisions are separated from execution** because a control that depends on
people following a procedure is not a control. Separating them lets the platform
hold the requirement.

**Approvers are platform-assigned** because self-selected oversight is not
oversight.

**Expiry is part of the lifecycle** because a pending proposal is a latent
action. Without expiry, a proposal raised under one set of circumstances could
be executed under quite another.

**Both identities are recorded** because the audit value of multi-party control
comes from being able to show afterwards who proposed and who approved, not
merely that two approvals existed.

## 5. Implications

**For operators.** Consequential changes have a lifecycle and may require more
than one identity. Proposals can expire, and an expired proposal must be raised
again rather than resumed.

**For integrators.** Submitting an administrative change may return a proposal
rather than a completed action. Clients must handle the proposed state.

**For compliance.** Separation of duties over administrative change is
expressible in the platform, approvers are not self-selected, and the record of
a change includes its proposer, its approver and its execution.

Note the scope precisely: this is multi-party control over **change**, not over
**key recovery**. Any one permitted provider can recover the chain apex —
see [ACD-302](root-of-trust-and-masterkey-bootstrap.md). Material that cites
this concept as satisfying dual control over key material is citing the wrong
control.

## 6. Boundaries

This concept does not provide:

- **Multi-party authorization by default.** The lifecycle makes it expressible;
  whether a given action requires a second identity is configuration. Documents
  describing multi-party authorization as a hard-coded constraint on every
  administrative call overstate what the platform enforces on its own.
- **Quorum rules over named groups.** Rules of the form "one member of this
  group and one of that" are not a described feature of the workflow mechanism.
- **Dual control over key recovery.** See §5.
- **Specific notification integrations.** Where alerts go depends on which
  notification plugin is configured, and the built-in implementation does
  nothing. See [ACD-401](extension-points-plugins-vaults-and-sealers.md).

## 7. References

- [ACD-101: CMK Governance Control Plane](cmk-governance-control-plane.md)
- [ACD-104: Identity & Authorization](identity-and-zero-trust-authorization.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
- [ACD-401: Extension Points](extension-points-plugins-vaults-and-sealers.md)
- [ADD-104: Workflow & Portal Contracts](../add/workflow-and-portal-contracts.md)
