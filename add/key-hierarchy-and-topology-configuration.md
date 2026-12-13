---
id: ADD-201
title: Key Hierarchy & Topology Configuration Contract
type: Architecture Design Document
status: Active
version: 3.0
date: 2026-12-13
supersedes: ADD-201 Hierarchical Envelope Encryption
implements: ACD-301
verified-against: krypton @ 0.4.0
---

# ADD-201: Key Hierarchy & Topology Configuration Contract

## Document Control

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-11-16 | First specification. Replaced the L1→L4 wrapping-format document. |
| 2.0 | 2026-12-10 | Document control, numbered sections, failure modes. |
| 3.0 | 2026-12-13 | Full reference treatment: complete annotated configuration, every type and field, concrete type registries, selector labels, the certificate-CN binding, and the per-binding vault that earlier versions omitted. |

### Corrections in this version

Two errors in versions 1.0–2.0 are corrected here, both found by reading the
configuration types rather than the validation code:

1. **`KeyBinding` has four fields, not three.** Earlier versions documented
   `cryptor`, `sealer` and `parent_key_provider` and omitted **`vault`**, which
   is bound per key kind. A reader following the earlier table would have
   written a configuration with no storage backend for a bound kind.
2. **Type identifiers were given in abbreviated form.** The static-secret sealer
   is `aes256gcm-staticsecret`, not `staticsecret`. §6 lists every identifier
   verbatim.

## 1. Scope

The complete configuration contract for Krypton's key hierarchy and topology:
the schema an operator writes, every field in it, the rules applied at startup,
and the diagnostics emitted when it is rejected.

The architectural concept is in [ACD-301](../acd/key-hierarchy-and-roles.md).
This document is the specification an operator needs in order to write a
configuration file, and the reference a reviewer needs in order to assess one.

## 2. Configuration Anatomy

A Krypton deployment is configured by role. The root carries the whole model;
an agent carries almost nothing, because it is given the rest at registration.

```mermaid
flowchart TB
    subgraph ROOTCFG["root.config.yaml — the whole model"]
        R1["name · role · auth"]
        R2["segment — this process's own span"]
        R3["root_key — allowed_providers + vault"]
        R4["key_bindings — per kind in the root's span"]
        R5["hierarchy — the ordered chain"]
        R6["topology — every agent segment"]
        R7["connections · kmips · selector_labels"]
    end

    subgraph AGENTCFG["agent.config.yaml — bootstrap only"]
        A1["name · role · auth"]
        A2["krypton_root.address"]
    end

    AGENTCFG -->|"Register(name, instance)"| ROOTCFG
    ROOTCFG -->|"delivered AgentConfig"| DELIVERED["segment · key_bindings · hierarchy<br/>connections · identity · keep_alive · kmip"]
```

The asymmetry is the architecture made literal. An agent's own file names a
server and itself; its authority, its span, the chain it participates in and
the machinery for each key kind all arrive from the root. There is no local
file an operator can edit to widen what an agent may do.

### 2.1 Root configuration fields

| YAML key | Go type | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Yes | This process's name. |
| `role` | `Role` | Yes | `root`. |
| `auth` | `*RootAuthConfig` | No | Server authentication settings. |
| `segment` | `spec.HierarchySegment` | Yes | The span this root process operates on. |
| `selector_labels` | `spec.SelectorLabels` | No | Free-form key/value metadata for selection and placement. |
| `root_key` | `*spec.RootKeySpec` | Yes | Apex protection. See §5. |
| `key_bindings` | `map[string]spec.KeyBinding` | Yes | Machinery per key kind in the root's span. Keyed by kind. |
| `hierarchy` | `spec.KeyHierarchy` | Yes | The ordered chain. See §3. |
| `topology` | `spec.Topology` | Yes | Agent segments. See §4. |
| `connections` | `ConnectionConfigs` | Yes | Named addresses of participating components. |
| `kmips` | `KMIPs` | No | KMIP listeners. Absent means no KMIP is served. |

### 2.2 Agent bootstrap configuration fields

| YAML key | Go type | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Yes | The agent's name in the topology. See §4.2 on the certificate binding. |
| `role` | `Role` | Yes | `agent`. |
| `auth` | `*AgentAuthConfig` | No | Client authentication settings. |
| `krypton_root.address` | `Address` | Yes | Where to reach the root. |

### 2.3 Delivered agent configuration

Returned by `Register` and never written to disk by the operator:

