---
id: ADD-303
title: Secure Memory & Zeroization
type: Architecture Design Document
status: Active
date: 2026-11-16
implements: ACD-302
---

# ADD-303: Secure Memory & Zeroization

## Scope

How key material is held in memory, what prevents it reaching disk, and when it
is destroyed.

## The Build Requirement

Krypton is built with the `runtimesecret` Go experiment enabled. This is set in
both the `Makefile` and the `Taskfile`, so it applies to ordinary builds and to
task-driven ones alike.

This is a build-time property, not a runtime switch. A binary compiled without
it does not have the guarantees below, which makes the build configuration part
of the security contract rather than a convenience.

## The Protected Container

Key material is held in a dedicated container rather than ordinary byte slices.

| Element | Role |
| :--- | :--- |
| Secure byte slice | The underlying storage for protected bytes. |
| `Data` | A named, sized protected allocation. Material crosses interfaces as this type rather than as a plain slice. |
| Cleanup reference | Ties destruction of the allocation to the lifetime of the value, so release does not depend on every caller remembering to free. |

Allocations are named and sized at creation. Naming matters operationally: an
allocation can be attributed when diagnosing what holds material, without the
material itself being exposed.

### Platform behaviour

Memory locking is implemented per platform, with separate implementations for
Linux, macOS and Windows. The locking prevents the operating system from paging
the region to disk, which is what makes a swap file or hibernation image unable
to reveal material that was resident in it.

Because the mechanism differs per platform, the guarantee is only as strong as
the platform implementation — a deployment target should be confirmed to have
one rather than assumed.

## The In-Memory Vault

A memory vault holds protected material for the lifetime of a process. Material
placed there stays in locked memory until explicitly released.

This is distinct from the persistent vaults of
[ADD-403](vault-providers.md): the memory vault is where recovered material
lives while in use, not where protected material rests.

## Protection at the RPC Boundary

A stats handler integrates the protected memory machinery with gRPC servers, so
material crossing an RPC boundary remains within the protected container rather
than being copied into ordinary buffers by the serialisation layer. Both the
root and agents construct their gRPC servers with it.

Without this, material would be protected in use and exposed in transit through
the transport layer — the gap most easily overlooked, because the application
code never handles the intermediate copy.

## Generation In Place

Key material is generated directly into protected memory. Generated secrets are
stored in locked memory and do not pass through the ordinary heap, so there is
no window in which freshly generated material exists unprotected.

## Destruction

Material is overwritten when no longer needed — on explicit release, and through
the cleanup reference when a value's lifetime ends. Where an import into a vault
fails, the material being imported is destroyed rather than left behind, so a
failure path does not become a leak.

## What This Does Not Cover

- **A process with a debugger attached, or a privileged observer on the host.**
  Memory locking protects against paging and image capture, not against an
  observer with access to the process.
- **Material held by code outside this package.** The guarantee follows the
  container; material copied out of it is ordinary memory.
- **Platforms without a locking implementation.** See above.

## Source of Truth

| Subject | File |
| :--- | :--- |
| Protected container, secure byte slice, allocation and cleanup | `krypton/internal/securemem/data.go`, `securemem.go` |
| Per-platform memory locking | `krypton/internal/securemem/securemem_linux.go`, `securemem_darwin.go`, `securemem_windows.go` |
| In-memory vault | `krypton/internal/securemem/memvault.go` |
| gRPC stats handler | `krypton/internal/securemem/rpc_handler.go` |
| Build experiment | `krypton/Makefile`, `krypton/Taskfile.yaml` |
| Generation into protected memory | `krypton/internal/cryptor/secretgen.go` |

## References

- [ACD-302: Root of Trust & Apex Protection](../acd/root-of-trust-and-masterkey-bootstrap.md)
- [ADD-202: Sealer Interface & Key Material Protection](sealer-interface-and-key-material-protection.md)
- [ADD-403: Vault Providers](vault-providers.md)
