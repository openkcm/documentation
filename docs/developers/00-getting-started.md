# Developer Getting Started

This repository holds OpenKCM's architecture documentation. The code lives in
sibling repositories under the same organisation.

## Where the code is

| Repository | Contains |
| :--- | :--- |
| `krypton` | The cryptographic execution layer: root authority (`cmd/root`) and agents (`cmd/agent`). |
| `cmk` | The governance service: daemon (`cmd/cmkd`) and CLI (`cmd/cmkctl`). |
| `registry` | Tenant and system inventory. |
| `cmk-krypton-bridge` | Connects governance to execution. |
| `orbital` | The job and task orchestration library. |
| `extauthz` | Perimeter authorization, evaluated with Cedar policy. |
| `plugin-sdk` | The plugin catalog contract CMK's families register into. |
| `cmk-ui` | The administrative interface. |

## Building Krypton

Krypton requires the `runtimesecret` Go experiment, which is set in its
`Makefile` and `Taskfile.yaml`. This is part of the security contract rather
than a convenience: key material is held in locked memory that is never paged
to disk, and a binary built without the experiment does not have that
guarantee. Build through the provided targets rather than invoking `go build`
directly.

## How the documentation is organised

| Directory | Answers |
| :--- | :--- |
| [`acd/`](../../acd/README.md) | **Why** the architecture is shaped as it is. Concept level. |
| [`add/`](../../add/README.md) | **What** it is, precisely enough to build against. Schemas, validation rules, diagnostics. |
| [`adr/`](../../adr/README.md) | **Which decisions** were taken, and what became of them. |
| [`docs/`](../use-cases/README.md) | Capabilities, scenarios and business material. |

Every ADD ends with a **Source of Truth** table naming the files that back it,
so a statement can be re-verified rather than re-investigated. Start there when
you need to confirm something.

## Conventions when changing these documents

**Verify before you write.** The corpus was reconciled against the
implementation on 2026-11-16, and the thing that made it drift was documenting
intent in the present tense. If a mechanism is planned, say so.

**Keep the altitude line.** Concept-level reasoning belongs in an ACD; schemas,
field names, error identifiers and state strings belong in an ADD. An ACD that
starts listing configuration fields is drifting.

**Do not rewrite decisions.** An ADR records what was decided and why. When a
decision no longer holds, mark it `Superseded` and point at what replaced it;
when the details move on, mark it `Amended`. Editing the original to match
today erases the history the record exists to hold.

**Fill in Boundaries.** Every ACD has one. The corpus's main failure mode was
overclaiming, and a document with nowhere to record a limit will imply there
isn't one.

**Front matter and links.** Every document carries YAML front matter with `id`,
`title`, `type`, `status` and `date`. Relative links are checked; a rename means
fixing what points at it.
