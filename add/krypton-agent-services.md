---
id: ADD-103
title: Krypton Agent Services
type: Architecture Design Document
status: Active
version: 3.0
date: 2026-12-13
supersedes: ADD-103 Crypto (Krypton) Gateway Module (Sidecar)
implements: ACD-203
verified-against: krypton @ 0.4.0
---

# ADD-103: Krypton Agent Services

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | First specification. Replaced the Gateway sidecar document. |
| 2.0 | 2026-12-10 | Document control and numbered sections. |
| 3.0 | 2026-12-13 | Full reference treatment. **Corrects the claim that agents serve no KMIP.** Adds the bootstrap/delivered configuration split, the startup sequence in detail, keep-alive semantics, authentication, and failure modes. |

### Correction in this version

Versions 1.0–2.0 stated "**No KMIP endpoint is served by an agent.**" That was
wrong. An agent constructs a KMIP server whenever one is present in the
configuration delivered to it, serving unwrapped data keys to KMIP clients over
mutual TLS. See §6.

## 1. Scope

What a Krypton agent serves, how it starts, what it holds locally, and what it
is prevented from doing.

The concept is in [ACD-203](../acd/krypton-agent.md). The configuration
contract is in [ADD-201](key-hierarchy-and-topology-configuration.md).

## 2. The Configuration Split

An agent has two configurations, and the difference between them is the
architecture.

| | Bootstrap configuration | Delivered configuration |
| :--- | :--- | :--- |
| **Source** | A file on the agent host | The root's `Register` response |
| **Written by** | The operator | The root, from its topology |
| **Fields** | 4 | 10 |
| **Contains** | `name`, `role`, `auth`, `krypton_root.address` | `name`, `role`, `segment`, `key_bindings`, `hierarchy`, `connections`, `identity`, `selector_labels`, `keep_alive`, `kmip` |

```yaml
# agent.config.yaml — the entire local configuration
name: agent-k1
role: agent
krypton_root:
  address:
    type: grpc
    url: localhost:8080
```

Everything that determines what an agent may do — which span it holds, which
machinery binds each key kind, which chain it participates in, whether it
serves KMIP — is absent from this file and arrives from the root.

**There is no local file an operator can edit to widen an agent's authority.**
That is the enforcement mechanism, and it is stronger than a validation rule
because there is nothing to validate: the value simply is not read from here.

## 3. Startup Sequence

```mermaid
sequenceDiagram
    participant Op as Operator
    participant A as Agent
    participant R as Root
    participant DB as Local store

    Op->>A: start with bootstrap config
    A->>R: dial krypton_root.address (gRPC, TLS per auth)
    A->>R: Register(agent_name, instance_id)
    Note over R: name must match certificate CN
    R-->>A: AgentConfig (segment, bindings, hierarchy, …)
    A->>DB: open local store
    A->>A: build key-processing manager from delivered config
    A->>A: bind gRPC server (+ KMIP listener if delivered)
    A->>R: SendHeartbeat every keep_alive seconds
    Note over A: serving
    Op->>A: shutdown
    A->>A: graceful stop
    A->>R: Deregister(agent_name, instance_id)
```

### 3.1 Sequence detail

| Step | Action | Failure consequence |
| :--- | :--- | :--- |
| 1 | Dial the root over gRPC. Transport credentials are TLS where `auth` is configured; otherwise the connection is insecure. | No configuration; the agent cannot start. |
| 2 | `Register(agent_name, instance_id)`. | Rejected if the name does not resolve to a topology segment, or does not match the presented certificate. |
| 3 | Receive `AgentConfig` as bytes in the response. | — |
| 4 | Open the local store. | Startup fails. |
| 5 | Construct the key-processing manager from the delivered bindings. | Startup fails; a binding naming an unknown provider type is rejected here. |
| 6 | Bind the gRPC server on the configured port; construct the KMIP server if `kmip` was delivered. | Startup fails. |
| 7 | Maintain the heartbeat. | See §5. |
| 8 | On shutdown, stop gracefully and deregister. | A missed deregistration leaves the root's view stale until the heartbeat lapses. |

**An agent cannot start while the root is unreachable.** This is the
start/run asymmetry recorded in
[ACD-402](../acd/resilience-and-component-independence.md): once running, an
agent serves its span without the root, but it cannot recover from a restart
during a root outage. A rolling restart of agents during such an outage will
not come back.

## 4. Served Interfaces

| Service | Scope | Transport |
| :--- | :--- | :--- |
| Keys | Operations on keys within the agent's span. | gRPC |
| Key versions | Operations on their versions, including those requiring key processing. | gRPC |
| Tenants | Tenant operations within the agent's scope. | gRPC |
| Sealer | Protection operations served to other components. | gRPC |
| KMIP | Two read operations, when a listener is delivered. | KMIP over mTLS |

The sealer service appears on both the root and the agent. Which one serves
protection for the other is a consequence of the topology — specifically of
which binding carries a `parent_key_provider` — rather than of the component's
role. See [ADD-202](sealer-interface-and-key-material-protection.md).

### 4.1 Memory protection at the transport boundary

The agent's gRPC server is constructed with a stats handler from the protected
memory package, so protection applied to key material extends to material
crossing the RPC boundary rather than ending at the edge of the process's own
data structures. See [ADD-303](secure-memory-and-zeroization.md).

Without it, material would be protected in use and exposed in transit through
the serialisation layer — the gap most easily missed, because application code
never handles the intermediate copy.

