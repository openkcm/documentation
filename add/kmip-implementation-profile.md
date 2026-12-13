---
id: ADD-301
title: KMIP Implementation Profile
type: Architecture Design Document
status: Active
date: 2026-11-16
supersedes: ADD-301 KMIP 1.4 Implementation Profile
implements: ACD-303
---

# ADD-301: KMIP Implementation Profile

## Scope

Exactly which KMIP operations and attributes Krypton serves, so that an
integrator can determine before writing code whether their client will work.

The concept is in [ACD-303](../acd/kmip-interface.md).

## Availability

KMIP is served by the Krypton root, and only when KMIP configuration is
present. With no such configuration, no listener is started.

Agents may also serve a KMIP listener, when one is present in the configuration
delivered to them at registration. The operation surface below is identical in
both places. No KMIP request is forwarded between components: a listener answers
from the span its own process holds.

## Supported Operations

| Operation | Supported |
| :--- | :--- |
| `Get` | **Yes** |
| `GetAttributes` | **Yes** |
| Everything else | **No** |

That is the complete list. `Create`, `Register`, `Locate`, `Destroy`, `Revoke`,
`Activate`, `Re-Key`, `Check`, `Query`, `DiscoverVersions`, `Encrypt`,
`Decrypt`, `Archive` and `Poll` are not served.

The practical consequence: this is a **read-only profile**. A client that
retrieves existing keys and inspects their attributes is supported. A client
that expects to create, destroy or rotate keys over KMIP, or to perform
cryptographic operations through it, is not — and should use the gRPC services
in [ADD-102](krypton-root-authority-services.md) and
[ADD-103](krypton-agent-services.md) instead.

A client that begins its session with `DiscoverVersions` or `Query`, as many
do, will not get past the handshake.

## Supported Attributes

`GetAttributes` serves four attributes:

| Attribute | Meaning |
| :--- | :--- |
| `State` | The key's lifecycle state. |
| `CryptographicAlgorithm` | The key's algorithm. |
| `CryptographicLength` | The key's length in bits. |
| `ObjectType` | The type of the stored object. |

An attribute outside this set is not served.

## Memory Handling

Key material served over KMIP is held in the in-memory protected vault until
the session's termination hook releases it, so material does not leave the
protected container for the ordinary heap during a KMIP exchange. See
[ADD-303](secure-memory-and-zeroization.md).

## Authentication

The KMIP server performs its own authentication, separate from the gRPC
services' transport credentials.

## Writing This Profile Down

A partial KMIP implementation that does not state its extent is worse than a
small one that does: the failure surfaces at the third operation a client
tries, typically in production. This document exists so that the extent is
checkable in advance, and should be updated in the same change as any operation
that is added.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Served operations and attributes | `krypton/internal/kmip/handler.go` |
| Server construction and lifecycle | `krypton/internal/kmip/server.go` |
| Authentication | `krypton/internal/kmip/auth.go` |
| Conditional startup | `krypton/cmd/root/main.go` |

## References

- [ACD-303: KMIP Interface](../acd/kmip-interface.md)
- [ADD-102: Krypton Root Authority Services](krypton-root-authority-services.md)
- [ADD-303: Secure Memory & Zeroization](secure-memory-and-zeroization.md)
- [OASIS KMIP](https://docs.oasis-open.org/kmip/)
