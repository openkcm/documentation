---
id: ACD-303
title: KMIP Interface
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-13
supersedes: ACD-303 KMIP Integration & Crypto Data Plane
specified-by: ADD-301
verified-against: krypton @ 0.4.0
---

# ACD-303: KMIP Interface

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Established the small read-only surface and removed the Core/Gateway operation split. |
| 2.0 | 2026-12-13 | **Corrects a factual error**: agents can serve KMIP. See below. |

### Correction in this version

Version 1.0 stated that agents serve no KMIP endpoint and that a deployment
needing KMIP needs it at the root. **That was wrong.** Both the root process and
agents construct a KMIP server when one is configured, and the agent's is
described in the source as serving unwrapped data keys to KMIP clients over
mTLS.

The error came from checking only the root's wiring and inferring the agent's
absence rather than reading it. The operation surface — two read operations —
was correct and is unchanged.

The correction matters because it restores a deployment shape the previous
version ruled out: a KMIP endpoint next to the workload, which is the
arrangement the agent exists to make possible.

## 1. Purpose

What role KMIP plays in OpenKCM, which components serve it, and why it is an
interoperability surface rather than the platform's primary interface.

## 2. Context

KMIP exists so that systems already speaking to a hardware security module can
speak to something else without being rewritten — encrypted database engines,
payment terminals, network encryption appliances. Its value is that a client
written years ago against an HSM keeps working.

That value is real and narrow. KMIP is a large specification, and the subset any
given server implements determines whether a particular client works. Treating
it as the platform's primary interface would mean every internal operation had
to be expressible in it, which is a constraint OpenKCM's own components have no
reason to accept.

## 3. Concept

### 3.1 KMIP is optional, and available on both process roles

```mermaid
flowchart TB
    subgraph ROOT["Krypton root"]
        RK["KMIP listeners<br/>config key: kmips<br/>zero or more"]
        RG["gRPC admin services"]
    end
    subgraph AGENT["Krypton agent"]
        AK["KMIP listener<br/>delivered config key: kmip<br/>optional"]
        AG["gRPC key services"]
    end
    C1["KMIP client<br/>near the workload"]
    C2["KMIP client<br/>central"]

    C1 -->|"Get · GetAttributes"| AK
    C2 -->|"Get · GetAttributes"| RK

    style RK stroke-dasharray: 4 3
    style AK stroke-dasharray: 4 3
```

Whether either serves KMIP is a deployment decision. With no KMIP
configuration present, no listener is started and the system is complete
without one.

The root's configuration accepts a list of listeners; an agent receives at most
one, as part of the configuration delivered to it at registration (see
[ADD-201](../add/key-hierarchy-and-topology-configuration.md) §2.3).

### 3.2 An agent-side listener is the point

An agent holds a declared span of the lower chain and runs close to the
workloads it serves. A KMIP listener on that agent puts a standards-compliant
key endpoint on the same node or in the same pod as the application, serving
unwrapped data keys over mutual TLS.

This is what makes the interoperability argument worth anything. A KMIP client
that must cross a region to reach a central server gains compatibility and
loses the locality the architecture is built around; one that reaches a local
agent gains both.

### 3.3 The implemented surface is deliberately small

Two operations are served, in both places:

| Operation | Served |
| :--- | :--- |
| `Get` | Yes |
| `GetAttributes` | Yes |
| Everything else | No — answered as operation-not-supported |

Four attributes are exposed through `GetAttributes`: the key's state, its
cryptographic algorithm, its length, and its object type.

This is a **read surface**. Key creation, destruction, revocation, rotation,
registration, search and cryptographic operations are not served over KMIP;
they belong to the administrative and key services described in
[ACD-202](krypton-root-authority.md) and [ACD-203](krypton-agent.md), and to
the operator CLI in [ADD-105](../add/krypton-operator-cli.md).

### 3.4 KMIP is an adapter, not an architecture

Because the surface is small and read-only, KMIP does not constrain how keys
are structured, where they live, or which component may operate on them. Those
are settled by the chain and the topology
([ACD-301](key-hierarchy-and-roles.md)), and KMIP exposes a view onto the
result.

Nothing is forwarded between components to serve a KMIP request. A listener
answers from the span its own process holds.

## 4. Rationale

**KMIP is optional because most deployments do not need it.** Making it
mandatory would impose a protocol server, its port and its attack surface on
every deployment to serve a compatibility case many never encounter.

**Both roles can serve it because locality is the architecture's purpose.**
Restricting KMIP to the root would mean the one interface designed for
third-party clients was the one interface that could not be placed near them.

**The surface is small because a partial implementation should be honest about
its extent.** A server that advertises broad KMIP support and fails on the
third operation a client tries is worse than one that implements two operations
clearly, because the failure surfaces late and in production.

## 5. Implications

**For operators.** KMIP listeners start only where configured. An agent's
listener arrives in its delivered configuration, so enabling it is a change at
the root, not on the agent host.

**For integrators.** A KMIP client can retrieve keys and their attributes.
Clients requiring create, destroy, revoke, locate or cryptographic operations
over KMIP are not supported by the current surface and should use the gRPC
services instead. A client that opens its session with `DiscoverVersions` or
`Query`, as many do, will not get past the handshake.

**For compliance.** Where an obligation is satisfied by "we speak KMIP", the
relevant question is which operations — [ADD-301](../add/kmip-implementation-profile.md)
states them exactly.

## 6. Boundaries

This concept does not provide:

- **A full KMIP implementation.** Two operations are served. Documents
  describing a roadmap toward `Create`, `Register`, `Locate`, `Activate`,
  `Check`, `Re-Key`, `Archive`, `Poll`, `Encrypt` and `Decrypt` describe
  intent, not current capability.
- **A split of KMIP operations between components.** Both roles serve the same
  two operations; neither forwards to the other.
- **A drop-in hardware HSM replacement.** That claim requires the operations a
  given client uses; with a read-only surface it holds only for read-only
  clients.
- **Write access to key material over KMIP.** Keys are created and managed
  through the administrative surfaces, not through this one.

## 7. References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ADD-105: Krypton Operator CLI](../add/krypton-operator-cli.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADD-301: KMIP Implementation Profile](../add/kmip-implementation-profile.md)
- [OASIS KMIP](https://docs.oasis-open.org/kmip/)
