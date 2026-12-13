---
id: ACD-202
title: Krypton Root Authority
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-202 Crypto (Krypton) – Regional Governance & KMIP Unsealing
specified-by: ADD-102, ADD-201
---

# ACD-202: Krypton Root Authority

## Purpose

What the Krypton root process is responsible for, and why the authority over the
upper part of a key chain is concentrated in one component.

## Context

A key chain has an apex that must be protected outside Krypton, and leaves that
must be reachable from wherever workloads run. Those two requirements pull in
opposite directions: the apex wants to sit in one well-guarded place under one
set of credentials, while the leaves want to sit close to the applications using
them.

Krypton resolves this by separating authority from execution reach. One process
— the root — holds the top of the chain and everything not explicitly delegated.
Agents hold delegated spans and reach the workloads. This document covers the
root; [ACD-203](krypton-agent.md) covers the agent.

## Concept

### The root holds the top span

The root owns the span of the chain containing the apex. By construction that
span begins at the first key, and it cannot end at a key marked as a delegation
boundary — the boundary key belongs to whichever agent takes over there.

Consequently there is exactly one component in a deployment that can reach the
apex, and the extent of what it retains is whatever has not been delegated.

### The root key is protected through a vault, under an allow-list

The apex is sealed rather than held in the clear. Protection is performed
through a vault backend resolved from the apex's own specification, and the
specification names which protection mechanisms are permitted for it.

The allow-list matters more than the vault choice. It means the set of
mechanisms acceptable for the most sensitive key in the deployment is declared
configuration, reviewable before the system runs, rather than a consequence of
whatever a caller requests at runtime.

### Agents are configured from the root

An agent does not carry its own configuration. It presents an agent name and an
instance identifier to the root, and the root returns the configuration that
agent is to run with. The agent then maintains a heartbeat, and announces its
departure when it stops.

This makes the root the single place where the shape of a deployment is
decided. Two instances of the same agent receive the same configuration because
they present the same agent name, and a change to a span's definition does not
have to be distributed to each instance separately.

### Sealing may itself be delegated

Protection is expressed through one interface regardless of where it happens.
The root may perform protection locally against a vault, or delegate it to a
remote agent across the network; both are the same interface to the code that
calls it.

The consequence is that delegation is not a special mode of operation. A span
whose protection lives elsewhere differs from one protected locally only in
which implementation is bound to it.

### Governance interfaces are the root's, not the agent's

The root serves the administrative surface of the deployment: tenant
administration, key administration, apex administration, and the dispatch of
operations that act on whole chain positions. It also serves the agent
lifecycle. Work that spans components is asynchronous and reconciled rather than
performed inline.

KMIP is served by the root, and only when configured. It is one protocol through
which cryptographic operations may be requested, not the architecture's
southbound interface.

## Rationale

**Authority is concentrated because the apex cannot be divided.** Any component
able to reach the apex is able to reach everything beneath it. Limiting that to
one process makes the blast radius of a compromise a property of deployment
topology rather than of how many components happen to be running.

**Configuration is distributed from the root because spans must agree.** A
chain's division into spans is a single consistent decision. If each agent
carried its own copy, two agents could claim overlapping authority and the
disagreement would surface at runtime; serving configuration centrally means the
division is validated once, where it is defined.

**Protection is one interface so that topology can change without code
changing.** Making local and delegated protection interchangeable is what allows
a deployment to move a boundary without altering the components either side of
it.

## Implications

**For operators.** The root is the component whose availability governs
administrative operations and agent startup. An agent cannot start without
reaching the root, because that is where it obtains its configuration.

**For integrators.** The administrative surface is the root's. KMIP availability
is a deployment choice, so an integration that assumes KMIP is present should
confirm it is configured.

**For compliance.** The mechanisms permitted to protect the apex are declared,
and the set of components able to reach it is one.

## Boundaries

This concept does not provide:

- **A second component with apex access.** No agent holds the apex; this is
  enforced when the topology is validated, not by convention.
- **KMIP as the primary interface.** KMIP is optional and root-served. Documents
  describing a KMIP front door at the edge, with unwrap operations delegated
  inward to a core, describe an arrangement that is not present.
- **Threshold reconstruction of the apex.** Apex protection is vault-backed
  under an allow-list; no split-knowledge scheme forms part of this concept. See
  [ACD-302](root-of-trust-and-masterkey-bootstrap.md).
- **Autonomous agents.** An agent with no route to the root has no
  configuration, so offline agent startup is outside this concept.

## References

- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ACD-302: Root of Trust & Sealing](root-of-trust-and-masterkey-bootstrap.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADD-202: Sealer Interface & Key Material Protection](../add/sealer-interface-and-key-material-protection.md)
