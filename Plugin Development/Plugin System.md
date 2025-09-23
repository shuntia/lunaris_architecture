# Plugin System

Lunaris ships with a statically linked plugin model. Every plugin crate lives inside the workspace (`plugins/<group>/<crate>`), gets built alongside the host, and is pulled into the final binary by the `linker` crate. The runtime discovers plugins via `inventory` and instantiates them during startup.

## Registration Flow
- Implement `Plugin` or `Gui` from [[lunaris_api]].
- Use `export_plugin!` to wrap your type in an `Arc<RwLock<T>>`, submit a `PluginRegistration`, and optionally a `GuiRegistration`.
- The host (`lunaris_core::app::LunarisApp`) iterates GUI registrations first to build [[UI Shell]] panes, then core plugins for background logic (see [[Plugin Manager]]).
- The `linker` crate scans `plugins/` and emits re-export stubs so the linker keeps every plugin object in the binary. Run `cargo run -p linker_updater` after adding/removing crates (covered in [[Build & Tooling]]).

## Runtime Surface
- `PluginContext` provides the ECS `World` and the [[Orchestrator]] via `DynOrchestrator`.
- Lifecycle hooks: `new`, `init`, `update_world`, `report`, `shutdown`, `reset`, and optional `register_menu` for egui integration.
- GUI plugins implement `Gui::ui` to render inside `egui_tiles`; multiple panes share the same instance thanks to macro-generated adapters.
- `SystemContributor` registrations let plugins install ECS systems/resources during startup.

## Capabilities & Future Work
- Capability declarations (GPU, disk, network) will become mandatory once enforcement lands (tracked in [[Performance Roadmap]]).
- Sandbox/remote execution (WASM/WASI or out-of-process) ties into [[Reliability and Recovery]].
- Deterministic behaviour is critical: schedule heavy work through the [[Orchestrator]] instead of blocking `update_world`.

## Practical Notes
- Keep plugin crates lightweight; share utilities via [[lunaris_api]] or helper crates.
- Write tests with feature flags to isolate heavy systems.
- Document plugin requirements (assets, licenses) for downstream packagers and link back to [[PRECAUTION]].
