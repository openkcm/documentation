---
id: ACD-403
title: Application Integration Patterns & SDKs
type: Architecture Concept Design
status: Draft
date: 2026-11-16
---

# ACD-403: Application Integration Patterns & SDKs

> **Status: Draft.** This document is a placeholder. It records what the
> document is for and which interfaces already exist, so that a reader arriving
> here is directed to current material rather than left at a dead end. It does
> not yet describe integration patterns, because those have not been settled.

## Purpose

This document will describe how an application integrates with OpenKCM: which
interface to use for which purpose, how key material is requested and used at
the application boundary, and what an integrator is responsible for.

## What exists today

Until this document is written, the interfaces themselves are the reference:

| Interface | Served by | Covered in |
| :--- | :--- | :--- |
| gRPC administrative services — tenants, keys, root key providers, actions | Krypton root | [ACD-202](krypton-root-authority.md) |
| gRPC key services — keys, key versions, tenants, sealing | Krypton agent | [ACD-203](krypton-agent.md) |
| KMIP read operations, when configured | Krypton root | [ACD-303](kmip-interface.md) |
| Governance APIs | CMK | [ACD-101](cmk-governance-control-plane.md) |

Client libraries are maintained outside this repository, in the `api-sdk` and
`common-sdk` repositories. Their contents are not described here; this document
should not duplicate material that belongs with the code it describes.

## What this document needs to cover

- Which interface an application should use, and why — in particular when a
  workload should talk to an agent rather than the root.
- How an application obtains and uses a data key, and what it must not do with
  one.
- What an integrator must handle: a key version superseded by re-protection, an
  operation that is asynchronous, a proposal awaiting approval.
- Which behaviours are the application's responsibility rather than the
  platform's — re-encryption of data under a new key being the principal one
  (see [ACD-304](key-rotation-strategies-and-lifecycle-management.md)).

## References

- [ACD-202: Krypton Root Authority](krypton-root-authority.md)
- [ACD-203: Krypton Agent](krypton-agent.md)
- [ACD-303: KMIP Interface](kmip-interface.md)
- [ACD-304: Key Rotation & Lifecycle Management](key-rotation-strategies-and-lifecycle-management.md)
