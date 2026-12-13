# OpenKCM Architecture Design Document (ADD) Index

Architecture Design Documents are **specifications**: the schema an operator
writes, the rules applied to it, the diagnostics emitted when it is rejected,
and the structures a component implements. Where an ACD explains why a design is
shaped as it is, an ADD states what it is precisely enough to build against.

Concepts live in [`acd/`](../acd/README.md); decisions live in
[`adr/`](../adr/README.md).

## Conventions

All seventeen documents exist and are Active. Each carries YAML front matter
with `id`, `title`, `type`, `status`, `date`, the ACD it implements, and where
applicable `supersedes`. Each ends with a **Source of Truth** table naming the
files that back it, so a reader can re-verify a statement rather than
re-investigate it.

Written on 2026-11-16 against the `krypton`, `cmk`, `registry`, `orbital` and
`extauthz` repositories. Seven identifiers were retargeted because their
declared subjects — Shamir reconstruction, the Internal Versioned Key,
row-level security, a gateway component — described mechanisms that do not
exist. No document had ever been published under those identifiers, so no
external reference was broken.

Where a mechanism is absent, the document says so rather than omitting the
subject. [ADD-502](metrics-and-health-introspection.md) is largely such a
document, and [ADD-301](kmip-implementation-profile.md) and
[ADD-404](plugin-catalog.md) each carry a finding an operator needs before
relying on them.

---

## I. Core Infrastructure & Execution Services

* [**ADD-101: CMK Control Plane & Registry**](cmk-control-plane-and-registry.md)
  * The domain models of both governance services and the structure of the CMK daemon. Note that the registry has no service or application entity.
* [**ADD-102: Krypton Root Authority Services**](krypton-root-authority-services.md) · retargeted
  * Served interfaces, root key provider administration, agent lifecycle RPCs, and the administrative action and target types.
* [**ADD-103: Krypton Agent Services**](krypton-agent-services.md) · retargeted
  * Startup and registration sequence, served gRPC services, local persistence, span constraints, and the optional agent-side KMIP listener.
* [**ADD-104: Workflow & Portal Contracts**](workflow-and-portal-contracts.md) · retargeted
  * The eight approval transitions, why approval and confirmation are separate, and which objects workflows cover.

## II. Key Lifecycle & Root of Trust

* [**ADD-201: Key Hierarchy & Topology Configuration Contract**](key-hierarchy-and-topology-configuration.md) · retargeted
  * The chain and topology schema, every startup validation rule, and all seventeen error identifiers with their messages.
* [**ADD-202: Sealer Interface & Key Material Protection**](sealer-interface-and-key-material-protection.md) · retargeted
  * The sealing interface, its request and response contract, implementation requirements, and the available sealers.
* [**ADD-203: Key Version, Revision & Re-wrap Orchestration**](key-version-revision-and-rewrap.md) · retargeted
  * The key version record, the authenticated binding, and the re-wrap sequence. Replaces the IVK specification.
* [**ADD-204: Key Lifecycle States & Key Tree Traversal**](key-lifecycle-states-and-key-tree.md) · added
  * Lifecycle states, processing states, the key tree and its traversal order, and key layers as units of work.

## III. Protocols & Secure Communications

* [**ADD-301: KMIP Implementation Profile**](kmip-implementation-profile.md) · retargeted
  * The complete served surface: two operations, four attributes, read-only. Root-side and optional.
* [**ADD-302: Transport Identity & Authorization Mapping**](transport-identity-and-authorization.md) · retargeted
  * The two authorization checks, what each is composed of, and why neither substitutes for the other.
* [**ADD-303: Secure Memory & Zeroization**](secure-memory-and-zeroization.md)
  * The `runtimesecret` build requirement, the protected container, per-platform memory locking, protection at the RPC boundary, and destruction.

## IV. Connectivity & Data Integrity

* [**ADD-401: Orbital Library & Task Dispatch**](orbital-library-and-task-dispatch.md)
  * Twelve job states, four task states, job groups, events, cursors, labels, and the signing and verification of task requests and responses.
* [**ADD-402: Tenant Isolation & Persistence**](tenant-isolation-and-persistence.md) · retargeted
  * Schema-per-tenant in CMK, tenant-scoped records and cryptographic binding in Krypton, and an explicit statement that no row-level security exists.
* [**ADD-403: Vault Providers**](vault-providers.md) · retargeted
  * The six-operation vault interface, named and typed provider specification, and the available backends.
* [**ADD-404: Plugin Catalog**](plugin-catalog.md) · retargeted
  * The six families and their built-in implementations — every one a no-op except SCIM, so a default deployment propagates nothing outward.

## V. Audit & Observability

* [**ADD-501: Audit Record Format**](audit-record-format.md) · retargeted
  * Audit emitted as OpenTelemetry log records, which subjects are audited, and the properties not provided — including the absence of tamper-evidence.
* [**ADD-502: Metrics & Health Introspection**](metrics-and-health-introspection.md)
  * What each service provides, and the finding that Krypton has no metrics instrumentation at all.
