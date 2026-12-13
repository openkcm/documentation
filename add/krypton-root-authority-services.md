---
id: ADD-102
title: Krypton Root Authority Services
type: Architecture Design Document
status: Active
version: 3.0
date: 2026-12-13
supersedes: ADD-102 Crypto (Krypton) Engine (Regional)
implements: ACD-202
verified-against: krypton @ 0.4.0
---

# ADD-102: Krypton Root Authority Services

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | First specification. Replaced the regional engine document. |
| 2.0 | 2026-12-10 | Document control and numbered sections. |
| 3.0 | 2026-12-13 | Full reference treatment: complete configuration surface, KMIP listener list, authentication and identity, the root key specification in detail, and failure modes. |

## 1. Scope

What the Krypton root process serves, the configuration that determines it, and
the surfaces an operator or integrator reaches it through.

The concept is in [ACD-202](../acd/krypton-root-authority.md). The
configuration contract is in
[ADD-201](key-hierarchy-and-topology-configuration.md).

## 2. Process Composition

```mermaid
flowchart TB
    CFG["root.config.yaml<br/>11 top-level fields"] --> PROC["Krypton root process"]

    PROC --> GRPC["gRPC server"]
    PROC --> KMIPS["KMIP listeners (0..N)"]
    PROC --> RMGR["Root key manager"]

    GRPC --> S1["admin: tenants"]
    GRPC --> S2["admin: keys"]
    GRPC --> S3["admin: root key"]
    GRPC --> S4["admin: actions"]
    GRPC --> S5["agents: register · heartbeat · deregister"]
    GRPC --> S6["sealer"]

    RMGR --> VAULT[("Vault from root_key.vault")]
    RMGR --> EXT["External providers<br/>limited to root_key.allowed_providers"]
```

Unlike an agent, the root carries the whole model in its own file: the
hierarchy, the topology for every agent, its own segment and bindings, and the
apex specification. Nothing is delivered to it.

## 3. Served Interfaces

| Service | Purpose | Consumers |
| :--- | :--- | :--- |
| Admin — tenants | Tenant administration. | `kr`, operators, automation |
| Admin — keys | Key administration. | `kr`, operators, CMK via the bridge |
| Admin — root key | Administration of the providers protecting the apex. | `kr yok` |
| Admin — actions | Dispatch and inspection of actions against tenants, keys and key versions. | `kr action`, automation |
| Agents | Agent registration, heartbeat and deregistration. | Krypton agents |
| Sealer | Protection operations served to other components. | Krypton agents |
| KMIP | Two read operations, per configured listener. | Third-party KMIP clients |

The sealer service appears on both the root and agents. Which serves which is
determined by the topology's `parent_key_provider` references, not by role.

## 4. Root Key Administration

Four operations exist over the apex's protection. **None replaces the apex's
own key material**, and no fifth operation that would do so exists.

| RPC | CLI | Effect | Reversible |
| :--- | :--- | :--- | :--- |
| `CreateProvider` | `kr yok bind` | Adds a provider to the permitted set. | Yes, by removal |
| `RotateAuth` | `kr yok rotate-auth` | Replaces the authentication used to reach a provider. | By rotating again |
| `RotateProviderKey` | `kr yok rotate-key` | Replaces the external key material a provider uses. | No — the previous external key is no longer the one in use |
| `RemoveProvider` | `kr yok unbind` | Withdraws a provider from the set. | By re-binding, **only if another provider can still recover the apex** |

The last row is the dangerous one. Removing the final provider that can recover
the apex makes everything beneath it unrecoverable. That is the intended
erasure primitive — see
[ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md) — and it is not
undoable.

### 4.1 Root key specification

```yaml
root_key:
  allowed_providers:
    - providertest        # test-only; never in production
    - awskms
  vault:
    name: credentials-vault
    type: unsafe-sqlite-memory
```

| Field | Go type | Validation |
| :--- | :--- | :--- |
| `allowed_providers` | `[]sealer.Type` | Must be non-empty. Each value must be a known sealer type. |
| `vault` | `vaultprovider.Spec` | `{name, type, config}`. |

The root key manager resolves its vault from this specification and accepts
only the listed provider types. It satisfies the same sealing interface as
every other protection mechanism
([ADD-202](sealer-interface-and-key-material-protection.md)), so callers do not
distinguish it.

**The allow-list is checked; the appropriateness of its contents is not.** A
configuration naming `providertest` starts normally. See §9.

## 5. Agent Lifecycle Service

| RPC | Request | Response |
| :--- | :--- | :--- |
| `Register` | `agent_name`, `instance_id` | `config` (bytes — the delivered `AgentConfig`) |
| `SendHeartbeat` | `agent_name`, `instance_id` | — |
| `Deregister` | `agent_name`, `instance_id` | — |

