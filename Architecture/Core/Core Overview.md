# Core Overview

The core crate (`lunaris_core`) is the host runtime. It bootstraps the ECS world, starts the job orchestrator, discovers statically linked plugins, and drives both the headless and GUI experiences. The design keeps the core lean—close to a microkernel—while pushing domain logic into plugins.

## Responsibilities
- **World ownership**: initialise the Bevy `World`, register shared resources, and expose them via `PluginContext` to every plugin.
- **Plugin lifecycle**: discover `PluginRegistration` / `GuiRegistration` entries via `inventory`, instantiate once, then drive `init`, `update_world`, `report`, `reset`, and `shutdown` hooks (see [[Plugin System]]).
- **Job orchestration**: host the [[Orchestrator]] (priority-aware worker pool + Tokio runtime) responsible for foreground, frame-critical, and background work.
- **UI shell**: when not headless, create the egui/eframe shell, manage tiled layouts, and route GUI plugins into panes (see [[UI Shell]]).
- **Headless operation**: reuse the same orchestrator for CLI/automation jobs without touching UI-specific code paths.
- **Telemetry and recovery**: centralise logging, coloured diagnostics, signal hooks, and other surfaces covered in [[Diagnostics & Tooling]] and [[Reliability and Recovery]].

## Architectural Goals
- Deterministic execution: edits arrive as diffs, and job ordering stays explicit through priorities and ECS schedules.
- Crash tolerance: allocator choice (`MiMalloc`), signal hooks, and future autosave/event logging guard against fatal plugin failures.
- Replaceable subsystems: rendering, timeline logic, storage, and IO live in plugins or auxiliary crates that can be swapped at will.

Continue with [[Core System Schedule]] for the frame loop, or jump to [[Reliability and Recovery]] for planned safeguards.
