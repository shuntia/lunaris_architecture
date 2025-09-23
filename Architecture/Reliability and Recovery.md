# Reliability and Recovery

Resilience is a core tenet of Lunaris. The runtime treats crashes, plugin faults, and power loss as events the system must survive. This note tracks currently implemented behaviours and the roadmap pulled from `main_repo/PLANS.md`.

## Present Capabilities
- **Structured errors**: `lunaris_api::util::error::LunarisError` captures recoverable vs. fatal states; plugins should return these instead of panicking.
- **Signal hooks**: [[Core Overview]] installs SIGINT/SIGABRT handlers that surface dialogs and trigger controlled shutdown paths.
- **Profiler diagnostics**: the [[Diagnostics & Tooling]] pipeline exposes orchestrator queue depths and FPS so regressions are visible during development.

## In Development
- **Autosave + event log**: periodic world snapshots paired with an edit diff log to replay the project on restart.
- **Watchdogs**: per-job timeouts and cooperative cancellation tokens to prevent runaway plugins from stalling the engine.
- **Crash recovery UI**: a `lunaris --rescue` mode that loads only diagnostics plugins to recover corrupted projects.
- **Plugin isolation**: longer term support for sandboxed execution (WASM/WASI or out-of-process hosts) for risky codecs/effects.

## Operational Guidelines
- Plugins must never panic in release builds; surface errors through `LunarisError` variants.
- Use the [[Orchestrator]] to schedule expensive work and honour cancellation signals when they become available.
- Capture state in ECS resources/components so autosave can serialize and restore them.

Track progress in [[Performance Roadmap]] and the main repo issues.
