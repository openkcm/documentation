---
id: ACD-401
title: "Extension Points: Plugins, Vaults & Sealers"
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-10
supersedes: ACD-401 OpenKCM Plugin Architecture & Abstraction Layers
specified-by: ADD-403, ADD-404
verified-against: krypton @ 0.4.0, cmk @ main
---

> **Document control.** v1.0 (2026-11-16) separated the three extension points
> that earlier material had conflated into one "keystore interface". v2.0
> (2026-12-10) records the AWS KMS sealer, which took the sealer count from two
> to three.

# ACD-401: Extension Points: Plugins, Vaults & Sealers

## Purpose

Where OpenKCM is extensible, and why the three places it is extensible are
distinct mechanisms rather than one.

## Context

"Pluggable" is easy to assert and hard to use. A single abstraction covering
everything external — identity providers, storage backends, key protection,
notification sinks — tends to become a lowest common denominator that fits none
of them, and it hides which extension carries security weight.

OpenKCM instead has three separate extension points, each in a different
service and each answering a different question. Keeping them distinct is what
allows the one that matters cryptographically to be constrained by an
allow-list, while the others stay open.

## Concept

### Three extension points

| Extension point | Service | Question it answers |
| :--- | :--- | :--- |
| Plugin catalog | CMK | How does governance reach an external system? |
| Vault providers | Krypton | Where is protected material kept? |
| Sealers | Krypton | How is material protected? |

### CMK plugins extend governance

CMK's plugin system is a catalog into which implementations register. Six
families exist, each covering one direction in which governance reaches outward:

| Family | Concern |
| :--- | :--- |
| `identity-management` | Provisioning and reconciling identities. |
| `key-management` | External key management operations. |
| `keystore-management` | External keystore administration. |
| `certificate-issuer` | Issuing certificates. |
| `notification` | Emitting governance events outward. |
| `system-information` | Reporting system and capability information. |

Every family ships a built-in `no-op` implementation, and `identity-management`
additionally ships a SCIM implementation. The practical consequence is that a
default deployment is inert at these boundaries: governance decisions are made
and recorded, but nothing is propagated outward until a real implementation is
configured. This is a deliberate default — a platform that silently does nothing
is safer than one that silently does something — but it means "the plugin
exists" and "the integration works" are separate questions for an operator.

### Vault providers decide where material rests

A vault is where protected material is kept. A provider is named, typed, and
carries its own configuration, so a deployment refers to a vault by name rather
than by backend.

Vaults are tenant-aware. Beyond storing and retrieving individual secrets, a
vault can prepare a tenant and destroy a tenant outright — which is what makes
erasure a storage operation rather than a data operation. See
[ACD-302](root-of-trust-and-masterkey-bootstrap.md).

### Sealers decide how material is protected

A sealer protects and recovers key material. Three forms are available for
deployment — protection against a configured secret, protection by AWS Key
Management Service, and protection delegated to another component across the
network — alongside a test double used only in integration tests. All present
one interface, so the component requesting protection does not know, and does
not need to know, which is bound.

That the set has grown from two to three without any caller changing is the
point of the interface, not an incidental detail: adding AWS KMS extended what
a deployment can anchor trust in without touching the components that request
protection.

This is the extension point that carries cryptographic weight, and it is the one
that is constrained. The chain apex names the sealer types permitted to protect
it, and a type outside that list cannot be used however it is configured.
Elsewhere in a chain, sealers are bound per chain position by the topology.

### The three compose, they do not overlap

A chain position binds a sealer, which protects material that rests in a vault.
A CMK plugin may administer an external keystore that a vault provider happens
to target. Nothing requires them to agree, because they answer different
questions, and conflating them is what produced the single "keystore interface"
abstraction this document supersedes.

## Rationale

**The extension points are separate because their trust properties differ.** How
material is protected is a cryptographic decision that must be constrained;
where it rests is an operational one; how governance reaches an external system
is an integration one. One abstraction over all three would have to be governed
by the strictest, which would make ordinary integrations needlessly rigid.

**Built-in implementations are no-ops rather than best guesses** so that an
unconfigured boundary is visibly unconfigured. A default that approximated real
behaviour would make a missing integration look like a working one.

**Vaults are named rather than typed at the point of use** so that moving a
deployment between backends is a configuration change in one place.

## Implications

**For operators.** A default deployment propagates nothing at CMK's plugin
boundaries; each integration must be configured deliberately. The sealer types
acceptable for the chain apex are an allow-list, and widening it is a security
decision.

**For integrators.** Extending governance means registering into the plugin
catalog for the relevant family. Extending storage or protection in Krypton is a
different mechanism and is not reached through that catalog.

**For compliance.** The mechanisms permitted to protect the apex are enumerated
in configuration rather than determined at runtime, and tenant erasure is
available as a vault operation.

## Boundaries

This concept does not provide:

- **A single pluggable keystore interface.** The "KSI" abstraction spanning CMK
  and Krypton storage does not exist; the two are separate mechanisms in
  separate services.
- **Four plugin families.** There are six. Documents and diagrams listing
  Identity, Keystore, SystemInfo and Notify omit certificate issuance and
  distinguish neither key management from keystore management.
- **Working integrations by default.** See above; the built-ins are no-ops
  except SCIM.
- **An edge component with its own storage plugins.** Descriptions of a gateway
  persisting data keys into a local pluggable vault describe a component that
  does not exist; see [ACD-203](krypton-agent.md).
- **A catalogue of supported external products.** Which backends are available
  is a property of the implementations present in a deployment, not of this
  architecture. One external key-management provider is implemented today, and
  naming others as supported tiers overstates the position.

## References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-302: Root of Trust & Apex Protection](root-of-trust-and-masterkey-bootstrap.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](../add/key-hierarchy-and-topology-configuration.md)
- [ADD-202: Sealer Interface & Key Material Protection](../add/sealer-interface-and-key-material-protection.md)
