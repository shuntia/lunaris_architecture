# CLI & Headless Workflows

Lunaris prioritises headless operation so automated pipelines can reuse the same engine the GUI uses.

## Entry Points
- `cargo run -p lunaris_core --features headless` (or `just run` shortcuts) launches the core without egui, enabling scripted workflows.
- Future dedicated CLI (planned) will expose commands like:
  - `lunaris project load <file>`
  - `lunaris timeline render --range 00:00:00-00:00:10`
  - `lunaris export --preset prores`

## Automation Goals
- Deterministic renders suitable for CI by replaying edit logs (see [[Reliability and Recovery]]).
- Batch jobs queued through the [[Orchestrator]] with explicit priorities.
- Integration hooks for watch folders and render farms via plugin-defined command handlers.

## Current Status
- Headless builds share the same plugin lifecycle; GUI-only plugins are simply omitted because the host never instantiates egui tiles.
- Command-line utilities in `tools/` (e.g. `linker_updater`) help manage build-time tasks.

Track CLI design work in `main_repo/PLANS.md` under “CLI/Headless”.