| Field | Purpose |
| :--- | :--- |
| `name`, `role` | Confirmed identity. |
| `segment` | The span this agent may operate on. |
| `key_bindings` | Machinery per kind in that span. |
| `hierarchy` | The chain, so the agent can resolve parentage. |
| `connections` | Named addresses it may reach. |
| `identity` | Identity configuration. |
| `selector_labels` | Metadata. |
| `keep_alive` | Heartbeat configuration. |
| `kmip` | Optional KMIP listener. **Agents can serve KMIP** — see §7. |

## 3. Hierarchy Schema

```yaml
hierarchy:
  name: production-hierarchy
  key_specs:
    - kind: K0
      role: root
      algorithm: AES256
      labels_spec:
        allow_user_labels: true
    - kind: K1
      role: kek
      algorithm: AES256
      labels_spec:
        allow_user_labels: true
    - kind: K2
      role: tek
      algorithm: AES256
      labels_spec:
        allow_user_labels: true
    - kind: K3
      role: dek
      algorithm: AES256
      labels_spec:
        allow_user_labels: true
```

### 3.1 `KeyHierarchy`

| YAML key | Go type | Notes |
| :--- | :--- | :--- |
| `name` | `string` | Must be non-empty. |
| `key_specs` | `[]KeySpec` | Ordered. Must be non-empty. List order defines parentage: each entry's parent is the entry before it. |

### 3.2 `KeySpec`

| YAML key | Go type | Notes |
| :--- | :--- | :--- |
| `kind` | `model.KeyKind` | Arbitrary, unique within the hierarchy. Carries no semantics; `role` does. Used as the map key in `key_bindings`. |
| `role` | `KeyRole` | One of `root`, `kek`, `tek`, `dek`. |
| `algorithm` | `cryptor.KeyAlgorithm` | `AES256` is the only accepted value. |
| `labels_spec` | `LabelsSpec` | The label contract for keys of this kind. See §3.4. |

### 3.3 Role-derived usage

Usage is derived from `role`, never configured:

| Role | Usage mask | May wrap keys | May encrypt data |
| :--- | :--- | :--- | :--- |
| `root` | Wrap, Unwrap | Yes | No |
| `kek` | Wrap, Unwrap | Yes | No |
| `tek` | Wrap, Unwrap | Yes | No |
| `dek` | Encrypt, Decrypt | No | Yes |
| unrecognised | None | No | No |

An unrecognised role yields *no* usage rather than a default. A typo in a role
name therefore produces a key that can do nothing, which fails loudly, rather
than one that silently inherits wrapping rights.

### 3.4 `LabelsSpec` and `LabelRequirement`

| Type | YAML key | Go type | Notes |
| :--- | :--- | :--- | :--- |
| `LabelsSpec` | `requirements` | `map[string]LabelRequirement` | Per-label rules, keyed by label name. |
| `LabelsSpec` | `allow_user_labels` | `bool` | Whether labels beyond the requirements may be set. |
| `LabelRequirement` | `is_required` | `bool` | If true, the label must be present. |
| `LabelRequirement` | `validator` | `*LabelValidator` | Optional value validator. |

`allow_user_labels: false` with an empty `requirements` map is a closed label
set: keys of that kind carry no labels at all. This is the configuration to
choose where labels might otherwise accumulate data that should not sit beside
key metadata.

### 3.5 Hierarchy validation rules

Applied by `KeyHierarchy.Validate()`:

| # | Rule |
| :--- | :--- |
| 1 | `name` is non-empty. |
| 2 | `key_specs` is non-empty. |
| 3 | The first entry has role `root`. |
| 4 | Exactly one entry has role `root`. |
| 5 | Where more than one entry exists, the last has role `dek`. |
| 6 | Every entry that is neither first nor last has role `kek` or `tek`. |
| 7 | All `kind` values are unique. |
| 8 | Every `algorithm` is `AES256`. |

A single-entry hierarchy whose one key has role `root` is valid; rule 5 applies
only when more than one entry exists.

### 3.6 Lookup helpers

`KeyHierarchy` exposes `FindKeySpec`, `FindParentKeySpec`, `IndexOf`,
`KindsBetween(start, end)` and `SegmentContains(segment, kind)`.
`KindsBetween` returns the inclusive span between two kinds and is the basis of
every segment range check in §4.

## 4. Topology Schema

