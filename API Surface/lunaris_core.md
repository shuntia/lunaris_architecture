# `lunaris_core`

Key entry points for the host application. Pair this with [[Core Overview]] and [[Core System Schedule]].

- `main`: configures logging, installs signal handlers, initialises the app, and runs the eframe shell. Uses `MiMalloc` as the global allocator to reduce fragmentation.
- `app::LunarisApp`: owns the ECS `World`, [[Orchestrator]], and plugin slab. Implements `eframe::App::update` to drive plugin updates and render GUI tiles described in [[UI Shell]].
- `orchestrator`: exposes the [[Orchestrator]] wrapper and the underlying `WorkerPool` scheduler.
- `plugin`: host-side adapters (`PluginNode`, `CorePluginNode`, `GuiPluginNode`) bridging to [[lunaris_api]] traits (see [[Plugin Manager]]).
- `logging`: `init_log_global` installs a `tracing` subscriber with ANSI-aware formatting; documented under [[Diagnostics & Tooling]].
- `signals`: registers POSIX signal handlers (SIGINT/SIGABRT) and surfaces errors via native-dialog notifications feeding into [[Reliability and Recovery]].

## Feature Flags
- `headless`: compiles out egui/eframe dependencies so CLI workflows (see [[CLI & Headless Workflows]]) can run without GUI components.

## Supporting Modules
- `consts`: exposes build-time version info plus runtime flags (`HEADLESS`, `TPS`).
- `oops`: helper for desktop notifications/dialogs on fatal errors.
- `dispatcher`: placeholder for future ECS scheduling utilities.
