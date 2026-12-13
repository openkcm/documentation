---
id: ADR-105
title: Declared Key Chain & Topology
type: Architecture Design Record
status: Active
date: 2026-11-16
supersedes: ADR-102
---

# ADR-105: Declared Key Chain & Topology

## Status

Active. Records the decision implemented in `krypton`, and supersedes the fixed
four-tier model of [ADR-102](tiered-envelope-encryption-model.md).

## Context

Envelope encryption requires a chain of keys, each protecting the next. Two
questions follow that a fixed tier model answers implicitly and badly:

1. **How deep is the chain?** Deployments differ. A development cluster wants
   two keys; a sovereign multi-region deployment wants more layers to separate
   tenant, service and data scopes.
2. **Which component may operate on which part of it?** The apex must sit
   somewhere well guarded; the data keys must sit near the workloads. A fixed
   model answers this by naming components in the architecture, which means
   changing the division requires changing the software.

A fixed four-tier chain forces either a build per deployment shape, or a chain
long enough for the largest deployment carrying unused layers everywhere else.

## Decision

The chain and the assignment of components to it are **declared configuration,
validated at startup**.

- A **chain** is a name and an ordered list of key specifications. Position
  defines parentage. Depth is unconstrained.
- Each position declares a **kind** (an operator-chosen name, carrying no
  semantics) and a **role** (`root`, `kek`, `tek`, `dek`), which determines
  permitted use. `AES256` is the only accepted algorithm.
- A **topology** divides the chain into contiguous **spans**, each assigned to
  one component. The span containing the apex belongs to the root authority;
  every other span belongs to an agent and must begin at a `tek`.
- An agent's boundary key declares its own protection and **which span is
  entitled to provide its parent**. That claim is validated against the topology
  before the deployment serves traffic.
- Invalid combinations are rejected at startup, by seventeen named error
  conditions, rather than failing at first use.

## Consequences

**Positive.** One build serves every deployment shape. Moving a component
boundary is a configuration change. Usage safety derives from role, so it
survives a chain being lengthened. Misconfiguration is a startup failure, and
the failure names the rule it broke. The authority boundary between components
is reviewable as configuration rather than inferred from runtime behaviour.

**Negative.** Configuration carries weight that code previously carried: a
reviewer must read the chain and topology to know a deployment's trust
structure. The validation surface is large, and its error conditions are part of
the operator-facing contract.

**Neutral.** The familiar L1–L4 names become a profile rather than a structure.
Their mapping is kept in one place,
[ACD-301 Appendix A](../acd/key-hierarchy-and-roles.md#appendix-a-the-l1l4-profile).

## References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADR-102: Tiered Envelope Encryption (L1–L4)](tiered-envelope-encryption-model.md) — amended
