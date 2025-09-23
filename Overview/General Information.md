# General Information

Use this note as the high-level orientation for the Lunaris project. For deeper dives, follow the links into the specialised sections of the vault.

## Values
- Keep plugins as free as possible while enforcing deterministic behaviour.
- Optimise for lightweight, crash-tolerant components.
- Ensure every action is recoverable (autosave + diff logs on the roadmap).
- Encourage open-source plugins but allow proprietary ones.
- Maintain MIT / Apache 2.0 licensing and strong cross-platform support.

## Specifications
- Core runtime and plugins are written in Rust and share a Bevy ECS world.
- Plugins are compiled alongside the host and registered statically (see [[Plugin System]]).
- The core embeds the Tokio runtime and the job orchestrator to handle async + CPU work.
- Most functionality—including rendering, timeline UI, and diagnostics—is delivered by plugins.

## Coding Principles
- Derive `Component` for data saved in projects.
- Keep `update_world` responsive; schedule heavy work via the orchestrator.
- Run `cargo clippy` regularly (use `#[expect(...)]` with justification when necessary).

## Where to Go Next
- [[Architecture Overview]] for a multi-layer summary.
- [[Plugin System]] and [[Creating a Plugin]] for development workflows.
- [[Performance Roadmap]] for optimisation goals.
- [[UI Shell]] and [[COMMUNITY GUIDELINES]] for UX and community-facing policies.

## Roadmap Highlights
- Capability-aware plugin declarations and future sandbox execution (WASM/WASI or out-of-process).
- Deterministic exports with golden-frame tests and scenario replay.
- Advanced colour pipeline (OCIO/ACES) and HDR preview/export.
