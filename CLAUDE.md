# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

tokio-uring is a safe io-uring interface for the Tokio runtime, providing submission-based I/O operations for Linux. It requires Linux kernel 5.10 or later. Unlike Tokio's epoll-based implementation, io-uring reduces overhead by eliminating most syscalls and mapping memory regions ahead of time.

Key differences from standard Tokio:
- Uses submission-based operations where ownership of resources is passed to the kernel
- Most resource types are `!Send` and `!Sync` (optimized for single-threaded usage)
- Provides explicit `close()` methods on resources (asynchronous closing)
- Buffers are passed by ownership to read/write operations and returned on completion

## Development Commands

### Build and Check
```bash
cargo check          # Type check without building
cargo build          # Build the project
cargo build --release
```

### Testing
```bash
cargo test           # Run all tests
cargo test --doc     # Run documentation tests
cargo bench --no-run # Build benchmarks without running
```

### Code Quality
```bash
cargo fmt            # Format code
cargo fmt -- --check # Check formatting without modifying
cargo clippy         # Run linter
```

### Documentation
```bash
cargo doc --no-deps --all-features  # Build documentation (use nightly for full features)
```

### Running Examples
```bash
cargo run --example tcp_listener
cargo run --example cat
cargo run --example udp_socket
```

### Run Single Test
```bash
cargo test <test_name>           # Run a specific test function
cargo test --test <test_file>    # Run all tests in a specific test file
```

## Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Application (Multi-threaded for concurrency)                           │
└─────────────────────────────────────────────────────────────────────────┘
         │                    │                    │
         │ Thread 1           │ Thread 2           │ Thread N
         ▼                    ▼                    ▼
┌────────────────────┐ ┌────────────────────┐ ┌────────────────────┐
│  tokio-uring       │ │  tokio-uring       │ │  tokio-uring       │
│  Runtime           │ │  Runtime           │ │  Runtime           │
│  ┌──────────────┐  │ │  ┌──────────────┐  │ │  ┌──────────────┐  │
│  │  LocalSet    │  │ │  │  LocalSet    │  │ │  │  LocalSet    │  │
│  │  (!Send      │  │ │  │  (!Send      │  │ │  │  (!Send      │  │
│  │   tasks)     │  │ │  │   tasks)     │  │ │  │   tasks)     │  │
│  └──────────────┘  │ │  └──────────────┘  │ │  └──────────────┘  │
│         │          │ │         │          │ │         │          │
│  ┌──────▼────────┐ │ │  ┌──────▼────────┐ │ │  ┌──────▼────────┐ │
│  │ Tokio Runtime │ │ │  │ Tokio Runtime │ │ │  │ Tokio Runtime │ │
│  │ (current-     │ │ │  │ (current-     │ │ │  │ (current-     │ │
│  │  thread)      │ │ │  │  thread)      │ │ │  │  thread)      │ │
│  │               │ │ │  │               │ │ │  │               │ │
│  │  ┌─────────┐  │ │ │  │  ┌─────────┐  │ │ │  │  ┌─────────┐  │ │
│  │  │  epoll  │  │ │ │  │  │  epoll  │  │ │  │  │  epoll  │  │ │
│  │  └────┬────┘  │ │ │  │  └────┬────┘  │ │ │  │  └────┬────┘  │ │
│  └───────┼───────┘ │ │  └───────┼───────┘ │ │  └───────┼───────┘ │
│          │         │ │          │         │ │          │         │
│  ┌───────▼───────┐ │ │  ┌───────▼───────┐ │ │  ┌───────▼───────┐ │
│  │ io-uring      │ │ │  │ io-uring      │ │ │  │ io-uring      │ │
│  │ Driver        │ │ │  │ Driver        │ │ │  │ Driver        │ │
│  │               │ │ │  │               │ │ │  │               │ │
│  │ Ops:          │ │ │  │ Ops:          │ │ │  │ Ops:          │ │
│  │ ┌───────────┐ │ │ │  │ ┌───────────┐ │ │ │  │ ┌───────────┐ │ │
│  │ │ Slab<     │ │ │ │  │ │ Slab<     │ │ │ │  │ │ Slab<     │ │ │
│  │ │ Lifecycle>│ │ │ │  │ │ Lifecycle>│ │ │ │  │ │ Lifecycle>│ │ │
│  │ └───────────┘ │ │ │  │ └───────────┘ │ │ │  │ └───────────┘ │ │
│  │ ┌───────────┐ │ │ │  │ ┌───────────┐ │ │ │  │ ┌───────────┐ │ │
│  │ │ Slab<     │ │ │ │  │ │ Slab<     │ │ │ │  │ │ Slab<     │ │ │
│  │ │Completion>│ │ │ │  │ │Completion>│ │ │ │  │ │Completion>│ │ │
│  │ └───────────┘ │ │ │  │ └───────────┘ │ │ │  │ └───────────┘ │ │
│  └───────┬───────┘ │ │  └───────┬───────┘ │ │  └───────┬───────┘ │
└──────────┼─────────┘ └──────────┼─────────┘ └──────────┼─────────┘
           │                      │                      │
      ┌────▼────┐            ┌────▼────┐            ┌────▼────┐
      │ SQ | CQ │            │ SQ | CQ │            │ SQ | CQ │
      └────┬────┘            └────┬────┘            └────┬────┘
           │                      │                      │
