---
id: ADD-202
title: Sealer Interface & Key Material Protection
type: Architecture Design Document
status: Active
version: 2.0
date: 2026-12-10
supersedes: ADD-202 MasterKey Unsealing State Machine
implements: ACD-302
verified-against: krypton @ 0.4.0
---

# ADD-202: Sealer Interface & Key Material Protection

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | First specification. Replaced the Shamir-based unsealing state machine, which was never implemented. |
| 2.0 | 2026-12-10 | Added the `awskms` sealer and its configuration contract; added the reseal operation; added the provider test sealer; expanded failure modes. |

## 1. Scope

The interface through which key material is protected against something outside
Krypton, the contract a sealer implementation must satisfy, and the operations
defined over sealed material.

The architectural concept is in
[ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md). Memory handling is
in [ADD-303](secure-memory-and-zeroization.md).

## 2. The Sealing Interface

A sealer performs two operations, both scoped to a single key version.

```mermaid
flowchart LR
    CALLER["Calling component<br/>(root or agent)"]
    IFACE{{"Sealer interface<br/>Seal · Unseal"}}
    SS["staticsecret<br/>configured secret"]
    AWS["awskms<br/>AWS KMS"]
    SP["sealerprovider<br/>remote component"]

    CALLER -->|"SealRequest / UnsealRequest"| IFACE
    IFACE --> SS
    IFACE --> AWS
    IFACE --> SP

    style IFACE stroke-width:2px
```

The calling component does not know which implementation is bound. That is what
allows a protection boundary to move between deployments without code changing
on either side of it.

### 2.1 Operation contract

| Operation | Input | Output |
| :--- | :--- | :--- |
| `Seal` | Plaintext material, key version identity, authenticated data, metadata | Ciphertext |
| `Unseal` | Ciphertext, key version identity, authenticated data, metadata | Plaintext material |

### 2.2 Request fields

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `TenantID` | `string` | Owning tenant of the key being protected. |
| `KeyID` | `string` | The key being protected. |
| `KeyVersion` | `int` | Which version's material this is. |
| `Plaintext` / `Ciphertext` | `*securemem.Data` | The material, in protected memory. |
| `AAD` | `[]byte` | Authenticated additional data. See §3. |
| `Metadata` | `map[string]string` | Implementation-specific data, such as a provider-side key reference. |

Material crosses this interface in a protected memory container rather than an
ordinary byte slice, so an implementation cannot incidentally copy it into
unmanaged memory. Responses carry the same container type.

## 3. Authenticated Data

The authenticated data for a key version is the composite of its identity:

```
<tenant_id>:<key_id>:<version>:<revision>
```

Because revision participates, a sealed value is bound to one particular
protection of one particular material and cannot be substituted for another
revision of the same key. The value is derived from the key version record
rather than supplied by callers, so a caller cannot weaken the binding by
omitting part of it.

## 4. Implementation Contract

A sealer implementation is selected by a type identifier used during
configuration deserialisation. An unrecognised identifier is rejected with a
distinct error rather than falling back to a default.

Implementations supply two validation surfaces, invoked during configuration
loading rather than at first use:

| Surface | Validates |
| :--- | :--- |
| Sealer configuration | Implementation-specific configuration fields. |
| Sealer authentication | Implementation-specific credentials. |

Validating at load time rather than at first use is what turns a credential
mistake into a startup failure instead of a failed key operation under load.

### 4.1 Provider key metadata

Where an implementation must record a provider-side key reference against a
sealed value, it does so under a reserved metadata key derived from its own type
identifier, within Krypton's reserved label namespace. This keeps
provider-specific references namespaced per implementation and distinguishable
from operator-supplied labels.

## 5. Available Implementations

| Type identifier | Protection | Intended use |
| :--- | :--- | :--- |
| `staticsecret` | A secret supplied by configuration. No external round trip at the point of use. | Deployments whose trust boundary is the configured secret and whatever supplies it. |
| `awskms` | AWS Key Management Service. See §5.1. | Deployments anchoring protection in a customer-controlled AWS account. |
| `sealerprovider` | Delegated to another component across the network, behind the same interface. | Any position whose protecting parent is held elsewhere — in particular the key beginning an agent's span. |
| `providertest` | A test double. | Integration testing only. Not for deployment. |

