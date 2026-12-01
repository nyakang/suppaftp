# NyaTerm patch series

## Upstream synchronization (2026-12-01)

- Upstream base: `6238c84db44921b3c76b19bfe81345ba315434cf` (veeso/suppaftp, 13.1.0).
- Previous published head: `8a9882d1f591711cd83fad3ca370b14a44623025`.
- Remote backup: `backup/nyaterm-20261201`.

Upstream #211 now supplies `connect_secure_implicit_with_stream` with the same
constructor delegation and socket/TLS/greeting behavior as the former fork
implementation. Use the upstream implementation and documentation; retain the
fork's configured-socket and stalled-greeting tests. Preserve `abort_with_fence`
and its scripted-peer tests as a separate patch. No application data formats or
existing API signatures change.

Linux x86_64, Rust 1.99.1: `cargo test -p suppaftp --features
native-tls,deprecated --lib` passed 186 tests (two compile-only tests ignored).
`cargo clippy -p suppaftp --features native-tls,deprecated --all-targets` passed
with an existing upstream test warning; `cargo fmt --all -- --check` passed.
Windows/macOS native execution was not performed for this synchronization.

Base: upstream `3e2090a622e85613becd285710aa373a5b7fd26f` (suppaftp 13.0.0).
Branch: `nyaterm`.

## Configured implicit FTPS sockets

Add `connect_secure_implicit_with_stream`, with the existing implicit constructor
delegating to it. NyaTerm needs to establish TCP under its own deadline and attach
cancellation and read/write timeouts before TLS and the initial FTP greeting.
The change preserves the original constructor and TLS connector behavior.

Validation on Windows: `cargo test -p suppaftp --features native-tls,deprecated
implicit_socket_tests`; `cargo fmt --all -- --check`.
The tests cover socket options at TLS setup and a stalled greeting without an
external server or changes to the system certificate store.

## Fence synchronous abort replies

Add `abort_with_fence` for NyaTerm directory completion and transfer cleanup.
A completed transfer can race ABOR and leave two 226 replies. Reading through
one NOOP 200 fence consumes those replies before the next file operation.
The reader accepts at most three completion/abort replies and retains the
caller's socket deadlines. Unexpected or excessive replies reject reuse.
The existing `abort` API and asynchronous implementations are unchanged.

Validation on Linux: `cargo test -p suppaftp --features native-tls,deprecated
abort_fence`; `cargo fmt --all -- --check`. Local scripted-server tests cover
226, 426/226, 225, completed-transfer races, malformed and excessive replies,
and a successful PWD immediately after the fence. No external FTP server is used.
