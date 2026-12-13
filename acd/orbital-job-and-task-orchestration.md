---
id: ACD-201
title: Orbital — Job & Task Orchestration
type: Architecture Concept Design
status: Active
date: 2026-11-16
supersedes: ACD-201 Orbital – State Synchronization & Task Reconciliation
specified-by: ADD-401
---

# ACD-201: Orbital — Job & Task Orchestration

## Purpose

How work that spans components is dispatched, tracked and reconciled, and why
that work is modelled as jobs and tasks rather than as messages.

## Context

An operation like rotating a key high in a chain is not one action. It is many
actions across several components, each of which can fail independently, and the
whole must be resumable because the alternative is a chain left half
re-protected with no record of where it stopped.

Plain messaging does not give this. A published message says something was
asked for; it does not say whether it was done, what remains, or whether a retry
would duplicate work. Orbital models the work itself.

## Concept

### Jobs and tasks

A **job** is a unit of work with an identity and a lifecycle. A **task** is a
unit of work dispatched to a component as a request, answered by a response, and
carrying its own status.

Separating them is what makes partial progress representable. A job that has
dispatched some of its tasks is neither complete nor failed; it is a job with a
known set of outstanding tasks, and that is a state the system can resume from
rather than infer.

### Job groups

Jobs can be grouped, and a group has its own lifecycle and its own terminal
event. Work that only makes sense as a whole — a set of tasks that must all
complete before anything downstream proceeds — is expressed as a group rather
than as coordination logic in the caller.

### Progress is recorded, not inferred

Tasks carry status, and jobs and job groups emit events as they progress. The
state of an operation is therefore a record that can be read, not something
derived by comparing timestamps or counting responses.

This is what makes retry safe. A component recovering from a restart reads what
is outstanding rather than replaying from the beginning.

### Task requests and responses can be signed

Task requests and responses can be signed by the sender and verified by the
receiver. A component acting on a task can establish that the task came from
the authority entitled to dispatch it, and the dispatcher can establish that a
response came from the component the task was sent to.

This matters because tasks cross trust boundaries. A dispatched task is an
instruction to perform a cryptographic operation, and a system that accepted
unauthenticated instructions would let anything on the transport direct key
management work.

### Cursors and labels

Work is traversed by cursor, so a component processing a large set resumes from
where it stopped rather than restarting. Labels attach metadata to jobs,
allowing work to be selected and routed without that selection being hard-coded.

### What Krypton dispatches through it

Krypton addresses chain-position-scoped work through Orbital: a job carries the
identifiers of the keys at one position, each paired with its tenant. Tenant
travels with every identifier, so a task carries no implicit tenant context.
See [ACD-304](key-rotation-strategies-and-lifecycle-management.md).

## Rationale

**Work is modelled rather than messaged** because the question that matters
operationally is "what is outstanding", and a message bus answers "what was
sent". Rebuilding outstanding-work tracking on top of messaging is the common
alternative, and it tends to be reconstructed differently in each component.

**Tasks are signed because they are instructions, not notifications.** A task
directs a component to act on key material; its authenticity is a security
property rather than a transport concern.

**Groups exist because some work is atomic in intent but not in execution.**
Expressing that in the orchestration layer keeps each participant from having to
know about the others.

## Implications

**For operators.** The progress of a multi-component operation is inspectable.
An interrupted operation resumes from its recorded state rather than being
restarted.

**For integrators.** Work dispatched through Orbital is addressed as jobs and
tasks with explicit status, not as fire-and-forget events.

**For compliance.** Task authenticity can be established cryptographically, and
the progress record provides evidence of what was performed and when.

## Boundaries

This concept does not provide:

- **Priority lanes or quality-of-service tiers.** Documents describing Lane 0,
  Lane 1 and Lane 2 broadcast guarantees describe a scheme that is not part of
  this model.
- **Distribution of key material.** Tasks direct operations; they do not carry
  plaintext key material outward to components.
- **Global broadcast of tenant lifecycle commands.** Work is addressed, not
  broadcast to every node in a fleet.
- **A tenant-metadata replication service.** Where tenants exist and where they
  are placed is the registry's concern; see
  [ACD-103](registry-tenant-and-system-inventory.md).

## References

- [ACD-103: Registry — Tenant & System Inventory](registry-tenant-and-system-inventory.md)
- [ACD-304: Key Rotation & Lifecycle Management](key-rotation-strategies-and-lifecycle-management.md)
- [ADD-204: Key Lifecycle States & Key Tree Traversal](../add/key-lifecycle-states-and-key-tree.md)
