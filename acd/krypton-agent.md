---
id: ACD-203
title: Krypton Agent
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-203 Crypto (Krypton) Gateway – High-Performance Ephemeral Data Plane
specified-by: ADD-103, ADD-201
---

# ACD-203: Krypton Agent

## Purpose

What a Krypton agent is responsible for, and what it means for a component other
than the root to hold part of a key chain.

## Context

Keys near the bottom of a chain are used often and by applications that are
sensitive to latency. Keys near the top are used rarely and must be guarded
closely. A single process serving both would either place the apex wherever
workloads happen to run, or place key operations far from the workloads that
need them.

An agent is the component that takes over the lower part of a chain. The upper
part, and the authority to define the division, remain with the root
([ACD-202](krypton-root-authority.md)).

## Concept

### An agent owns a delegated span

An agent's span begins at a delegation boundary key and continues downward. It
never contains the apex. The span's extent is not the agent's to choose: it is
part of the topology the root validates and serves.

The boundary key is where the handover is expressed. It carries its own
protection, and it declares which span is entitled to provide its parent. The
agent therefore operates on keys whose parent lies outside its own
custody, and says so explicitly rather than relying on a parent being supplied.

### An agent obtains its identity and configuration from the root

An agent presents a name and an instance identifier and receives its
configuration in return. The name identifies the role the agent plays in the
topology; the instance identifier distinguishes one running copy from another.
It then maintains a heartbeat for as long as it is serving, and announces its
departure on shutdown.

The distinction between name and instance is what allows an agent to be scaled
or replaced. Several instances presenting the same name are several copies of
one topology role, not several roles.

### An agent serves keys over gRPC

An agent exposes operations on the keys within its span: the keys themselves,
their versions, the tenants they belong to, and protection. These are gRPC
services.

An agent serves no KMIP listener. Where KMIP is required it is served by the
root, and only when configured.

### An agent holds its own persistence

An agent keeps the records for the keys in its span locally rather than reading
them from the root's store. Combined with configuration arriving at
registration, this means an agent's steady-state operation does not route key
reads through the root.

### Protection crosses the boundary as an interface, not as a key

Protection is requested through the same interface wherever it is performed. An
agent may protect material locally, and may also serve protection requests made
by another component.

This is the substance of the delegation model: what crosses the boundary between
root and agent is a protection operation, not plaintext key material handed from
one custody to another.

## Rationale

**The span is assigned rather than claimed** because two agents claiming
overlapping authority is a correctness failure, and it is detectable only where
the whole topology is visible. Assignment from the root makes the division
reviewable in one place.

**Configuration arrives at registration** so that identity and authority are
established in the same exchange. An agent that could start with local
configuration could start with a span the root does not agree it owns.

**The southbound protocol is gRPC** because an agent's callers are the
platform's own components and workloads, for which a typed, streaming-capable
interface is a better fit than a protocol designed for interoperability with
third-party key management appliances. KMIP's role is interoperability, which is
a concern of the deployment's edge rather than of every agent.

**Operations are exposed rather than keys** because an agent's purpose is to put
the operation near the workload. Moving the key instead would move the custody
problem with it.

## Implications

**For operators.** An agent requires a route to the root to start, since that is
where its configuration comes from. Once running, operations within its span do
not depend on the root being reachable, but its heartbeat does.

**For integrators.** An agent's interface is gRPC. Expecting a KMIP endpoint at
the agent will not work; KMIP is a root-side, optional capability.

**For compliance.** An agent's authority is bounded by a span declared centrally
and validated before it serves traffic, and no agent's span includes the apex.

## Boundaries

This concept does not provide:

- **Apex access.** An agent's span cannot contain the apex, and this is enforced
  during topology validation.
- **A KMIP interface.** Agents serve gRPC. Descriptions of a KMIP-listening
  gateway that handles data-key operations locally and tunnels other KMIP
  operations to a core describe an arrangement that is not present.
- **Offline startup.** An agent cannot configure itself.
- **Independent span definition.** An agent cannot widen or redefine what it
  operates on.

## References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADD-202: Sealer Interface & Key Material Protection](../add/sealer-interface-and-key-material-protection.md)
