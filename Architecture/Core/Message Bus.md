# Message & Event Bus

Lunaris relies on Bevy ECS events (`Events<T>`) and resources instead of a bespoke message bus. The roadmap calls for typed channels that cover edits, transport controls, cache invalidation, and plugin orchestration.

## Current State
- Plugins can insert/register their own `Events<T>` resources in `init` and publish events during `update_world`, as outlined in [[Plugin System]].
- The [[Orchestrator]] provides async job submission, which pairs nicely with events for request/response workflows.
- UI plugins react to the same resources as headless workflows, keeping [[Timeline Model]] updates deterministic.

## Planned Layers
- **Edit log**: record timeline diffs and command history so the engine can replay/persist operations (see [[Reliability and Recovery]]).
- **Transport events**: standardise play/pause/seek signals for both UI and CLI scenarios.
- **Cache invalidation**: broadcast dirty spans whenever media or node parameters change, enabling incremental recompute in [[Rendering Overview]].
- **Plugin control plane**: capability-aware channels so the host can suspend, throttle, or sandbox plugins dynamically.

## Implementation Notes
- Prefer `Events<T>` / `EventWriter<T>` over ad-hoc channels to benefit from Bevy change detection and frame-based draining.
- For cross-thread delivery, use the [[Orchestrator]] to spawn async tasks that feed events back into the main world on the next frame.
