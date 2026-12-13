---
id: ACD-303
title: KMIP Interface
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-303 KMIP Integration & Crypto Data Plane
specified-by: ADD-301
---

# ACD-303: KMIP Interface

## Purpose

What role KMIP plays in OpenKCM, which component serves it, and why it is an
interoperability surface rather than the platform's data plane.

## Context

KMIP exists so that systems already speaking to a hardware security module can
speak to something else without being rewritten — encrypted database engines,
payment terminals, network encryption appliances. Its value is that a client
written years ago against an HSM keeps working.

That value is real and narrow. KMIP is a large specification, and the subset any
given server implements is what determines whether a particular client works.
Treating it as the platform's primary interface would mean every internal
operation had to be expressible in it, which is a constraint OpenKCM's own
components have no reason to accept.

## Concept

### KMIP is served by the root, and only when configured

The Krypton root may serve a KMIP endpoint. Whether it does is a deployment
decision: with no KMIP configuration present, no endpoint is started and the
system is complete without one.

Agents serve no KMIP endpoint. A deployment that needs KMIP needs it at the
root.

### The implemented surface is deliberately small

Two operations are served: retrieving a key, and retrieving a key's attributes.
The attributes exposed are the key's state, its cryptographic algorithm, its
length, and its object type.

This is a read surface. Key creation, destruction, revocation, rotation,
registration, search and cryptographic operations are not served over KMIP; they
belong to the administrative and key services described in
[ACD-202](krypton-root-authority.md) and [ACD-203](krypton-agent.md).

### KMIP is an adapter, not an architecture

Because the surface is small and read-only, KMIP does not constrain how keys are
structured, where they live, or which component may operate on them. Those are
settled by the chain and the topology
([ACD-301](key-hierarchy-and-roles.md)), and KMIP exposes a view onto the
result.

## Rationale

**KMIP is optional because most deployments do not need it.** Making it
mandatory would impose a protocol server, its port, and its attack surface on
every deployment to serve a compatibility case many never encounter.

**The surface is small because a partial implementation should be honest about
its extent.** A server that advertises broad KMIP support and fails on the third
operation a client tries is worse than one that implements two operations
clearly, because the failure surfaces late and in production.

**KMIP is root-side because it reads across the estate.** An agent holds one
span of one chain; a protocol intended to stand in for a central key server
belongs where the view is complete.

## Implications

**For operators.** KMIP is started only when configured. There is no KMIP
endpoint at agents.

**For integrators.** A KMIP client can retrieve keys and their attributes.
Clients requiring create, destroy, revoke, locate or cryptographic operations
over KMIP are not supported by the current surface, and should use the gRPC
services instead.

**For compliance.** Where an obligation is satisfied by "we speak KMIP", the
relevant question is which operations — this document states them exactly.

## Boundaries

This concept does not provide:

- **A full KMIP implementation.** Two operations are served. Documents
  describing a four-phase roadmap toward `Create`, `Register`, `Locate`,
  `Activate`, `Check`, `Re-Key`, `Archive`, `Poll`, `Encrypt` and `Decrypt`
  describe intent, not current capability.
- **KMIP at the edge.** Agents do not serve KMIP.
- **A split of KMIP operations between components.** There is no forwarding of
  KMIP requests from one component to another, because only one component
  serves KMIP at all.
- **A drop-in hardware HSM replacement.** That claim requires the operations a
  given client uses; with a read-only surface it holds only for read-only
  clients.

## References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [OASIS KMIP](https://docs.oasis-open.org/kmip/)
