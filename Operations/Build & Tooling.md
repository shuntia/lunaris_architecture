# Build & Tooling

Guidelines for working with the workspace and its helper utilities.

## Commands
- `just run` / `just rr` — shortcuts for debug/release runs (see `main_repo/justfile`).
- `just build-full` — compile the entire workspace, including plugins and tools.
- `cargo run -p linker_updater -- linker/Cargo.toml plugins` — regenerate the linker crate dependencies after adding/removing plugins (documented in [[Plugin System]]).

## Toolchain
- Workspace uses the Rust 2024 edition and `MiMalloc` as the global allocator for reduced fragmentation.
- Enable `sccache` and fast linkers (`lld`, `mold`) to speed up rebuilds; see [[Performance Roadmap]] for compiler optimisation ideas.
- Clippy lints are enforced via crate attributes (`#![deny(clippy::…)]`) across `lunaris_core` and `lunaris_api`.

## Plugin Workflow
- Place plugin crates under `plugins/<group>/<name>`; running the linker updater keeps `linker/Cargo.toml` in sync.
- Keep shared code in `lunaris_api` or dedicated utility crates to avoid duplication.

## Future Work
- Scripted license reports for release builds, covering statically linked plugins.
- CI templates for golden-frame tests and scenario replay harnesses.
