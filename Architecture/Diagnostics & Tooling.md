# Diagnostics & Tooling

Diagnostics currently ship as plugins (notably [[Plugin System|Profiler]]) and as host utilities (logging, signal handling). The goal is to give developers high-privilege tools without coupling them tightly to the core runtime.

## Today
- The Profiler plugin reads orchestrator metrics (`OrchestratorProfile`) and displays FPS, queue depths, and job controls supplied by the [[Orchestrator]].
- Structured logging is handled by `tracing` with a custom formatter. ANSI output respects `NO_COLOR`, `CLICOLOR`, and the `LUNARIS_COLOR` override.
- Signal hooks (SIGINT/SIGABRT) emit dialogs and attempt safe teardown, feeding into [[Reliability and Recovery]].

## Upcoming
- A dedicated “rescue” mode (`lunaris --rescue`) that loads only diagnostics plugins and recovery tooling.
- Crash reporting that captures `LunarisError` details and offers autosave/restoration paths.
- Integration with tracing subscribers for GPU/CPU spans, plus the ability to export trace captures for offline analysis.

Diagnostics evolve alongside the job orchestrator and autosave systems, helping enforce the project value of “never make it crash.”