| Field | Meaning |
| :--- | :--- |
| `agent_name` | The agent's role in the topology. Must match a declared segment name **and** the common name of the presented certificate. |
| `instance_id` | Distinguishes one running copy from another. |

The name/instance split is what makes a topology role scalable: several
instances presenting the same name receive the same configuration, because the
configuration belongs to the role rather than to the process.

The root is therefore the single place a deployment's shape is decided. Changing
what an agent may do is an edit to the root's topology, not to anything on the
agent host.

## 6. Administrative Actions

| Action type | Meaning |
| :--- | :--- |
| `ANNOUNCE_KEY` | Make a key known ahead of use. |
| `ACTIVATE_KEY` | Bring a key into service. |

| Target type | Addresses |
| :--- | :--- |
| `TARGET_TYPE_TENANT` | A tenant. |
| `TARGET_TYPE_KEY` | A key. |
| `TARGET_TYPE_KEY_VERSION` | A specific key version. |

`GetAction` retrieves an action's state, so the progress of asynchronous work is
read rather than inferred from timing. `kr action status` is the operator
surface over it.

Announce and activate are separate because existence and usability are
separate facts — a key can be present and known to the components that will use
it before any of them begins. See
[ACD-304](../acd/key-rotation-strategies-and-lifecycle-management.md).

## 7. KMIP Listeners

The root accepts a **list** of listeners under `kmips`:

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `name` | `string` | Listener name. |
| `bind_addr` | `string` | Bind address. |
| `port` | `int` | Listening port. |
| `tls` | `TLSServer` | `cert_path`, `key_path`, `ca_path`. |

Absent, no listener starts. Agents may also serve KMIP — see
[ADD-103](krypton-agent-services.md) §6 — and nothing is forwarded between
them.

## 8. Authentication and Identity

| Element | Type | Notes |
| :--- | :--- | :--- |
| `auth.type` | `AuthType` | `mtls` is the only defined value. |
| `auth.identity` | `[]IdentityConfig` | `{name, uri}` — named identity references. |
| `auth.config` | `AuthConfig` | For mTLS, `{server: TLSServer, client: TLSClient}`. |
| `connections` | `[]ConnectionConfig` | `{name, address{type, url}}`. Named addresses of participating components. |

Identity configuration is a list of named URIs rather than a single value,
which is what allows the root to recognise several distinct callers — agents,
the bridge, operators — under one authentication scheme.

## 9. Failure Modes

| Condition | Detected | Behaviour |
| :--- | :--- | :--- |
| `root_key.allowed_providers` empty | Startup | Rejected. |
| Unknown sealer type in the allow-list | Configuration load | Rejected. |
| Hierarchy or topology structurally invalid | Startup | Rejected, naming the rule — see [ADD-201](key-hierarchy-and-topology-configuration.md) §8. |
| Vault unreachable | First apex operation | That operation fails. |
| All permitted providers unreachable | First apex operation | The apex cannot be recovered; everything beneath is unusable until one returns. |
| Last provider removed | — | Apex unrecoverable. Permanent, by design. |
| Agent registers with an unknown name | `Register` | No configuration returned. |
| Test or unsafe provider configured | **Not detected** | Starts normally. A review responsibility. |

## 10. Source of Truth

| Subject | File |
| :--- | :--- |
| Served services, conditional KMIP startup, graceful shutdown | `krypton/cmd/root/main.go` |
| Root configuration structure | `krypton/internal/config/root.go` |
| Authentication, identity, TLS | `krypton/internal/config/auth.go`, `tls.go` |
| Connections and addresses | `krypton/internal/config/connection.go`, `address.go` |
| KMIP listener list | `krypton/internal/config/kmip.go` |
| Root key manager, vault resolution, permitted provider enforcement | `krypton/internal/keyprocessor/rootmanager.go` |
| Root key specification and validation | `krypton/internal/spec/rootkey.go` |
| Agent lifecycle RPCs | `krypton/api-specs/v1/proto/agents/agents.proto` |
| Action and target types | `krypton/api-specs/v1/proto/admin/actions/actions.proto` |
| Root key provider RPCs | `krypton/api-specs/v1/proto/admin/rootkey/rootkey.proto` |
| Shipped example | `krypton/examples/root.config.yaml` |

## 11. References

- [ACD-202: Krypton Root Authority](../acd/krypton-root-authority.md)
- [ACD-302: Root of Trust & Apex Protection](../acd/root-of-trust-and-masterkey-bootstrap.md)
- [ADD-103: Krypton Agent Services](krypton-agent-services.md)
- [ADD-105: Krypton Operator CLI](krypton-operator-cli.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](key-hierarchy-and-topology-configuration.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
- [ADD-301: KMIP Implementation Profile](kmip-implementation-profile.md)