═══════════▼══════════════════════▼══════════════════════▼═══════════
           │         Linux Kernel (io-uring)              │
═══════════╧══════════════════════╧══════════════════════╧═══════════

SQ = Submission Queue (shared memory ring buffer)
CQ = Completion Queue (shared memory ring buffer)
```

### Operation Flow Diagram

```
User Code                    Driver                  Kernel
    │                          │                        │
    │ 1. Create operation      │                        │
    │    with buffer           │                        │
    ├──────────────────────────▶                        │
    │                          │                        │
    │ 2. Submit to driver      │                        │
    ├──────────────────────────▶                        │
    │                          │ 3. Store in Slab       │
    │                          │    Slab<Lifecycle>     │
    │                          │    index: 42           │
    │                          │    state: Submitted    │
    │                          │    buffer: [owned]     │
    │                          │                        │
    │                          │ 4. Push to SQ          │
    │                          ├───────────────────────▶│
    │                          │                        │
    │ 5. await future          │                        │ 6. Process
    │    (poll returns Pending)│                        │    operation
    ├──────────────────────────▶ 7. Set Waiting state   │
    │         ...              │    store Waker         │    ...
    │                          │                        │
    │                          │◀───────────────────────┤
    │                          │ 8. CQE arrives         │
    │                          │    user_data: 42       │
    │                          │                        │
    │                          │ 9. Lookup op in Slab   │
    │                          │    set Completed state │
    │                          │    wake task           │
    │                          │                        │
    │◀─────────────────────────┤ 10. Return result      │
    │ 11. Get (result, buffer) │     + buffer ownership │
    │                          │                        │
    └──────────────────────────────────────────────────────
