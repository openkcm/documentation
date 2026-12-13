---
id: ADD-105
title: Krypton Operator CLI (`kr`)
type: Architecture Design Document
status: Active
version: 1.0
date: 2026-12-10
implements: ACD-202, ACD-304
verified-against: krypton @ 0.4.0
---

# ADD-105: Krypton Operator CLI (`kr`)

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-12-10 | First specification. The CLI did not exist at the previous reconciliation on 2026-11-16. |

## 1. Scope

The command surface of `kr`, the operator command-line interface to a Krypton
deployment, and how each command maps onto the architecture it drives.

This document covers the surface and its mapping. It is not a manual page; the
binary's own help is authoritative for flags.

## 2. Why This Document Matters

The CLI is where the architecture becomes visible to an operator. Every concept
the ACD set describes abstractly — two-phase key introduction, lifecycle
states, chain traversal, asynchronous actions, external key binding — appears
here as a command someone types. Reading this table is the fastest way to
understand what the system actually does.

It also means the CLI is a compatibility surface: a command name is an
operator-facing contract, and renaming one is a breaking change in a way that
renaming an internal function is not.

## 3. Session Model

Commands operate against a server connection and, for key operations, a
**selected tenant**. The selection is session state rather than a flag repeated
on every command.

```mermaid
flowchart LR
    L["kr login mtls<br/>or login no-auth"] --> S["kr select tenant &lt;id&gt;"]
    S --> OPS["key and action commands<br/>run against the selected tenant"]
    L -.->|"tenant-scoped flags"| OPS
```

| Command | Purpose |
| :--- | :--- |
| `kr login mtls` | Authenticate with mutual TLS. |
| `kr login no-auth` | Connect without authentication. |
| `kr select tenant [id]` | Select the tenant subsequent commands act within. |

`login no-auth` exists for development and for deployments that terminate
authentication ahead of the server. It is not a credential-free mode of a
secured deployment: what it does is omit client authentication from the
connection, and whether that is acceptable is a property of what sits in front
of the server.

## 4. Command Surface

### 4.1 Tenants

| Command | Purpose |
| :--- | :--- |
| `kr create tenant` | Create a tenant. |
| `kr get tenant <id>` | Retrieve one tenant. |
| `kr get tenants` | List tenants. |

### 4.2 Key lifecycle

These commands drive the lifecycle specified in
[ADD-204](key-lifecycle-states-and-key-tree.md).

| Command | Effect | Lifecycle transition |
| :--- | :--- | :--- |
| `kr announce` | Announce a new key in the selected tenant's chain. | Creates the key in `pre-activation`. |
| `kr activate` | Activate an existing key by tenant and key id. | `pre-activation` → `active` |
| `kr suspend` | Suspend an existing key. | `active` → `suspended` (reversible) |
| `kr mark-compromised` | Mark an existing key compromised. | → `compromised` |

Announce and activate are separate commands because they are separate
operations in the architecture, not because the CLI chose to split them. A key
can exist and be known to the components that will use it before any of them
begins using it — see [ACD-304](../acd/key-rotation-strategies-and-lifecycle-management.md) §Concept.

### 4.3 Key inspection and chain traversal

| Command | Returns |
| :--- | :--- |
| `kr get key` | A single key, by tenant id and key id. |
| `kr get keys` | Keys, with optional filters. |
| `kr get parent-keys` | The keys above a given key in the chain. |
| `kr get descendant-keys` | The keys below a given key in the chain. |

`parent-keys` and `descendant-keys` are the key tree's two traversal directions
exposed as commands. The direction matters operationally for the same reason it
matters in the implementation: re-protection proceeds downward from a rotated
key, while resolving a data key to its apex proceeds upward. See
[ADD-204](key-lifecycle-states-and-key-tree.md) §The Key Tree.

### 4.4 Asynchronous actions

| Command | Purpose |
| :--- | :--- |
| `kr action status` | Show the status of an action. |

