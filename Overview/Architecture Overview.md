# Architecture Overview

Lunaris is a headless-first, deterministic video platform. The runtime is divided into a lean core, a shared API crate, and a constellation of statically linked plugins. Start here before diving into specialised notes.

## Layers at a Glance
- **[[Core Overview]]** — bootstraps the Bevy ECS world, job orchestrator, and plugin lifecycle.
- **[[lunaris_api]]** — shared SDK consumed by every plugin; exposes timeline components, job scheduling, and error types.
- **[[Plugin System]]** — statically linked crates discovered through `inventory`, capable of providing UI, rendering, diagnostics, and more.
- **[[Orchestrator]]** — priority-aware worker pool plus Tokio runtime handling CPU and async workloads.
- **[[Timeline Model]]**, **[[Rendering Overview]]**, and **[[Data Storage & Persistence]]** — describe the media pipeline and persistence layers.

## Execution Flow
1. `lunaris_core` starts by initialising logging, signal hooks, and the [[Orchestrator]].
2. Plugins (both GUI and non-GUI) are instantiated via `inventory` and receive `init` with a `PluginContext` pointing to the shared ECS world.
3. Each frame, the core calls `update_world` on every plugin, then renders GUI panes when the application is not headless. Heavy work is delegated to the executor.
4. Autosave, diff logs, and recovery features (see [[Reliability and Recovery]]) will build on this deterministic loop.

## Design Principles
- Deterministic scheduling and diff-based edits for reproducible exports.
- Crash tolerance through structured errors, watchdogs, and planned autosave snapshots.
- Replaceable subsystems: rendering, timeline, diagnostics, storage, and automation live in plugins or feature crates.
- Cross-platform portability driven by Rust, Bevy ECS, wgpu, Tokio, and egui.

Continue with [[General Information]] for project values, or jump to [[Performance Roadmap]] to see upcoming optimisation work.
