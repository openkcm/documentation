---
id: ADD-403
title: Vault Providers
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-403 Pluggable Keystore Interface (KSI)
implements: ACD-401
---

# ADD-403: Vault Providers

## Scope

The interface a vault implements, how a vault is named and configured, and what
a vault is required to support.

The concept is in
[ACD-401](../acd/extension-points-plugins-vaults-and-sealers.md).

## The Vault Interface

A vault is tenant-aware. Six operations make up the contract:

| Operation | Purpose |
| :--- | :--- |
| `PrepareTenant` | Establish whatever the backend needs before a tenant's secrets can be stored. |
| `ImportSecret` | Store a secret under a name. |
| `ExportSecret` | Retrieve a stored secret. |
| `DestroySecret` | Remove one secret. |
| `DestroyTenant` | Remove a tenant's contents entirely. |
| `Info` | Report the implementation's identity and properties. |

`PrepareTenant` and `DestroyTenant` are what make tenancy a property of the
storage layer rather than a naming convention over a flat store. A backend that
needs per-tenant structure — a namespace, a mount, a schema — creates it in
`PrepareTenant` rather than inferring it from key names.

`DestroyTenant` is the platform's cryptographic erasure primitive. Removing a
tenant's protecting material makes everything beneath it unrecoverable without
any operation on the data those keys protected — see
[ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md).

## Provider Specification

A vault is referred to by name, not by backend.

```yaml
vault:
  name: <string>
  type: <vault type>
  config: <implementation-specific>
```

| Field | Meaning |
| :--- | :--- |
| `name` | How configuration refers to this vault. |
| `type` | Which implementation serves it. |
| `config` | Implementation-specific configuration. |

`config` is marshalled and unmarshalled by the provider rather than by the
default YAML codec, because its shape depends on the type. The consequence for
an implementer is that a new backend supplies its own configuration handling,
and the consequence for an operator is that configuration errors surface as that
provider's errors.

## Available Implementations

| Type | Backend |
| :--- | :--- |
| OpenBao vault | An OpenBao instance. |
| SQLite vault | A local SQLite database. |

Further backends are added by implementing the interface above and registering
the type with the provider resolver.

## Relationship to Other Mechanisms

A vault decides **where protected material rests**. It does not decide **how
material is protected** — that is the sealer, specified in
[ADD-202](sealer-interface-and-key-material-protection.md) — and it is not the
mechanism by which CMK reaches external systems, which is the plugin catalog in
[ADD-404](plugin-catalog.md). Conflating these three produced the single
"keystore interface" abstraction this document supersedes.

A vault is also distinct from the in-memory vault of
[ADD-303](secure-memory-and-zeroization.md), which holds recovered material
while in use rather than storing protected material.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Vault interface and request/response types | `krypton/internal/vault/vault.go` |
| Provider specification, type and configuration handling | `krypton/internal/vault/vaultprovider/provider.go` |
| OpenBao implementation | `krypton/internal/vault/openbaovault/` |
| SQLite implementation | `krypton/internal/vault/sqlitevault/` |

## References

- [ACD-401: Extension Points — Plugins, Vaults & Sealers](../acd/extension-points-plugins-vaults-and-sealers.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
- [ADD-303: Secure Memory & Zeroization](secure-memory-and-zeroization.md)
- [ADD-404: Plugin Catalog](plugin-catalog.md)
