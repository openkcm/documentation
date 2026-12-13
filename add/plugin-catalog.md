---
id: ADD-404
title: Plugin Catalog
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-404 Universal Plugin Framework
implements: ACD-401
---

# ADD-404: Plugin Catalog

## Scope

How CMK's plugin system is organised, which families exist, and what a default
deployment actually does at those boundaries.

The concept is in
[ACD-401](../acd/extension-points-plugins-vaults-and-sealers.md).

## The Catalog

Plugins register into a catalog provided by the shared plugin SDK. Built-in
implementations register through a single entry point invoked at startup;
external implementations are supplied by configuration.

A family is a contract. An implementation satisfies one family and is selected
per deployment.

## The Six Families

| Family | Concern |
| :--- | :--- |
| `identity-management` | Provisioning and reconciling identities. |
| `key-management` | External key management operations. |
| `keystore-management` | External keystore administration. |
| `certificate-issuer` | Issuing certificates. |
| `notification` | Emitting governance events outward. |
| `system-information` | Reporting system and capability information. |

Key management and keystore management are distinct families, not one: managing
keys held by an external system and administering the system itself are
different contracts with different implementations.

## Built-in Implementations

| Family | Built-ins |
| :--- | :--- |
| `identity-management` | no-op, **SCIM** |
| `key-management` | no-op |
| `keystore-management` | no-op |
| `certificate-issuer` | no-op |
| `notification` | no-op |
| `system-information` | no-op |

**Every family ships a no-op built-in, and SCIM is the only non-trivial one.**

This is the operationally significant fact about the plugin system, and it has a
direct consequence: a deployment that configures no external implementation
makes and records governance decisions while propagating nothing outward. No
identity is provisioned, no notification is delivered, no certificate is issued.

The default is defensible — a platform that silently does nothing is safer than
one that silently does something unintended — but it means "the family exists"
and "the integration works" are separate questions. An operator should verify
the second.

## Implementing a Plugin

An implementation satisfies its family's contract and registers with the
catalog. Registration is by family, so the catalog knows which contract an
implementation serves without the core having to be changed to accommodate it.

## Relationship to Other Mechanisms

The catalog is how **CMK reaches external systems**. It is not how Krypton
stores protected material ([ADD-403](vault-providers.md)) and not how Krypton
protects it ([ADD-202](sealer-interface-and-key-material-protection.md)). Only
the last of those is constrained by an allow-list, because only it carries
cryptographic weight.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Built-in registration and the full family list | `cmk/internal/plugins/builtin.go` |
| Family implementations | `cmk/internal/plugins/<family>/` |
| Catalog and registry contract | `openkcm/plugin-sdk`, package `catalog` |
| Plugin registry wiring | `cmk/internal/pluginregistry/` |

## References

- [ACD-401: Extension Points — Plugins, Vaults & Sealers](../acd/extension-points-plugins-vaults-and-sealers.md)
- [ADD-101: CMK Control Plane & Registry](cmk-control-plane-and-registry.md)
- [ADD-403: Vault Providers](vault-providers.md)