```yaml
topology:
  segments:
    - name: agent-k1
      segment:
        start_kind: K2
        end_kind: K3
      key_bindings:
        K2:
          sealer:
            name: tek-sealer
            type: aes256gcm-staticsecret
            config:
              secret:
                type: envvar
                config:
                  name: KRYPTON_TEK_KEY
          crypto:
            name: tek-crypto
            type: aes256gcm
          vault:
            name: agent-vault
            type: unsafe-sqlite-memory
          parent_key_provider:
            agent_name: root
        K3:
          crypto:
            name: dek-crypto
            type: aes256gcm
          vault:
            name: agent-dek-vault
            type: unsafe-sqlite-memory
      selector_labels:
        cloud: aws
```

### 4.1 `Topology` and `TopologySegment`

| Type | YAML key | Go type | Notes |
| :--- | :--- | :--- | :--- |
| `Topology` | `segments` | `[]TopologySegment` | Zero to N agent segments. A topology with no segments is a single-process deployment. |
| `TopologySegment` | `name` | `string` | The agent's name. **Must match the certificate common name.** |
| `TopologySegment` | `segment` | `HierarchySegment` | The kinds this agent manages. |
| `TopologySegment` | `key_bindings` | `map[string]KeyBinding` | Machinery per kind, keyed by kind name. |
| `TopologySegment` | `selector_labels` | `SelectorLabels` | Metadata for this segment. |

### 4.2 Segment name and certificate identity

`TopologySegment.Name` is documented in the source as "Agent name (must match
cert CN)". This is a security-relevant coupling and deserves stating plainly:

**The topology entry that grants an agent its span is bound to the identity the
agent presents on the wire.** An agent cannot obtain another agent's
configuration by claiming its name, because the name it may claim is fixed by
the certificate it holds. Without this, `Register(agent_name, instance_id)`
would be an unauthenticated request for arbitrary authority — the agent name is
simply a string in the request.

Operationally this means issuing a certificate is part of adding an agent, and
a certificate CN is not a free-form label.

### 4.3 `HierarchySegment`

| YAML key | Go type | Notes |
| :--- | :--- | :--- |
| `start_kind` | `string` | First kind in the span. |
| `end_kind` | `string` | Last kind in the span, **inclusive**. |

### 4.4 `KeyBinding`

Four fields. Earlier versions of this document listed three.

| YAML key | Go type | Purpose | Required where |
| :--- | :--- | :--- | :--- |
| `crypto` | `*cryptorprovider.Spec` | Performs the cryptographic operation for this kind. | Every bound kind, in both root and agent segments. The root key itself is exempt. |
| `sealer` | `*sealerprovider.Spec` | Seals and unseals this key's material against an external provider. | Mandatory on an agent segment's starting `tek`. |
| `vault` | `*vaultprovider.Spec` | Storage backend for this kind. | Wherever material for the kind is stored. |
| `parent_key_provider` | `*ParentKeyProviderRef` | Names the segment that owns this key's parent. | Mandatory on an agent segment's starting `tek`. |

`KeyBinding.HasRemoteParent()` reports whether the binding delegates parent key
operations to a remote component — true when `parent_key_provider` is present
with a non-empty `agent_name`.

### 4.5 `ParentKeyProviderRef`

| YAML key | Go type | Notes |
| :--- | :--- | :--- |
| `agent_name` | `string` | Must resolve to the literal `root` or to a declared segment name. |

### 4.6 Binding coverage

Bindings must cover a segment's inclusive range **exactly**. A kind inside the
range with no binding and a binding for a kind outside the range are both
startup failures. In the root segment only, a key with role `root` may have no
binding.

Exact coverage is deliberate. A permissive rule — ignore extra bindings, default
the missing ones — would let a configuration drift from the hierarchy silently,
and the first symptom would be a key operation failing in production rather
than a file failing review.

## 5. Root Key Specification

```yaml
root_key:
  allowed_providers:
    - providertest        # test-only; never in production
    - awskms
  vault:
    name: credentials-vault
    type: unsafe-sqlite-memory
```

| YAML key | Go type | Notes |
| :--- | :--- | :--- |
| `allowed_providers` | `[]sealer.Type` | The sealer types permitted to protect the apex. Must be non-empty. |
| `vault` | `vaultprovider.Spec` | Where the apex's protected form is held. |

The allow-list is the control. Note that `providertest` appearing in a shipped
example is exactly the kind of value that survives a copy-paste into production;
the example carries a warning comment for that reason, and a configuration
review should treat its presence as a finding.

## 6. Type Registries

Concrete identifiers, verbatim. A value outside these sets is rejected during
configuration deserialisation.

### 6.1 Sealer types

| Identifier | Implementation | Production use |
| :--- | :--- | :--- |
| `aes256gcm-staticsecret` | Protection against a configured secret. | Where the trust boundary is the secret and whatever supplies it. |
| `awskms` | AWS Key Management Service. | Yes — see [ADD-202](sealer-interface-and-key-material-protection.md) §5.1. |
| `providertest` | Test double. | **No.** |

