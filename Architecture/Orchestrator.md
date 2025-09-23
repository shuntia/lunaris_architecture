# Orchestrator

The orchestrator lives in `lunaris_core::orchestrator`. It replaces Rayon with a custom priority-aware scheduler that routes work across dedicated thread pools plus a Tokio runtime.

## Thread Pools
- **Default queue**: handles `Immediate`, `Normal`, and `Deferred` jobs through a `PriorityQueues` structure.
- **Frame queue**: bounded `ArrayQueue` sized for frame-critical work (`Priority::VideoFrame`). Workers block on a condvar when the queue is empty.
- **Background queue**: stores `Priority::Background` jobs that can run without blocking shutdown.
- **Async runtime**: a multi-threaded Tokio `Runtime` executes `AsyncJob`s. Completion decrements the same counters used by sync work so joins stay accurate.

## Join Semantics
- `join_foreground` waits for all foreground counters (default + frame) to hit zero.
- `join_all` also waits for background jobs; used primarily for controlled shutdown scenarios (see [[Reliability and Recovery]]).
- Atomic counters plus a shared `Condvar` provide efficient wake-ups when queues drain.

## Reconfiguration
`set_threads(default, frame, background)` rebuilds worker threads with new counts. It stops existing workers, waits for them to join, and respawns using `SchedulerConfig` while keeping the async runtime intact.

## Observability
`Orchestrator::profile()` exposes queue lengths and worker counts. The Profiler plugin surfaces these numbers (`immediate`, `normal`, `deferred`, `frame`, `running_tasks`) inside [[Diagnostics & Tooling]].

## Usage Guidelines for Plugins
- Submit expensive CPU work with `ctx.orch.submit_job_boxed` and mark GUI-sensitive tasks as `Priority::Immediate` or `Priority::VideoFrame`.
- Use `submit_async_boxed` for IO-heavy or long-running async tasks.
- Avoid blocking threads that belong to the orchestrator or the UI; schedule from [[Plugin System]] hooks and honour future cancellation tokens.

Tie this back to [[Core System Schedule]] for where the orchestrator runs in the frame loop.
