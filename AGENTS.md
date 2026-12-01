# tide-rill Agent Guidelines

Instructions for autonomous coding agents working on `Tools/tide-rill`.

## Invariants
- Language: Pure Rust 2021 (MSRV 1.82). Zero external FFI dependencies.
- Safety: Root declaration `#![forbid(unsafe_code)]` in `src/lib.rs` and `src/main.rs`.
- Typography: Strict zero em-dashes and zero en-dashes across all files.
- Testing: Execute tests through `node C:/Users/Admin/TechTide/Tools/agent-harness/q.mjs -- cargo test --manifest-path Tools/tide-rill/Cargo.toml`.
- Fail-Closed Gate: Undefined metrics, empty threshold maps, and unknown threshold keys must fail closed (exit 1 or 2).
