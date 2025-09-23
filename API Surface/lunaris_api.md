# `lunaris_api`

The SDK exposed to plugins. Pair this reference with [[Plugin System]] and [[Core Overview]].

## Key Modules
- `plugin`: core traits (`Plugin`, `Gui`, `Renderer`, `SystemContributor`), `PluginContext`, and the `export_plugin!` macro that registers plugins with `inventory`.
- `request`: job submission API (`Job`, `AsyncJob`, `Priority`, `DynOrchestrator`, `OrchestratorProfile`) used to talk to the [[Orchestrator]].
- `timeline`: ECS components that model clips/effects (`TimelineElement`, `Renderable`, `Properties`, etc.) plus helper types like `TimelineSpan` and `Playhead` used in [[Timeline Model]].
- `render`: lightweight `RawImage` wrapper with helpers for compositing until the GPU pipeline in [[Rendering Overview]] takes over.
- `util::error`: shared error type (`LunarisError`) and aliases (`NResult`, `Result`) referenced in [[Reliability and Recovery]].
- `consts`: runtime-tunable constants (e.g. ticks-per-second `tps()`).
- Re-exports: egui, parking_lot—so plugins rely on the host versions without mismatched dependencies.

## Extension Points
- Register additional systems via `inventory::submit!(SystemRegistration { ... })`.
- Use `PluginContext::world` to insert Bevy resources/events or query ECS data.
- Submit jobs via `ctx.orch.submit_job_boxed` / `submit_async_boxed` with priority hints.

## Conventions
- Return `LunarisError` for recoverable failures; avoid panics in release builds.
- Keep long-running work off the main thread; delegate to the [[Orchestrator]].
- Share plugin state using the `export_plugin!` macro’s `Arc<RwLock<T>>` wrapper when both GUI and background contexts need access.