## 5. Keep-Alive

| Property | Value |
| :--- | :--- |
| Configuration field | `keep_alive` (delivered) |
| Type | integer seconds |
| Default | **30** |

The heartbeat is what keeps the root's view of live agents current. It is
delivered rather than locally configured for the same reason everything else
is: an agent that could lengthen its own heartbeat could delay the root
noticing it had gone.

## 6. KMIP Listener

An agent serves KMIP when a `kmip` block is present in its delivered
configuration.

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `name` | `string` | Listener name. |
| `bind_addr` | `string` | Bind address. |
| `port` | `int` | Listening port. |
| `tls` | `TLSServer` | `cert_path`, `key_path`, `ca_path`. |

The agent's listener serves **unwrapped data keys to KMIP clients over mutual
TLS**. This is the deployment shape the agent exists to enable: a
standards-compliant key endpoint on the same node or pod as the application,
rather than a region away.

The operation surface is two read operations, identical to the root's, and
nothing is forwarded between components. See
[ADD-301](kmip-implementation-profile.md).

## 7. Local State

An agent opens its own database. Key records for its span are read from and
written to that store rather than fetched from the root, so steady-state
operation does not route key reads through the root.

This is what makes the start/run asymmetry possible: the agent needs the root
to learn *what* it may do, not to do it.

## 8. Authentication and Connections

| Element | Type | Notes |
| :--- | :--- | :--- |
| `auth.type` | `AuthType` | `mtls` is the only defined value. |
| `auth.config` | `AuthConfig` | Implementation-specific; for mTLS, server and client TLS material. |
| TLS material | `cert_path`, `key_path`, `ca_path` | Per side. |
| `connections` | `[]ConnectionConfig` | Named addresses the agent may reach: `{name, address{type, url}}`. |
| `identity` | `[]IdentityConfig` | `{name, uri}` — identity references. |

Outbound connections, including to whichever component provides the agent's
parent key, are resolved by **name** through a connection registry rather than
by address in code. A provider is therefore referred to by a topology name and
bound to an address by configuration.

### 8.1 The certificate binding

An agent's name must match the common name of the certificate it presents —
documented in the topology type as "Agent name (must match cert CN)".

This is what makes `Register(agent_name, instance_id)` safe. The agent name is
an ordinary string in the request; without binding it to the presented
identity, any agent could request any other agent's configuration and thereby
its span. Issuing a certificate is consequently part of adding an agent, and a
certificate CN is not a free-form label.

## 9. Span Constraints

An agent's span is validated centrally before the deployment serves traffic.
In summary, the span must:

| # | Constraint |
| :--- | :--- |
| 1 | Begin at a key with role `tek`. |
| 2 | Not contain the key with role `root`. |
| 3 | Not end at a key with role `root`. |
| 4 | Not end at a key with role `tek`, unless the span is a single key. |
| 5 | Have a `parent_key_provider` on its starting key. |
| 6 | Have a `sealer` on its starting key. |
| 7 | Have a `cryptor` on every bound kind. |
| 8 | Have bindings covering the span's range exactly. |

The rules, their error identifiers and their messages are in
[ADD-201](key-hierarchy-and-topology-configuration.md) §8.

## 10. Failure Modes

| Condition | Detected | Behaviour |
| :--- | :--- | :--- |
| Root unreachable at startup | Dial or `Register` | Agent does not start. |
| Agent name not in topology | `Register` | No configuration returned. |
| Agent name not matching certificate CN | Connection | Cannot obtain that name's configuration. |
| Delivered binding names an unknown provider type | Manager construction | Startup fails. |
| Local store unavailable | Startup | Startup fails. |
| Parent provider unreachable at run time | First operation needing it | That operation fails; operations within the span that do not need the parent continue. |
| Heartbeat lapses | Root side | The root's view of live agents goes stale. |
| Shutdown without deregistration | Root side | As above, until the heartbeat lapses. |

## 11. Source of Truth

| Subject | File |
| :--- | :--- |
| Startup, registration, served services, local store, KMIP construction, graceful shutdown | `krypton/cmd/agent/main.go` |
| Bootstrap and delivered configuration types, keep-alive default | `krypton/internal/config/agent.go` |
| Authentication and TLS types | `krypton/internal/config/auth.go`, `tls.go` |
| Connection and address types | `krypton/internal/config/connection.go`, `address.go` |
| KMIP listener configuration | `krypton/internal/config/kmip.go` |
| Agent lifecycle RPCs | `krypton/api-specs/v1/proto/agents/agents.proto` |
| Key, key version and tenant services | `krypton/api-specs/v1/proto/agents/` |
| Segment validation rules | `krypton/internal/spec/hierarchy_validation.go` |
| Certificate-name binding | `krypton/internal/spec/topology.go` |
| Shipped example | `krypton/examples/agent.config.yaml` |

## 12. References

- [ACD-203: Krypton Agent](../acd/krypton-agent.md)
- [ACD-303: KMIP Interface](../acd/kmip-interface.md)
- [ACD-402: Resilience & Component Independence](../acd/resilience-and-component-independence.md)
- [ADD-102: Krypton Root Authority Services](krypton-root-authority-services.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](key-hierarchy-and-topology-configuration.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
- [ADD-301: KMIP Implementation Profile](kmip-implementation-profile.md)
- [ADD-303: Secure Memory & Zeroization](secure-memory-and-zeroization.md)
