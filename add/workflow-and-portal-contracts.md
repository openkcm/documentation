---
id: ADD-104
title: Workflow & Portal Contracts
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-104 Sovereign Portal & BYOK Workflows
implements: ACD-102
---

# ADD-104: Workflow & Portal Contracts

## Scope

The approval lifecycle an administrative change moves through, and which objects
it applies to.

The concept is in
[ACD-102](../acd/portal-and-multi-party-authorization.md).

## Transitions

A proposal moves between states by transition. Eight exist:

| Transition | Meaning |
| :--- | :--- |
| `CREATE` | The proposal is raised. |
| `APPROVE` | An authorised identity approves it. |
| `CONFIRM` | A further identity confirms it. |
| `EXECUTE` | The approved change is applied. |
| `REJECT` | It is declined. |
| `REVOKE` | It is withdrawn after having been raised. |
| `EXPIRE` | It lapses without being acted upon. |
| `FAIL` | Execution was attempted and did not succeed. |

### Why approve and confirm are separate

These are the transitions that make multi-party authorisation expressible. With
a single approval step, "two people must agree" can only be a procedure. With
two, the identity that approves and the identity that confirms can be required
to differ, and neither need be the proposer.

Whether a given action requires both is configuration. The platform provides
the mechanism; this document does not assert a default, and material claiming
that every administrative call is hard-constrained to multi-party approval
overstates it.

### Why expire exists

A pending proposal is a latent action. Without expiry, one raised under a set of
circumstances could be executed much later under quite different ones, having
been reviewed by nobody in between.

### Why fail is distinct from reject

`REJECT` is a decision; `FAIL` is an outcome. Keeping them apart means the
record distinguishes "we decided not to" from "we tried and could not", which
are different facts for an auditor and for an operator.

## Covered Objects

Workflows exist for three kinds of action:

| Action group | Covers |
| :--- | :--- |
| Key actions | Changes to keys. |
| Key configuration actions | Changes to key configuration. |
| System actions | Changes to systems. |

Notification is emitted as a proposal progresses. Where notifications are
delivered depends on the configured notification plugin, whose built-in
implementation does nothing — see [ADD-404](plugin-catalog.md).

## Portal

The portal is a client of the governance API rather than a separate authority.
Any action available through it is available through the API, and the
authorization checks in [ADD-302](transport-identity-and-authorization.md)
apply equally to both.

Clients must handle a submitted change returning a **proposal** rather than a
completed action.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Transitions and their set | `cmk/internal/workflow/types.go` |
| Workflow engine | `cmk/internal/workflow/workflow.go` |
| Key actions | `cmk/internal/workflow/key_actions.go` |
| Key configuration actions | `cmk/internal/workflow/key_configuration_actions.go` |
| System actions | `cmk/internal/workflow/system_actions.go` |
| Notification emission | `cmk/internal/workflow/notification.go` |

## References

- [ACD-102: Portal & Multi-Party Authorization](../acd/portal-and-multi-party-authorization.md)
- [ADD-101: CMK Control Plane & Registry](cmk-control-plane-and-registry.md)
- [ADD-501: Audit Record Format](audit-record-format.md)
