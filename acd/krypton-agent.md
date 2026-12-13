---
id: ACD-203
title: Krypton Agent
type: Architecture Concept Design
status: Active
version: 3.0
date: 2026-12-13
supersedes: ACD-203 Crypto (Krypton) Gateway – High-Performance Ephemeral Data Plane
specified-by: ADD-103, ADD-201
verified-against: krypton @ 0.4.0
---

# ACD-203: Krypton Agent

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Replaced the Gateway component model. |
| 2.0 | 2026-12-13 | Corrected the KMIP claim in place. |
| 3.0 | 2026-12-13 | Full treatment: the configuration split as the enforcement mechanism, the certificate binding, the start/run asymmetry, and the agent's place in the data path. |

### Correction carried in this version

Version 1.0 stated that an agent serves no KMIP listener. That was wrong — an
agent serves one whenever a listener is present in the configuration delivered
to it. The correction is explained in
[ACD-303 v2.0](kmip-interface.md#correction-in-this-version).

## 1. Purpose

What a Krypton agent is responsible for, what it means for a component other
than the root to hold part of a key chain, and what prevents it from holding
more.

## 2. Context

Keys near the bottom of a chain are used often and by applications sensitive to
latency. Keys near the top are used rarely and must be guarded closely. A single
process serving both would either place the apex wherever workloads happen to
run, or place key operations far from the workloads that need them.

Neither is acceptable, and the compromise usually reached — caching upper key
material near the workload — gives away the custody property that made the
architecture worth building.

An agent is the component that takes over the lower part of a chain without
taking custody of the upper part. The upper part, and the authority to define
the division, remain with the root ([ACD-202](krypton-root-authority.md)).

## 3. Concept

### 3.1 An agent owns a delegated span

An agent's span begins at a delegation boundary key and continues downward. It
never contains the apex. The span's extent is not the agent's to choose: it is
part of the topology the root validates and serves.

```mermaid
flowchart LR
    K0["K0 · root"] --> K1["K1 · kek"]
    K1 --> K2["K2 · tek"]
    K2 --> K3["K3 · dek"]

    subgraph ROOTSPAN["root segment"]
        K0
        K1
    end
    subgraph AGENTSPAN["agent segment — agent-k1"]
        K2
        K3
    end

    K2 -.->|"parent_key_provider: root<br/>+ its own sealer"| K1
```

The boundary key is where the handover is expressed. It carries its own
protection and declares which span is entitled to provide its parent. The agent
therefore operates on keys whose parent lies outside its own custody, and says
so explicitly rather than relying on a parent being supplied.

### 3.2 Authority arrives; it cannot be taken

An agent's local configuration names a server and itself — four fields. Its
span, its bindings, the chain it participates in, its heartbeat interval and
whether it serves KMIP all arrive from the root at registration.

This is the enforcement mechanism, and it is stronger than validation. There is
no local setting an operator can edit to widen an agent's authority, because the
value is not read from there at all. A compromised agent host yields that
agent's span and nothing more.

The name under which an agent registers is bound to the common name of the
certificate it presents. Without that binding, `Register(agent_name, …)` would
be an unauthenticated request for arbitrary authority — the name is simply a
string in the request. Issuing a certificate is therefore part of adding an
agent.

### 3.3 An agent serves workloads two ways

| Interface | Serves | Shape |
| :--- | :--- | :--- |
| gRPC | Keys, key versions, tenants, sealing within the span. | The platform's own typed interface. |
| KMIP | Two read operations, over mutual TLS, when a listener is delivered. | The interoperability surface, for clients written against key servers. |

The KMIP listener is the part worth dwelling on. An agent runs next to the
workload; a KMIP endpoint on that agent gives a third-party client a local,
standards-compliant key endpoint rather than one a region away. Compatibility
and locality are usually a trade; here they are not.

### 3.4 An agent holds its own persistence

An agent keeps the records for keys in its span locally rather than reading them
from the root. Combined with configuration arriving at registration, this means
steady-state operation does not route key reads through the root.

### 3.5 Protection crosses the boundary as an interface, not as a key

Protection is requested through the same interface wherever it is performed. An
agent may protect material locally, and may also serve protection requests made
by another component.

This is the substance of the delegation model: what crosses the boundary
between root and agent is a protection *operation*, not plaintext key material
handed from one custody to another. An agent that never receives its parent's
material cannot leak it.

## 4. Rationale

**The span is assigned rather than claimed** because two agents claiming
overlapping authority is a correctness failure detectable only where the whole
topology is visible. Assignment from the root makes the division reviewable in
one place.

**Configuration arrives at registration** so that identity and authority are
established in the same exchange. An agent that could start from local
configuration could start with a span the root does not agree it owns.

**Operations are exposed rather than keys** because an agent's purpose is to
put the operation near the workload. Moving the key instead would move the
custody problem with it.

**Both gRPC and KMIP are served** because the platform's own components want a
typed interface and third-party clients want a standard one, and an agent is
the only place where serving the standard one does not cost locality.

## 5. Implications

**For operators.** An agent requires a route to the root to start. Once
running, operations within its span do not depend on the root being reachable,
but its heartbeat does — and a restart during a root outage will not recover.
Plan rolling restarts accordingly.

Enabling an agent's KMIP listener is a change at the root, since the
configuration is delivered.

**For integrators.** An agent serves gRPC, and may serve KMIP. The KMIP surface
is two read operations; clients needing creation or cryptographic operations
should use the gRPC services.

**For compliance.** An agent's authority is bounded by a span declared centrally
and validated before it serves traffic; no agent's span includes the apex; and
the authority it holds is tied to the certificate it presents.

## 6. Boundaries

This concept does not provide:

- **Apex access.** An agent's span cannot contain the apex, enforced during
  topology validation.
- **Offline startup.** An agent cannot configure itself.
- **Independent span definition.** An agent cannot widen or redefine what it
  operates on.
- **Forwarding of KMIP requests to another component.** An agent's listener
  answers from the span that agent holds; unsupported operations are answered as
  unsupported, not tunnelled. Descriptions of a gateway that handles some verbs
  locally and forwards the rest describe an arrangement that is not present.
- **Caching of upper key material.** An agent does not hold its parent's
  material, cached or otherwise.

## 7. References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ACD-303: KMIP Interface](kmip-interface.md)
- [ACD-402: Resilience & Component Independence](resilience-and-component-independence.md)
- [ADD-103: Krypton Agent Services](../add/krypton-agent-services.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