```

### Buffer Ownership Flow

```
┌──────────────────────────────────────────────────────────────────┐
│ Application allocates buffer                                      │
│   let buf = vec![0u8; 4096];                                      │
└───────────────────────────┬──────────────────────────────────────┘
                            │ ownership transferred
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│ Operation takes ownership                                         │
│   file.read_at(buf, 0)                                            │
└───────────────────────────┬──────────────────────────────────────┘
                            │ buffer stored
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│ Driver stores buffer in Slab<Lifecycle>                           │
│   - Buffer cannot be accessed by user                             │
│   - Buffer remains at stable memory location                      │
│   - Kernel accesses buffer via pointer                            │
└───────────────────────────┬──────────────────────────────────────┘
                            │ operation completes
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│ Buffer ownership returned to caller                               │
│   let (res, buf) = future.await;                                  │
│   - User regains full access to buffer                            │
│   - Buffer contains data read from kernel                         │
└──────────────────────────────────────────────────────────────────┘
```

### Runtime Design

tokio-uring uses a **thread-per-core isolated model** (no work-stealing). Each runtime thread owns:
- A dedicated io-uring submission/completion queue pair
- A Tokio current-thread runtime (with epoll)
- Local task execution context via `LocalSet`

The runtime is initialized via `tokio_uring::start()` or `Runtime::new()` and runs on the current thread. For concurrency, spawn multiple threads each with their own runtime.

**Thread-local context**: Operations access the runtime via thread-local `CONTEXT` variable (src/runtime/context.rs). Using tokio-uring resources outside of a runtime context will panic.

### Operation Lifecycle

Operations follow a submission-based model:

1. **Create UnsubmittedOneshot** - Operation created with SQE (submission queue entry) and data
2. **Submit to Driver** - Operation stored in driver's `Slab<Lifecycle>` and submitted to kernel
3. **In-flight** - Kernel processes operation; resources must remain stable
4. **Completion** - CQE (completion queue entry) processed, result stored, future resolved
5. **Cleanup** - Resources returned to caller

All in-flight operation state is stored in `src/runtime/driver/mod.rs` in the `Ops` struct containing:
- `lifecycle: Slab<Lifecycle>` - Tracks operation state (Submitted/Waiting/Ignored/Completed)
- `completions: Slab<Completion>` - Unserviced completion results

**Cancellation**: Dropping an operation future before completion submits an async cancel request to kernel. Cancellation is best-effort - the operation may still complete, in which case the result is discarded.

### Buffer Management

Buffers use ownership-passing semantics (see src/buf/):

- **IoBuf/IoBufMut**: Core buffer traits for passing ownership to kernel
- **Slice**: Owned slice type (buf::Slice) that wraps IoBuf with begin/end indices
- **Fixed Buffers**: Pre-registered buffer pools (src/buf/fixed/) for reduced overhead

Read/write operations take buffers by ownership and return them with results:
```rust
let (res, buf) = file.read_at(buf, 0).await;
```

Buffers passed to operations must remain alive and unmoved while in-flight. The runtime stores buffer references in operation state to ensure safety.

### Driver Integration

The io-uring driver (src/runtime/driver/mod.rs) integrates with Tokio's epoll via `AsyncFd`:
- Completion queue FD is registered with epoll
- When kernel pushes completions, epoll wakes and driver processes CQEs
- This allows Tokio ecosystem crates to work alongside io-uring operations

### Module Structure

- **src/io/**: Low-level io-uring operations (read, write, accept, connect, etc.) - each file implements one operation type
- **src/net/**: Network types (TcpStream, TcpListener, UdpSocket, UnixStream/Listener)
- **src/fs/**: Filesystem operations (File, Directory, create_dir_all, symlink, etc.)
- **src/buf/**: Buffer traits and implementations (IoBuf, IoBufMut, Slice, fixed buffers)
- **src/runtime/**: Runtime and driver implementation
  - **driver/**: io-uring driver and operation lifecycle management
  - **driver/op/**: Operation types and Future implementations
- **src/future.rs**: Shared future utilities

## Important Constraints

### Single-threaded Resources
Most types are `!Send` because they:
- Hold references to thread-local driver/context
- Have in-flight operations tied to specific submission queues
- Use buffer pools that must return buffers to the same thread

To move a resource across threads, convert to std equivalent, move, then convert back.

### Explicit Closing
Resources provide explicit `async fn close(self)`. While drop will close in background, this can cause:
- "Too many open files" errors
- File descriptor reuse issues with in-flight operations

Always prefer calling `close()` explicitly for deterministic resource cleanup.

### No Custom Operations
The crate does not expose raw io-uring submission APIs. Each io-uring operation is explicitly implemented as a typed operation in src/io/.

## Testing Notes

Tests require kernel 5.10+ with io-uring support. Standard Ubuntu 20.04 (5.4.0) does not work; use 5.11.0+ (HWE kernel).

All async tests must run within tokio-uring runtime context:
```rust
#[test]
fn test_foo() {
    tokio_uring::start(async {
        // test code here
    });
}
```