### 6.2 Cryptor types

| Identifier | Notes |
| :--- | :--- |
| `aes256gcm` | The only cryptor implementation. |

### 6.3 Vault types

| Identifier | Backend | Production use |
| :--- | :--- | :--- |
| `openbao` | OpenBao. | Yes. |
| `unsafe-sqlite` | Local SQLite file. | **No** — the identifier says so. |
| `unsafe-sqlite-memory` | In-process SQLite. | **No** — the identifier says so. |

Naming two of the three backends `unsafe-*` is a deliberate design choice: the
warning travels with the configuration, survives copy-paste, and shows up in
review diffs. Treat either as a development-only backend regardless of what a
surrounding document says.

### 6.4 Provider specification shape

All three provider kinds share a shape:

| YAML key | Go type | Notes |
| :--- | :--- | :--- |
| `name` | `string` | How configuration refers to this provider instance. |
| `type` | `sealer.Type` / `cryptor.Type` / `vault.Type` | Which implementation. |
| `config` | implementation-specific | Marshalled by the provider, not the default YAML codec. |
| `auth` | implementation-specific | Sealer specifications only. |

Because `config` and `auth` are handled by the provider rather than the generic
codec, a malformed provider configuration surfaces as that provider's error,
naming the field it could not read.

### 6.5 Secret sources

A `aes256gcm-staticsecret` sealer obtains its secret from a nested source:

```yaml
config:
  secret:
    type: envvar
    config:
      name: KRYPTON_TEK_KEY
```

The indirection matters: the secret's *location* is configuration, while the
secret itself is not in the file. A configuration can be committed and reviewed
without committing key material.

## 7. KMIP Listeners

KMIP is optional and configured per process:

| Process | Field | Effect |
| :--- | :--- | :--- |
| Root | `kmips` | Zero or more listeners. |
| Agent | `kmip` (delivered) | A listener on the agent, serving unwrapped data keys to local clients over mTLS. |

**Both the root and agents can serve KMIP.** Earlier versions of this document
and of [ACD-303](../acd/kmip-interface.md) stated that agents serve none; that
was wrong. The operation surface is the same in both places and remains two
read operations — see [ADD-301](kmip-implementation-profile.md).

An agent-side listener is the configuration that puts a KMIP endpoint next to a
workload, which is the deployment shape the architecture exists to support.

## 8. Startup Diagnostics

Every rule below is enforced before the process serves traffic. Error
identifiers are the exported sentinels in
`krypton/internal/spec/hierarchy_validation.go`; the message column is what
appears in the startup failure.

### 8.1 Any segment

| Error identifier | Message |
| :--- | :--- |
| `ErrSegmentStartKindNotInHierarchy` | segment start kind not found in hierarchy |
| `ErrSegmentEndKindNotInHierarchy` | segment end kind not found in hierarchy |
| `ErrSegmentStartAfterEnd` | segment start kind must not come after end kind in hierarchy |
| `ErrSegmentBindingsMissing` | key binding missing for key kind in segment range |
| `ErrSegmentBindingsExtra` | key binding found for key kind outside segment range |
| `ErrBindingMissingCryptor` | key binding must have a cryptor |

### 8.2 Root segment

| Error identifier | Message |
| :--- | :--- |
| `ErrRootSegmentStartNotFirst` | root segment must start at hierarchy's first key |
| `ErrRootSegmentEndIsTek` | root segment end kind must not have role tek |

### 8.3 Agent segment

| Error identifier | Message |
| :--- | :--- |
| `ErrAgentSegmentStartNotTek` | agent segment must start with a tek role key |
| `ErrAgentSegmentContainsRoot` | agent segment must not contain the root role key |
| `ErrAgentSegmentEndIsRoot` | agent segment end kind must not have role root |
| `ErrAgentSegmentEndIsTek` | agent segment end kind must not have role tek unless single-key segment |
| `ErrAgentSegmentStartMissingParentKeyProvider` | agent segment tek start key must have a parent key provider |
| `ErrTekBindingMissingSealer` | tek key binding must have a sealer |

The end-kind role checks are skipped where `start_kind` equals `end_kind`,
which is how a single-key `tek` segment is permitted.

### 8.4 Topology

