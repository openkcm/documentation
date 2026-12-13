---
id: ADD-102
title: Krypton Root Authority Services
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-102 Crypto (Krypton) Engine (Regional)
implements: ACD-202
---

# ADD-102: Krypton Root Authority Services

## Scope

What the Krypton root process serves, and the surfaces an operator or
integrator reaches it through.

The concept is in [ACD-202](../acd/krypton-root-authority.md).

## Served Interfaces

The root runs one gRPC server and, when configured, one KMIP server.

| Service | Purpose |
| :--- | :--- |
| Admin — tenants | Tenant administration. |
| Admin — keys | Key administration. |
| Admin — root key | Administration of the providers protecting the apex. |
| Admin — actions | Dispatch of actions against tenants, keys and key versions. |
| Agents | Agent registration, heartbeat and deregistration. |
| Sealer | Protection operations served to other components. |
| KMIP | Read operations, started only when KMIP configuration is present. See [ADD-301](kmip-implementation-profile.md). |

The sealer service appears on both the root and the agent. This is deliberate:
either may serve protection for the other, and which does is a consequence of
the topology rather than of the component's identity.

## Root Key Administration

Four operations exist over the apex's protection. None replaces the apex's own
key material.

| Operation | Effect |
| :--- | :--- |
| `CreateProvider` | Adds a provider to the permitted set. |
| `RotateAuth` | Replaces the authentication used to reach a provider. |
| `RotateProviderKey` | Replaces the external key material a provider uses. |
| `RemoveProvider` | Withdraws a provider from the set. |

There is no rotate-the-apex operation, by design — see
[ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md).

### Root key specification

| Field | Meaning |
| :--- | :--- |
| `allowed_providers` | The sealer types permitted to protect the apex. Must be non-empty; an empty list is rejected at startup. |
| `vault` | The vault specification holding the apex's protected form. |

The component implementing apex protection resolves its vault from this
specification and accepts only the listed provider types. It satisfies the same
sealing interface as every other protection mechanism
([ADD-202](sealer-interface-and-key-material-protection.md)), so callers do not
distinguish it.

## Agent Lifecycle

| RPC | Request | Response |
| :--- | :--- | :--- |
| `Register` | agent name, instance id | the agent's configuration, as bytes |
| `SendHeartbeat` | agent name, instance id | — |
| `Deregister` | agent name, instance id | — |

The agent name identifies a role in the topology; the instance id distinguishes
one running copy. Two instances presenting the same name receive the same
configuration, which is what makes an agent role scalable without per-instance
configuration management.

## Administrative Actions

Actions are addressed at a target and carry a type.

| Action type | Meaning |
| :--- | :--- |
| `ANNOUNCE_KEY` | Make a key known ahead of use. |
| `ACTIVATE_KEY` | Bring a key into service. |

| Target type | Addresses |
| :--- | :--- |
| `TARGET_TYPE_TENANT` | A tenant. |
| `TARGET_TYPE_KEY` | A key. |
| `TARGET_TYPE_KEY_VERSION` | A specific key version. |

Action state is retrievable, so the progress of an asynchronous action is
observable rather than inferred.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Served services and conditional KMIP startup | `krypton/cmd/root/main.go` |
| Root key manager, vault resolution, permitted provider enforcement | `krypton/internal/keyprocessor/rootmanager.go` |
| Root key specification and its validation | `krypton/internal/spec/rootkey.go` |
| Agent lifecycle RPCs | `krypton/api-specs/v1/proto/agents/agents.proto` |
| Action and target types | `krypton/api-specs/v1/proto/admin/actions/actions.proto` |
| Root key provider RPCs | `krypton/api-specs/v1/proto/admin/rootkey/rootkey.proto` |

## References

- [ACD-202: Krypton Root Authority](../acd/krypton-root-authority.md)
- [ADD-103: Krypton Agent Services](krypton-agent-services.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](key-hierarchy-and-topology-configuration.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
