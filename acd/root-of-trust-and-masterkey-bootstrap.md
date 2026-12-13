---
id: ACD-302
title: Root of Trust & Apex Protection
type: Architecture Concept Design
status: Active
version: 2.0
date: 2026-12-10
supersedes: ACD-302 Root of Trust & MasterKey Bootstrap
specified-by: ADD-202, ADD-105
verified-against: krypton @ 0.4.0
---

# ACD-302: Root of Trust & Apex Protection

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | Rewritten against the implementation. Removed Shamir-based bootstrap, which was never built. |
| 2.0 | 2026-12-10 | External key binding (`yok`) is now an implemented, operator-facing concept; AWS KMS is the first concrete external provider. Corrected the boundary that denied a BYOK distinction. |

## Purpose

How the apex of a key chain is protected, how that protection is changed over
time, and why the apex itself is not rotated.

## Context

The apex key cannot be protected by another Krypton key — there is nothing
above it. Its protection therefore comes from outside the system, which makes
every property of the apex a property of an external dependency: its
availability, its credentials, and the trust placed in whoever operates it.

That creates a tension. Depending on one external provider makes the apex as
available as that provider and no more. Depending on several raises the question
of which are acceptable, and who decides.

There is also a commercial dimension that is not merely presentational. A
customer who asks "can you read my data?" is asking who holds the material at
the top of the chain. An architecture that cannot answer that mechanically has
to answer it with a promise.

## Concept

### The apex is protected by providers drawn from an allow-list

The apex's specification names two things: the vault that holds its protected
form, and the set of protection providers permitted to protect it. At least one
permitted provider is required; the specification is rejected otherwise.

The allow-list is the control, not the provider choice. Which mechanisms are
acceptable for the most sensitive key in a deployment is declared configuration,
reviewable before the system runs, rather than something determined by whichever
provider a caller happens to name at runtime.

### Several providers may protect the apex at once

The permitted set is a list, and more than one provider may hold protection of
the apex concurrently.

```mermaid
flowchart TB
    APEX["Chain apex<br/>material in protected memory when unsealed"]

    subgraph ALLOW["Allow-list — declared in the apex specification"]
        P1["Provider A<br/>e.g. AWS KMS"]
        P2["Provider B<br/>e.g. a second account or region"]
    end

    VAULT[("Vault<br/>holds the protected form")]

    APEX --- VAULT
    P1 -->|"seals / unseals"| APEX
    P2 -->|"seals / unseals"| APEX

    style ALLOW stroke-dasharray: 4 3
```

This decouples apex availability from any single external dependency. A
deployment whose provider is unreachable is not a deployment whose apex is
lost, provided another permitted provider holds it. It also makes migration
between providers a sequence of ordinary operations rather than a re-keying
event.

**It is a redundancy control, not a separation-of-duties control.** Any one
permitted provider is sufficient to recover the apex. Nothing here requires two
parties to cooperate, and material that presents this as satisfying dual-control
obligations is wrong. Multi-party control exists in OpenKCM, but over
administrative *change* rather than over key recovery — see
[ACD-102](portal-and-multi-party-authorization.md).

### External key binding is the customer's hold on the chain

A binding attaches the apex to a key the customer owns in their own provider.
Four operations exist over it, and they are exposed to operators as commands as
well as RPCs:

| Operation | Effect | CLI |
| :--- | :--- | :--- |
| Bind | Attach the apex to an external key, extending the set of providers protecting it. | `kr yok bind` |
| Rotate authentication | Replace the credentials used to reach the provider. | `kr yok rotate-auth` |
| Rotate the provider key | Replace the external key material protecting the apex. | `kr yok rotate-key` |
| Unbind | Withdraw a provider from the set. | `kr yok unbind` |

None of them replaces the apex's own key material.

This is where sovereignty stops being a claim and becomes a mechanism. The
customer holds the external key; withdrawing the platform's access to it is an
action they take in their own provider, not a request to the operator. The
platform cannot prevent it, which is the point.

### Provider bindings have a lifecycle; the apex does not

What changes over time is the envelope around the apex and the credentials used
to open it — never the apex itself. Rotation hygiene applies to the external
material and the credentials, which are the parts exposed to an external system.

```mermaid
stateDiagram-v2
    [*] --> Unbound
    Unbound --> Bound: bind
    Bound --> Bound: rotate-auth
    Bound --> Bound: rotate-key
    Bound --> Unbound: unbind
    note right of Bound
        Apex key material is
        unchanged throughout
    end note
```

