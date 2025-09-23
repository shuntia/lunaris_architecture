# Core System Schedule

This note captures what the core crate does every frame and how it organises systems around the Bevy ECS world.

## Boot Sequence
1. Initialise logging (`tracing` formatter + coloured output) and install signal handlers (see [[Diagnostics & Tooling]]).
2. Construct the [[Orchestrator]] with a worker pool sized from `available_parallelism`.
3. Create a fresh ECS `World` and insert base resources (autosave, project metadata, caches live on the roadmap in [[Reliability and Recovery]]).
4. Iterate `inventory::iter::<GuiRegistration>` and `PluginRegistration` to create plugin instances and call `init` on each with a `PluginContext` (details in [[Plugin System]]).
5. Build the initial egui tile tree using all GUI plugins so the UI opens with a tab per plugin.

## Frame Loop
- Each frame, clone plugin indices and call `update_world` on every plugin. Plugins should:
  - mutate the ECS world, emit events, schedule orchestrator jobs, or enqueue rendering tasks;
  - avoid long blocking operations—push heavy work through `ctx.orch`.
- After plugin updates, the UI path (non-headless builds) renders egui:
  - `egui_tiles` delegates panes to `Gui::ui` implementations (see [[UI Shell]]);
  - top-level menus allow spawning extra plugin tabs and orchestrator controls.
- The [[Orchestrator]] runs jobs on background threads in parallel with the UI, respecting priority queues.

## Shutdown
- When the viewport closes (or `Drop` runs), call `orchestrator.join_foreground()` to wait for outstanding foreground work.
- Future releases will route `shutdown` hooks and autosave clean-up through [[Reliability and Recovery]].

## Roadmap
- Persist the ECS world periodically (autosave snapshots + diff log) for restart replay.
- Attach deterministic system sets for the media pipeline (Ingest → Decode → GraphEval → Composite → Output → Persist).
- Surface orchestrator metrics in HUD/CLI tooling so automation scripts can react to queue state.
