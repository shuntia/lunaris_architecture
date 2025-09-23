# Purpose of the Core

The core provides the stable foundation that everything else can swap around. Rendering, timeline logic, effect graphs, and even the UI live in plugins or auxiliary crates, but the core guarantees a few invariants:

- A deterministic ECS world that owns the project state (see [[Core System Schedule]]).
- The [[Orchestrator]] for priority-aware job execution so interactive workloads stay responsive.
- Integration glue for logging, telemetry, dialogs, and recovery tooling described in [[Diagnostics & Tooling]] and [[Reliability and Recovery]].
- A thin [[UI Shell]] that can be compiled out entirely (`--features headless`).

Keeping the core minimal limits rebuild times, isolates risk (plugins can fail without crashing the host), and unlocks future sandboxes (WASM/WASI or out-of-process hosts) without rewriting the whole application.
