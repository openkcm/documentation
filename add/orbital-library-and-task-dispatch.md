---
id: ADD-401
title: Orbital Library & Task Dispatch
type: Architecture Design Document
status: Active
date: 2026-11-16
implements: ACD-201
---

# ADD-401: Orbital Library & Task Dispatch

## Scope

The job and task model through which work spanning components is dispatched,
tracked and resumed.

The concept is in [ACD-201](../acd/orbital-job-and-task-orchestration.md).

## Jobs

A job carries a lifecycle of twelve states.

| State | Meaning |
| :--- | :--- |
| `SCHEDULED` | Registered to run, not yet created as work. |
| `CREATED` | Created, awaiting confirmation. |
| `CONFIRMING` | Confirmation in progress. |
| `CONFIRMED` | Confirmed and admitted. |
| `RESOLVING` | Being resolved into tasks. |
| `READY` | Resolved; tasks may be dispatched. |
| `PROCESSING` | Tasks in flight. |
| `DONE` | Completed successfully. |
| `FAILED` | Completed unsuccessfully. |
| `RESOLVE_CANCELED` | Cancelled during resolution. |
| `CONFIRM_CANCELED` | Cancelled during confirmation. |
| `USER_CANCELED` | Cancelled by a user. |

Two properties follow from this set. Confirmation and resolution are separate
admitted phases, so a job can be rejected before any task exists; and
cancellation is distinguished by the phase it occurred in, which makes an
abandoned job's history legible rather than collapsing every cancellation into
one state.

## Tasks

A task carries a narrower lifecycle.

| State | Meaning |
| :--- | :--- |
| `CREATED` | Created, not yet dispatched or picked up. |
| `PROCESSING` | In flight at the executing component. |
| `DONE` | Completed successfully. |
| `FAILED` | Completed unsuccessfully. |

Tasks are exchanged as a request and a response. The split between a job's
twelve states and a task's four is deliberate: orchestration complexity belongs
to the dispatcher, while a component executing a task needs only to report what
happened to it.

## Job Groups

Jobs can be grouped. A group has its own lifecycle and emits a terminal event
through a callback when it finishes, so work that is atomic in intent but not in
execution is expressed in the orchestration layer rather than as coordination
logic in each participant.

## Events

Jobs and job groups emit events as they progress. Progress is therefore a record
to be read, not a state derived by comparing timestamps or counting responses —
which is what makes a retry after restart safe.

## Authenticity

Task requests and responses can each be signed and verified, through four
interfaces: a signer and a verifier for requests, and a signer and a verifier
for responses.

Both directions matter. A component acting on a task can establish that the
task came from the authority entitled to dispatch it; a dispatcher receiving a
response can establish that it came from the component the task was sent to.
Because a dispatched task is an instruction to perform a cryptographic
operation, this is a security property rather than a transport concern.

## Traversal and Selection

| Mechanism | Purpose |
| :--- | :--- |
| Cursor | Resume traversal of a large set from where processing stopped, rather than restarting. |
| Labels | Attach metadata to jobs so work can be selected and routed without that selection being hard-coded. |

## Supporting Components

| Component | Role |
| :--- | :--- |
| Manager | Drives jobs through their lifecycle. |
| Operator | Executes work on behalf of a job. |
| Confirmer | Performs the confirmation phase. |
| Handler | Receives and processes tasks. |
| Mapper | Maps between job and task representations. |
| Repository | Persists jobs, tasks and their state. |

## How Krypton Uses It

Krypton dispatches chain-position-scoped work: a job carries the identifiers of
the keys at one position, each paired with its tenant id. Tenant travels with
every identifier, so a task carries no implicit tenant context. See
[ADD-204](key-lifecycle-states-and-key-tree.md).

## Source of Truth

| Subject | File |
| :--- | :--- |
| Job states and job model | `orbital/job.go` |
| Task states, request and response, signer and verifier interfaces | `orbital/task.go` |
| Job groups and their terminal event | `orbital/jobgroup.go`, `orbital/jobgroupevent.go` |
| Job events | `orbital/jobevent.go` |
| Cursor and labels | `orbital/cursor.go`, `orbital/labels.go` |
| Manager, operator, confirmer, handler, mapper, repository | `orbital/manager.go`, `operator.go`, `confirmer.go`, `handler.go`, `mapper.go`, `repository.go` |
| Layer-scoped job data in Krypton | `krypton/internal/orchestrator/keylayer.go` |

## References

- [ACD-201: Orbital — Job & Task Orchestration](../acd/orbital-job-and-task-orchestration.md)
- [ADD-203: Key Version, Revision & Re-wrap Orchestration](key-version-revision-and-rewrap.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](key-lifecycle-states-and-key-tree.md)
