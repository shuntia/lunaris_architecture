# Creating a Plugin

Use this walkthrough when scaffolding a new plugin crate. Cross-reference [[Plugin System]] and [[Build & Tooling]] for details.

## 1. Scaffold the crate
- Place the crate under `plugins/<group>/<name>` inside the workspace.
- Add a `Cargo.toml` that depends on [[lunaris_api]], `inventory`, and any other requirements. Example snippet:
  ```toml
  [dependencies]
  lunaris_api = { path = "../../../lunaris_api" }
  inventory = "0.3"
  ```
- Implement `lib.rs` with your plugin type and call `export_plugin!(MyPlugin, [Gui])` if you expose UI.

## 2. Implement the trait surface
- Use `Plugin::init` to insert ECS resources/events or kick off orchestrator jobs.
- Keep `update_world` short; schedule heavy work through `ctx.orch.submit_job_boxed` / `submit_async_boxed` on the [[Orchestrator]].
- Populate `report` with health info and `reset` with recovery logic aligned with [[Reliability and Recovery]].
- GUI plugins implement `Gui::ui`, using `ctx.world` for ECS access and rendering inside the [[UI Shell]].

## 3. Register systems (optional)
Implement `SystemContributor` and submit it via `inventory` if the plugin needs to register Bevy systems outside the UI loop.

## 4. Link the crate
Run the linker updater so the `linker` crate re-exports your plugin:
```bash
cargo run -p linker_updater -- linker/Cargo.toml plugins
```
(See [[Build & Tooling]] for context.)

## 5. Validate
- `cargo check` at the workspace root ensures it compiles.
- `just run` or `cargo run -p lunaris_core` should reveal your plugin in the tab picker if it implements `Gui`.
- Exercise the plugin while watching the Profiler (documented in [[Diagnostics & Tooling]]) to observe orchestrator queues.

## Guidelines
- Design for determinism—avoid random seeds without explicit configuration.
- Do not block inside `update_world`; offload to the [[Orchestrator]].
- Document required assets or capabilities in the crate README and flag licensing implications per [[PRECAUTION]].
