# OpenKCM Architecture Design Record (ADR) Index

Architecture Design Records capture **decisions**: the context in which a choice
was made, the choice itself, and what followed. A record is never rewritten to
match what was later built. When a decision no longer holds it is marked
**Superseded** and points at what replaced it; when it holds but its details
have moved on it is marked **Amended**.

Concepts live in [`acd/`](../acd/README.md); specifications live in
[`add/`](../add/README.md).

## Status of this corpus

On 2026-11-16 every record was checked against the `krypton`, `cmk`,
`registry`, `orbital` and `extauthz` repositories. Each now carries YAML front
matter with its status and, where applicable, a banner stating what changed and
why. Nine records were superseded because the mechanism they decided on was
never built or was built differently; six were amended; two new records were
written for decisions that had been implemented but never recorded.

| Status | Meaning |
| :--- | :--- |
| **Active** | The decision holds and matches the implementation. |
| **Amended** | The decision holds; details have changed. The banner says which. |
| **Superseded** | The decision no longer describes the system. Retained as history. |
| **Proposed** | A decision that needs taking. States the problem, the options and a recommendation; nothing has been decided. |

---

## I. Strategy & Governance

* [**ADR-101: Separation of Governance and Execution**](separation-of-governance-cmk-and-execution-crypto.md) — **Active**
  * CMK holds policy and intent; Krypton performs cryptographic operations. Implemented as separate services with separate persistence.
* [**ADR-102: Tiered Envelope Encryption (L1–L4)**](tiered-envelope-encryption-model.md) — **Amended**
  * Envelope encryption holds; the fixed four tiers do not. Superseded in substance by ADR-105.
* [**ADR-103: Multi-Tenant Isolation & Pluggable Storage**](multi-tenant-cryptographic-isolation-standard.md) — **Amended**
  * Tenant isolation holds. CMK separates governance data by schema; Krypton separates key data in the application and in key identity. No row-level security exists.
* [**ADR-105: Declared Key Chain & Topology**](declared-key-chain-and-topology.md) — **Active**
  * Chain depth, roles and the assignment of spans to components are declared configuration, validated at startup.

## II. Root of Trust

* [**ADR-201: MasterKey Immutability & Volatile Memory**](masterkey-definition-and-immutability-standard.md) — **Amended**
  * Both decisions hold: the apex key's material is never rotated, and unsealed material lives only in protected memory. There is one apex key, not three.
* [**ADR-202: MasterKey Reconstruction via Shamir Secret Sharing**](masterkey-reconstruction-via-shamir-secret-sharing.md) — **Superseded**
  * No threshold-sharing scheme is implemented. Carries a compliance note, because this record was cited in support of dual-control obligations.
* [**ADR-203: Cloud-Native Auto-Unseal (Seal Wrapping)**](cloud-native-auto-unseal-seal-wrapper.md) — **Amended**
  * Automatic recovery from an external provider holds. It is not one mode among several, and permitted providers are an allow-list.
* [**ADR-204: MasterKey Storage and Shard Encryption Policy**](masterkey-storage-and-shard-encryption-policy.md) — **Superseded**
  * Shards do not exist, because the scheme they belong to was not built.

## III. Internal Key Logic & Rotation

* [**ADR-301: The IVK (Internal Versioned Key) Architecture**](ivk-architecture.md) — **Superseded**
  * No Internal Versioned Key exists. Replaced by ADR-305.
* [**ADR-302: IVK Mapping Logic to L2 Tenant Keys**](ivk-mapping-logic-to-l2-tenant-keys.md) — **Superseded**
* [**ADR-303: IVK Rotation Triggers & Grace Period Management**](ivk-rotation-triggers-and-grace-period-management.md) — **Superseded**
* [**ADR-304: IVK Metadata Persistence & Cache-Policy**](ivk-metadata-persistence-and-cache-policy.md) — **Superseded**
* [**ADR-305: Version & Revision as Separate Dimensions**](version-and-revision-separation.md) — **Active**
  * Version says which material; revision says which wrapping of it. This performs the role the IVK was proposed for.

## IV. Extension & Providers

* [**ADR-501: Pluggable KMS Provider Interface**](pluggable-kms-provider-interface.md) — **Amended**
  * Abstracting external providers holds; it was implemented as three separate extension points, only one of which is allow-listed.

## V. Component Model

* [**ADR-601: Crypto (Krypton) Central Orchestration and KEK Lifecycle**](crypto-core-central-orchestration-and-kek-lifecycle.md) — **Superseded**
  * The Core/Gateway model does not exist; Krypton is a root authority plus agents.
* [**ADR-602: Crypto (Krypton) Gateway Workload Orchestration and DEK Lifecycle**](crypto-edge-workload-orchestration-and-dek-lifecycle.md) — **Superseded**
  * There is no Gateway component.
* [**ADR-603: KMIP Functional Split between Core and Gateway**](kmip-functional-split-between-core-and-edge.md) — **Superseded**
  * Only one component serves KMIP, and the implemented surface is two read operations.
* [**ADR-604: Sub-Millisecond Latency KPIs and Measurement**](sub-millisecond-latency-kpis-and-measurement.md) — **Superseded**
  * Targets were set against a component that does not exist, with no measurement apparatus found.

## VI. Observability

* [**ADR-904: Krypton Observability Instrumentation**](krypton-observability-instrumentation.md) — **Proposed**
  * Krypton has no metrics instrumentation, while CMK and the perimeter service do. Sets out the options and recommends adopting OpenTelemetry, with an initial metric set and a constraint against tenant and key identifiers appearing in labels or span attributes.

---

## Records never written

Earlier revisions of this index listed records that were never written. They are
kept here as a record of intent, without links, so that nobody follows a link to
a file that has never existed:

**Security & identity** — ADR-401 mandatory mTLS for service traffic; ADR-402
identity-bound key authorization; ADR-403 zero-knowledge storage for key
metadata; ADR-404 four-eyes enforcement via quorum authorization; ADR-405 secure
bootstrapping and secret injection.

**CMK layer** — ADR-502 external key reference storage and metadata schema;
ADR-503 revocation and cryptographic erasure mechanics; ADR-504 BYOK and HYOK
onboarding workflows.

**Protocols** — ADR-701 KMIP adoption and extensions; ADR-702 JWT versus
certificate identity.

**Resilience** — ADR-801 Orbital eventual consistency model; ADR-802 idempotent
task execution and retry backoff; ADR-803 multi-region state reconciliation;
ADR-804 disaster recovery and cold start.

**Observability** — ADR-901 end-to-end cryptographic audit logging; ADR-902
correlation identifier standard; ADR-903 real-time alerting on key revocation.

Several of these describe mechanisms that partly exist and are now documented as
concepts rather than decisions — mutual TLS and authorization in
[ACD-104](../acd/identity-and-zero-trust-authorization.md), multi-party approval
in [ACD-102](../acd/portal-and-multi-party-authorization.md), erasure in
[ACD-302](../acd/root-of-trust-and-masterkey-bootstrap.md), reconciliation in
[ACD-201](../acd/orbital-job-and-task-orchestration.md), and audit in
[ACD-105](../acd/audit-and-traceability.md). Writing the corresponding records
means stating the decision and its alternatives, which is work that has not been
done; the concepts should not be mistaken for it.