### The vault is tenant-aware, and erasure is a first-class operation

Protected material is held through a vault interface that operates per tenant:
preparing a tenant, importing, exporting and destroying individual secrets, and
destroying a tenant outright.

Destroying a tenant's vault contents is the platform's erasure primitive. Where
a chain's upper protection is withdrawn, the material beneath becomes
unrecoverable without any need to locate and overwrite the data it protected.
Cryptographic erasure is consequently a vault operation rather than a data
operation — which is what makes a deletion obligation satisfiable over data
spread across systems, replicas and backups.

### Unprotected material is confined while in use

Apex material that has been unsealed exists only in memory, within a protected
container rather than ordinary heap allocations, so it is not incidentally
copied, swapped or captured. The mechanism is specified in
[ADD-303](../add/secure-memory-and-zeroization.md).

## Rationale

**Permitted providers are declared rather than discovered** because the set of
mechanisms trusted with the apex is a security decision, and a security decision
made implicitly at runtime cannot be reviewed.

**Several providers are allowed concurrently** because an apex with one
protector inherits that protector's availability. The alternative — a single
provider plus an escrowed copy of the material — reintroduces exactly the
plaintext custody the design avoids.

**The apex is not rotated because its protection can be.** Replacing apex
material would invalidate every envelope beneath it; replacing the envelope
around it achieves the same hygiene at a fraction of the cost. Rotation
therefore targets the provider key and the credentials, which are the components
with external exposure.

**Binding is exposed to operators directly** because the customer's hold on
their own key is not an internal implementation detail. If exercising it
required a support request, it would not be a hold.

## Implications

**For operators.** Apex protection is configuration, validated at startup; a
specification naming no permitted provider will not start. Provider credentials
and provider keys rotate without a key ceremony. `kr yok unbind` of the last
binding that can recover a key is irreversible by design.

**For integrators.** There is no operation that rotates the apex, and none
should be expected. Migration between external providers is bind-then-unbind.

**For compliance.** The mechanisms permitted to protect the apex are enumerated
in configuration; provider credentials rotate independently of key material;
tenant erasure is achievable by destroying vault contents rather than by
overwriting data. Dual control over key recovery is **not** provided — see
above.

## Boundaries

This concept does not provide:

- **Threshold or split-knowledge reconstruction.** No (M,N) sharing scheme
  protects the apex. Documents describing a multi-party reconstruction ceremony
  as a bootstrap mode, or as satisfying dual-control obligations, describe a
  mechanism that is not present.
- **A platform root distinct from the chain apex.** There is one apex per chain.
  Documents describing a platform MasterKey separate from the customer-facing
  root, or several master keys with distinct purposes, do not correspond to the
  model.
- **Rotation of apex key material.** See above.
- **Hardware-level cross-tenant separation.** Tenant separation is described in
  [ACD-301](key-hierarchy-and-roles.md) and
  [ADD-402](../add/tenant-isolation-and-persistence.md), and is enforced in the
  application and in key identity rather than by hardware.
- **A general catalogue of external providers.** AWS KMS is implemented. Other
  providers require an implementation of the sealing interface; naming them as
  supported before one exists overstates the position.

## Appendix A: Custody Models

Earlier material described BYOK, HYOK and CYOK as distinct architectural
mechanisms. They are not three mechanisms — they are three custody arrangements
over the same binding, differing in where the external key lives and who
administers it:

| Arrangement | Where the external key lives | What the binding does |
| :--- | :--- | :--- |
| **Bring your own key** | The customer's provider account, created or imported by them. | The apex is sealed against it; the platform holds credentials to use it, never the material. |
| **Hold your own key** | The customer's own HSM or account, which the platform can reach but not administer. | As above; the customer can revoke the platform's access unilaterally. |
| **Control your own key** | The customer's account, with key policy administered entirely by them. | As above; policy changes at the provider take effect without the platform's involvement. |

The architecture does not branch on these. In all three the platform holds a
binding and credentials, and never the external key material — which is why the
distinction is commercial and operational rather than structural.

## References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-301: Key Hierarchy, Roles & Topology](key-hierarchy-and-roles.md)
- [ACD-304: Key Rotation & Lifecycle Management](key-rotation-strategies-and-lifecycle-management.md)
- [ADD-105: Krypton Operator CLI](../add/krypton-operator-cli.md)
- [ADD-202: Sealer Interface & Key Material Protection](../add/sealer-interface-and-key-material-protection.md)
- [ADD-402: Tenant Isolation & Persistence](../add/tenant-isolation-and-persistence.md)
