# OpenKCM Architecture Concept Design (ACD) Index

Architecture Concept Design documents explain **why** OpenKCM is shaped the way
it is. Each states the forces behind a design, the design itself at concept
level, the reasoning, what follows for operators and integrators, and — in a
mandatory Boundaries section — what the design does *not* provide.

Specifications live in [`add/`](../add/README.md); decisions and their history
live in [`adr/`](../adr/README.md).

## Conventions

Every ACD carries YAML front matter with `id`, `title`, `type`, `status`,
`date`, and where applicable `supersedes` and `specified-by`. Documents were
rewritten on 2026-11-16 against the `krypton`, `cmk`, `registry`, `orbital` and
`extauthz` repositories; claims that could not be verified there were removed
rather than restated.

**Terminology.** The corpus uses the vocabulary the implementation uses:

| Term | Meaning |
| :--- | :--- |
| **chain** | The declared, ordered sequence of keys, each wrapping the next. |
| **kind** | The operator-chosen name of one position in the chain. |
| **role** | What a position is structurally for: `root`, `kek`, `tek`, `dek`. |
| **span / segment** | A contiguous range of the chain assigned to one component. |
| **topology** | The assignment of spans to the root and to agents. |
| **version / revision** | Which key material; which wrapping of that material. |
| **root** / **agent** | The Krypton central authority; a component holding a delegated span. |

The historical **L1–L4** vocabulary maps onto this and is retained in one place
only: [ACD-301, Appendix A](key-hierarchy-and-roles.md#appendix-a-the-l1l4-profile).
Other documents use roles and kinds and link there.

---

## I. Strategy & Governance

* [**ACD-100: OpenKCM Strategic Vision & Governance Model**](openkcm-strategic-vision.md)
  * What OpenKCM is for, how governance and execution are divided, and which properties are worth selling — each tied to a verified mechanism.
* [**ACD-101: CMK Governance Control Plane**](cmk-governance-control-plane.md)
  * What CMK governs, how a governance decision is made and recorded, and why deciding is separated from executing.
* [**ACD-102: Portal & Multi-Party Authorization**](portal-and-multi-party-authorization.md)
  * How an administrative decision is proposed, reviewed and executed, and what the platform enforces about who may do each.
* [**ACD-103: Registry — Tenant & System Inventory**](registry-tenant-and-system-inventory.md)
  * What the registry service holds, why tenant existence is recorded apart from tenant governance, and where regional placement is decided.
* [**ACD-104: Identity & Authorization**](identity-and-zero-trust-authorization.md)
  * Where authorization decisions are made, why there are two levels, and what each can decide.
* [**ACD-105: Audit & Traceability**](audit-and-traceability.md)
  * What is recorded, by which component, and which audit properties are and are not provided.

## II. Execution

* [**ACD-201: Orbital — Job & Task Orchestration**](orbital-job-and-task-orchestration.md)
  * How work spanning components is dispatched, tracked and resumed, and why it is modelled as jobs and tasks rather than messages.
* [**ACD-202: Krypton Root Authority**](krypton-root-authority.md)
  * What the Krypton root is responsible for, and why authority over the top of a chain is concentrated in one component.
* [**ACD-203: Krypton Agent**](krypton-agent.md)
  * What an agent is responsible for, and what it means for a component other than the root to hold part of a chain.

## III. Cryptographic Mechanics

* [**ACD-301: Key Hierarchy, Roles & Topology**](key-hierarchy-and-roles.md)
  * The declared chain, the four roles, and the topology assigning spans to components. The keystone document, and the single home of the L1–L4 mapping.
* [**ACD-302: Root of Trust & Apex Protection**](root-of-trust-and-masterkey-bootstrap.md)
  * How the chain apex is protected by external providers, how that protection changes over time, and why the apex itself is not rotated.
* [**ACD-303: KMIP Interface**](kmip-interface.md)
  * What role KMIP plays, which component serves it, and why it is an interoperability surface rather than the data plane.
* [**ACD-304: Key Rotation & Lifecycle Management**](key-rotation-strategies-and-lifecycle-management.md)
  * How a key enters and leaves service, and why rotating a key high in a chain costs what it does.

## IV. Ecosystem & Resilience

* [**ACD-401: Extension Points — Plugins, Vaults & Sealers**](extension-points-plugins-vaults-and-sealers.md)
  * The three places OpenKCM is extensible, and why they are separate mechanisms rather than one.
* [**ACD-402: Resilience & Component Independence**](resilience-and-component-independence.md)
  * Which components can continue without which others, and what is guaranteed when they cannot reach one another.
* [**ACD-403: Application Integration Patterns & SDKs**](application-integration-patterns-and-sdks.md)
  * *Draft.* A placeholder recording what the document must cover and pointing at the interfaces that exist today.