| Error identifier | Message |
| :--- | :--- |
| `ErrTopologyDuplicateSegmentName` | duplicate topology segment name |
| `ErrParentKeyProviderNotResolvable` | parent key provider agent name does not resolve to root or any topology segment |
| `ErrParentKeyProviderKeyNotInParentSegment` | parent key provider's segment does not contain the parent key kind |

Segment-scoped failures are wrapped with the segment name and index; parent
provider failures are wrapped with `root bindings` or the owning segment name.

### 8.5 Parent provider resolution

For each binding declaring a `parent_key_provider`:

1. `agent_name` must resolve to the literal `root` or to a declared segment
   name. The root segment is registered under the name `root`.
2. The parent kind is the hierarchy entry immediately preceding the bound kind.
   A bound kind at index 0 has no parent and the check is skipped.
3. The parent kind's index must fall within the named provider's inclusive
   segment range.

Step 3 is what prevents an agent from naming a provider that does not in fact
hold its parent — a configuration that would pass a name-existence check and
fail at the first unwrap.

## 9. Worked Example: Reading the Shipped Configuration

Taking the example in §2 and §4 together, the deployment is:

| Element | Value | Consequence |
| :--- | :--- | :--- |
| Chain | `K0(root) → K1(kek) → K2(tek) → K3(dek)` | Four positions; delegation possible at `K2`. |
| Root segment | `K0 → K1` | The root holds the apex and the KEK. Ends at a `kek`, satisfying `ErrRootSegmentEndIsTek`. |
| Agent `agent-k1` | `K2 → K3` | Begins at the `tek`, ends at the `dek`. Does not contain `K0`. |
| `K2` binding | sealer + crypto + vault + parent provider `root` | Satisfies the two mandatory agent-start rules. |
| `K3` binding | crypto + vault | No sealer needed: its parent `K2` is held by the same component. |
| Apex protection | `allowed_providers: [providertest, awskms]`, vault `unsafe-sqlite-memory` | Would not pass a production review: a test sealer and an unsafe vault. |

The last row is the point of reading a configuration this way. Every structural
rule passes; the deployment would start. What makes it unsuitable for
production is the *choice of providers*, which no validation rule can judge.

## 10. Failure Modes

| Condition | Detected | Behaviour |
| :--- | :--- | :--- |
| Structural error in hierarchy or topology | Startup | Process refuses to start, naming the rule. |
| Unknown provider type | Configuration load | Rejected by deserialisation. |
| Malformed provider config or auth | Configuration load | Rejected by that provider's own validation. |
| Agent name not matching certificate CN | Connection | The agent cannot obtain the configuration for that name. |
| Secret source unavailable (e.g. missing environment variable) | Startup or first use, per provider | Sealer construction fails. |
| Test or unsafe provider in a production deployment | **Not detected** | Starts normally. This is a review responsibility, not a validation one. |

The last row is the significant one. The validation surface checks that a
configuration is *coherent*, not that it is *appropriate*. Nothing refuses to
start because the apex is protected by a test sealer.

## 11. Source of Truth

| Subject | File |
| :--- | :--- |
| Root and agent configuration structures | `krypton/internal/config/root.go`, `agent.go` |
| Connection and address configuration | `krypton/internal/config/connection.go`, `address.go` |
| KMIP configuration | `krypton/internal/config/kmip.go` |
| Authentication and TLS configuration | `krypton/internal/config/auth.go`, `tls.go` |
| Hierarchy, key specs, roles, usage | `krypton/internal/spec/keyhierarchy.go`, `keyspec.go`, `keyusage.go` |
| Labels | `krypton/internal/spec/labelsspec.go`, `labelrequirement.go`, `labelvalidator.go` |
| Topology, segments, bindings, selector labels | `krypton/internal/spec/topology.go` |
| Root key specification | `krypton/internal/spec/rootkey.go` |
| Segment and topology validation, error sentinels | `krypton/internal/spec/hierarchy_validation.go` |
| Provider specifications | `krypton/internal/sealer/sealerprovider/`, `internal/cryptor/cryptorprovider/`, `internal/vault/vaultprovider/` |
| Shipped examples | `krypton/examples/root.config.yaml`, `agent.config.yaml` |

## 12. References

- [ACD-301: Key Hierarchy, Roles & Topology](../acd/key-hierarchy-and-roles.md)
- [ACD-303: KMIP Interface](../acd/kmip-interface.md)
- [ADD-102: Krypton Root Authority Services](krypton-root-authority-services.md)
- [ADD-103: Krypton Agent Services](krypton-agent-services.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
- [ADD-301: KMIP Implementation Profile](kmip-implementation-profile.md)
- [ADD-403: Vault Providers](vault-providers.md)
