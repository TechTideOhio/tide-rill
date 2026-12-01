# Contributing to tide-rill

We welcome contributions to `tide-rill`, Tool 5 of the TideOS Eval Kit.

## Engineering Standards

1. Pure Rust: `#![forbid(unsafe_code)]` at all times. Zero C/C++ FFI.
2. Pedantic Clippy: All code must compile with zero warnings under `cargo clippy --all-targets -- -D warnings`.
3. Strict Typography: Zero em-dashes and zero en-dashes across all files. Use standard hyphens, colons, or parentheses.
4. Deterministic Gating: All tests and verification gates must run offline without external network or service requirements.

## Pull Request Checklist

- Run `cargo fmt --all -- --check`
- Run `cargo clippy --all-targets -- -D warnings`
- Run `cargo test --all-targets`
