---
id: ADD-103
title: Krypton Agent Services
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-103 Crypto (Krypton) Gateway Module (Sidecar)
implements: ACD-203
---

# ADD-103: Krypton Agent Services

## Scope

What a Krypton agent serves, how it starts, and what it holds locally.

The concept is in [ACD-203](../acd/krypton-agent.md).

## Startup Sequence

1. The agent dials the root over gRPC. Transport credentials are TLS where
   configured; otherwise the connection is insecure and intended for
   development only.
2. It calls `Register` with its agent name and instance id, and receives its
   configuration in the response.
3. It opens its local store, constructs its key-processing manager from the
   received configuration, and binds its gRPC server to its configured port.
4. It begins serving, and maintains a heartbeat for as long as it runs.
5. On shutdown it stops the gRPC server gracefully and deregisters.

An agent has no usable configuration before step 2 completes. There is no local
configuration file that substitutes for it, so an agent cannot start while the
root is unreachable.

## Served Interfaces

| Service | Purpose |
| :--- | :--- |
| Keys | Operations on the keys within the agent's span. |
| Key versions | Operations on their versions, including those requiring key processing. |
| Tenants | Tenant operations within the agent's scope. |
| Sealer | Protection operations served to other components. |

All are gRPC. **No KMIP endpoint is served by an agent.**

## Local State

An agent opens its own database. Key records for its span are read from and
written to that store rather than fetched from the root, so steady-state
operation does not route key reads through the root.

## Memory Protection at the Transport Boundary

The agent's gRPC server is constructed with a stats handler from the protected
memory package, so protection applied to key material extends to material
crossing the RPC boundary rather than ending at the edge of the process's own
data structures. See [ADD-303](secure-memory-and-zeroization.md).

## Connection Registry

Outbound connections an agent needs — including to whichever component provides
its parent key — are built from a registry constructed over its configured
connections, so a provider is referred to by name in configuration rather than
by address in code.

## Span Constraints

An agent's span is validated centrally before the deployment serves traffic. The
rules, their error identifiers and their messages are in
[ADD-201](key-hierarchy-and-topology-configuration.md). In summary: the span
must begin at a `tek`, must not contain the apex, must not end at a `root` or
(unless single-key) a `tek`, and its starting key must declare both a sealer and
a parent key provider.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Startup, registration, served services, local store, graceful shutdown | `krypton/cmd/agent/main.go` |
| Agent lifecycle RPCs | `krypton/api-specs/v1/proto/agents/agents.proto` |
| Key, key version and tenant services | `krypton/api-specs/v1/proto/agents/` |
| Segment validation rules | `krypton/internal/spec/hierarchy_validation.go` |

## References

- [ACD-203: Krypton Agent](../acd/krypton-agent.md)
- [ADD-102: Krypton Root Authority Services](krypton-root-authority-services.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](key-hierarchy-and-topology-configuration.md)
- [ADD-303: Secure Memory & Zeroization](secure-memory-and-zeroization.md)