Work that spans components is asynchronous, and a key records both the state of
that work and the identifier of the job performing it. This command is how an
operator reads that state rather than inferring progress from timing. See
[ADD-401](orbital-library-and-task-dispatch.md).

### 4.5 External key bindings (`yok`)

`yok` manages bindings to keys the customer owns outside Krypton — the
mechanism by which the chain apex is protected by a provider under the
customer's control.

| Command | Root key RPC | Effect |
| :--- | :--- | :--- |
| `kr yok bind` | `CreateProvider` | Bind a Krypton key to an external key. |
| `kr yok rotate-auth` | `RotateAuth` | Rotate the authentication used to reach the external provider. |
| `kr yok rotate-key` | `RotateProviderKey` | Rotate the external key used by the binding. |
| `kr yok unbind` | `RemoveProvider` | Withdraw the binding. |

The mapping is one-to-one with the root key service in
[ADD-102](krypton-root-authority-services.md) §3, and the same invariant holds
at the CLI as in the API: **no command rotates the apex key's own material.**
What rotates is the external key and the credentials used to reach it. See
[ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md).

Because `bind` and `unbind` change which providers can recover the apex, they
are the highest-consequence commands in the tool. Withdrawing the last binding
that can recover a key makes everything beneath it unrecoverable — which is the
intended erasure primitive, and is not reversible.

## 5. Mapping to the Architecture

```mermaid
flowchart TB
    subgraph CLI["kr"]
        A1["announce / activate"]
        A2["suspend / mark-compromised"]
        A3["get parent-keys / descendant-keys"]
        A4["action status"]
        A5["yok bind / unbind / rotate-*"]
    end

    A1 --> B1["Admin action types<br/>ANNOUNCE_KEY · ACTIVATE_KEY"]
    A2 --> B2["Lifecycle states<br/>suspended · compromised"]
    A3 --> B3["Key tree traversal"]
    A4 --> B4["Key processing state + job id"]
    A5 --> B5["Root key provider RPCs"]

    B1 --> C["ADD-102 §4"]
    B2 --> D["ADD-204 §2"]
    B3 --> D
    B4 --> E["ADD-401"]
    B5 --> F["ADD-102 §3"]
```

## 6. Observations for Maintainers

**A command name is a contract.** Operators script against these. Renaming
`mark-compromised` or `yok unbind` breaks runbooks in a way that renaming an
internal symbol does not, and deserves the same care as changing an API.

**The help text contains a typo.** `mark-compromised` is described as "Mark a
key as compormised". It is user-visible and worth correcting; it is noted here
rather than silently fixed because this repository does not hold that source.

**There is no command that rotates the apex.** This is correct and should stay
correct. If one is ever added, [ADR-201](../adr/masterkey-definition-and-immutability-standard.md)
and [ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md) both have to
change with it, because the invariant they record would no longer hold.

## 7. Source of Truth

| Subject | File |
| :--- | :--- |
| Root command and session model | `krypton/cli/cmd/root.go` |
| Authentication | `krypton/cli/cmd/login.go`, `mtls_auth.go`, `no_auth.go` |
| Tenant selection and creation | `krypton/cli/cmd/select.go`, `create.go`, `tenant.go` |
| Key lifecycle commands | `krypton/cli/cmd/announce.go`, `activate.go`, `suspend.go`, `compromise.go` |
| Key inspection and traversal | `krypton/cli/cmd/get.go`, `key.go` |
| Action status | `krypton/cli/cmd/action.go` |
| External key bindings | `krypton/cli/cmd/yok.go` |
| Connection handling and output formatting | `krypton/cli/cmd/connection.go`, `format.go` |

## 8. References

- [ACD-202: Krypton Root Authority](../acd/krypton-root-authority.md)
- [ACD-302: Root of Trust & Apex Protection](../acd/root-of-trust-and-masterkey-bootstrap.md)
- [ACD-304: Key Rotation & Lifecycle Management](../acd/key-rotation-strategies-and-lifecycle-management.md)
- [ADD-102: Krypton Root Authority Services](krypton-root-authority-services.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](key-lifecycle-states-and-key-tree.md)
