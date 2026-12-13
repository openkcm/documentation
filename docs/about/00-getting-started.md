# About OpenKCM

OpenKCM is an open-source key and crypto management platform. It lets an
organisation encrypt data at scale while the root of the key chain stays in a
provider the customer controls — so withdrawing access is a mechanical
consequence rather than a request to a vendor.

## The shape of the system

| Component | Role |
| :--- | :--- |
| **CMK** | Governance. Decides which keys exist, who may use them, and under what policy. Isolates each tenant's governance data in its own database schema. |
| **Registry** | Inventory. Records which tenants and systems exist and where they are placed. |
| **Krypton root** | The central cryptographic authority. Holds the apex of each key chain and every span not delegated. |
| **Krypton agents** | Execution close to workloads. Each holds a declared span of the lower chain. |
| **cmk-krypton-bridge** | Connects governance decisions to execution. |

Two ideas carry most of the design:

**Keys form a declared chain.** Each key wraps the one below it. How deep the
chain is, and which component may operate on which part of it, are configuration
validated at startup — not properties fixed in the software. The same build
serves a two-key development cluster and a multi-region deployment.

**The top of the chain is not ours.** The apex key is protected by providers the
customer names, and several may protect it at once. Withdrawing that protection
makes everything beneath it unrecoverable without any operation on the data
itself.

## Where to read next

| If you want | Go to |
| :--- | :--- |
| Why the architecture is shaped this way | [`acd/`](../../acd/README.md) |
| Precise specifications to build against | [`add/`](../../add/README.md) |
| Decisions and their history | [`adr/`](../../adr/README.md) |
| What the platform can do today | [Capabilities reference](../functionalities/14072026-krypton.md) |
| Scenarios and business material | [`docs/use-cases/`](../use-cases/README.md) |
| Working with the code | [Developer getting started](../developers/00-getting-started.md) |

If you are new, start with
[ACD-100](../../acd/openkcm-strategic-vision.md) for what the platform is for,
then [ACD-301](../../acd/key-hierarchy-and-roles.md) for how keys are arranged.
Those two cover most of the ground.

## A note on this documentation

The architecture corpus was reconciled against the implementation on
2026-11-16. Every ACD carries a **Boundaries** section stating what the design
does *not* provide, and the capabilities reference carries an appendix listing
claims removed because they could not be verified in the code. Where something
is planned rather than built, the documentation says so.
