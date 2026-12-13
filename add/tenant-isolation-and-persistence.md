---
id: ADD-402
title: Tenant Isolation & Persistence
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-402 Regional Keystore & RLS Schema
implements: ACD-301, ADR-103
---

# ADD-402: Tenant Isolation & Persistence

## Scope

How tenant separation is enforced in persistence, which differs between the two
services, and which mechanisms are not in place.

This document replaces a specification of PostgreSQL row-level security. No
row-level security is declared by either service; see
[Boundaries](#boundaries).

## Two Services, Two Mechanisms

| Service | Mechanism | Enforced by |
| :--- | :--- | :--- |
| CMK | One database schema per tenant | PostgreSQL, through the connection's schema search path |
| Krypton | Tenant identity carried on every record and in every key identity | Application code and cryptographic binding |

The difference follows from what each service stores. CMK holds governance data
whose shape is identical across tenants, making a schema per tenant a natural
unit. Krypton holds keys whose identity is itself tenant-scoped, making tenant
identity part of the data rather than a property of where it is kept.

## CMK: Schema per Tenant

Each tenant is provisioned a dedicated schema, created idempotently during
tenant onboarding. Work on behalf of a tenant sets the connection's search path
to that schema for the duration of a transaction, and resets it to `public`
afterwards. Migrations run per tenant schema rather than once globally.

Two properties follow. A query issued while the search path is set resolves
unqualified table names within one tenant's schema only, so a missing tenant
predicate cannot silently read another tenant's rows. And the reset is explicit,
so a connection returned to the pool does not carry a tenant's search path to
the next borrower.

Tenant identifiers reach SQL through a quoting helper rather than string
concatenation, since a schema name cannot be a bound parameter.

## Krypton: Tenant in the Record and in the Key

Every key, key version and store record carries a tenant identifier. Beyond
storage, tenant identity participates in two places that persistence alone would
not reach:

- **Composite identity.** A key version is identified by
  `(tenant_id, key_id, version, revision)`. Tenant is part of the primary
  identity of the row, not an attribute of it.
- **Cryptographic binding.** The same composite is bound into the authenticated
  data of every protection operation, so protected material from one tenant
  cannot be unsealed as another tenant's, irrespective of how it was obtained.

The second is the substantive control. A query-layer mistake exposes a row; it
does not yield usable key material, because the material's protection is bound
to the tenant that owns it.

## Boundaries

**No row-level security is declared.** As of 2026-11-16 neither `krypton`, `cmk`
nor `cmk-krypton-bridge` contains any `ROW LEVEL SECURITY` or `CREATE POLICY`
statement. Documents describing RLS policies as the isolation mechanism describe
something that is not present.

The consequence is specific and worth stating plainly: in Krypton, isolation
depends on application code supplying the tenant predicate, with cryptographic
binding as the backstop against material misuse. A deployment that must show
database-enforced isolation as a control independent of application correctness
has to add it, and should not assume it is inherited.

CMK's schema separation is database-enforced, but by schema resolution rather
than by policy. A statement that qualifies a table name explicitly can still
cross schemas if the role is permitted to; separation rests on the search path
and on role grants, not on a per-row predicate the database applies regardless.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Tenant schema creation and per-tenant migration | `cmk/internal/multitenancy/postgres/migrator.go:65` |
| Search path set, reset and inspection | `cmk/internal/multitenancy/postgres/schema.go:31,37,45` |
| Tenant on key and key version records; composite identity | `krypton/pkg/model/key.go`, `krypton/pkg/model/keyversion.go` |
| Tenant in the protection binding | `krypton/internal/sealer/sealer.go` |

## References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ADR-103: Multi-Tenant Cryptographic Isolation Standard](../adr/multi-tenant-cryptographic-isolation-standard.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](key-version-revision-and-rewrap.md)