Threshold or split-knowledge reconstruction of a sealing secret is not among
them. Documents describing an (M,N) reconstruction protocol as the production
default describe a mechanism that is not present; see
[ADR-202](../adr/masterkey-reconstruction-via-shamir-secret-sharing.md).

### 5.1 AWS KMS sealer configuration

```yaml
type: awskms
config:
  region: <aws region>
  kms_endpoint: <optional override>
  sts_endpoint: <optional override>
auth:
  role_arn: <role to assume>
  external_id: <external id>
  static:                      # alternative to role assumption
    access_key_id: <id>
    secret_access_key: <secret>
```

| Field | Notes |
| :--- | :--- |
| `region` | The AWS region of the KMS key. |
| `kms_endpoint`, `sts_endpoint` | Optional endpoint overrides. Present so that a deployment can target a private endpoint or an emulator without code changes. |
| `role_arn` + `external_id` | Role assumption with an external identifier — the standard cross-account pattern, and the form to prefer. The external identifier is what prevents the confused-deputy problem when a role is assumable by a shared principal. |
| `static` | Long-lived credentials. Accepted, but it places a durable secret in configuration where role assumption would not. |

The two authentication forms are not equivalent in security terms, and the
choice is a deployment decision worth recording.

## 6. Resealing

Beyond `Seal` and `Unseal`, the key processing layer defines a **reseal**
operation: moving protected material from one key version to another.

A reseal request names the old and the new key version. A request whose two
versions do not form a valid transition is rejected before any material is
touched, with a distinct error.

This is the operation behind re-protection after a parent rotation. Its
orchestration — ordering, dispatch and resumability — is in
[ADD-203](key-version-revision-and-rewrap.md); this document covers only the
protection primitive it is built from.

## 7. Where Sealing Is Required

Sealing is bound per chain position, not applied globally.

| Position | Sealer required |
| :--- | :--- |
| The key beginning an agent's span | **Yes.** Its material is held by a component that does not hold its parent. |
| Any other position whose parent is local | No. |
| The chain apex | Protected through its own specification, which names a vault and an allow-list of permitted types. See [ADD-102](krypton-root-authority-services.md) §3. |

The binding rules and their startup diagnostics are in
[ADD-201](key-hierarchy-and-topology-configuration.md).

## 8. Failure Modes

| Condition | Behaviour | Where it surfaces |
| :--- | :--- | :--- |
| Unrecognised sealer type in configuration | Rejected with an unknown-type error. | Configuration load. |
| Invalid implementation configuration or credentials | Rejected by the implementation's validation surface. | Configuration load, not first use. |
| Authenticated data mismatch on unseal | Authentication fails; no plaintext is produced. | The unseal call. |
| Invalid reseal transition | Rejected before material is touched. | The reseal call. |
| External provider unreachable | The operation fails. Material protected by another permitted provider remains recoverable through it — see [ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md). | The seal or unseal call. |

An authentication failure on unseal is indistinguishable, to a caller, from
material that was never valid. This is deliberate: a distinguishable error would
let a caller probe which part of the composite identity was wrong.

## 9. Source of Truth

| Subject | File |
| :--- | :--- |
| Sealer interface, request and response types, type identifier, validation interfaces, reserved provider metadata key | `krypton/internal/sealer/sealer.go` |
| `staticsecret` implementation | `krypton/internal/sealer/staticsecret/` |
| `awskms` implementation, configuration and authentication | `krypton/internal/sealer/awskms/awskms.go`, `client.go` |
| `sealerprovider` implementation | `krypton/internal/sealer/sealerprovider/provider.go` |
| Test provider | `krypton/internal/sealer/providertest/` |
| Reseal request and validation | `krypton/internal/keyprocessor/manager.go` |
| Remote delegation over gRPC | `krypton/internal/keyprocessor/remotemanager.go` |
| Authenticated data derivation | `krypton/pkg/model/keyversion.go` |
| Protected memory container | `krypton/internal/securemem/` |

## 10. References

- [ACD-302: Root of Trust & Apex Protection](../acd/root-of-trust-and-masterkey-bootstrap.md)
- [ADD-102: Krypton Root Authority Services](krypton-root-authority-services.md)
- [ADD-201: Key Hierarchy & Topology Configuration Contract](key-hierarchy-and-topology-configuration.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](key-version-revision-and-rewrap.md)
- [ADD-303: Secure Memory & Zeroization](secure-memory-and-zeroization.md)
