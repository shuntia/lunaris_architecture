# Data Storage & Persistence

Project persistence lives in the core ECS world today, but long-term plans add explicit storage layers to keep Lunaris crash-resilient and deterministic.

## Current Behaviour
- Project state exists entirely inside the Bevy `World`, populated with components/resources managed by plugins (see [[Core Overview]] and [[Plugin System]]).
- Media assets are referenced by path; proxy generation and caching happen in plugins that write to workspace-specific directories.
- No formal autosave yet—state survives only until the process ends (tracked as a gap in [[Reliability and Recovery]]).

## Roadmap
- **Autosave snapshots**: periodic serialisation of the ECS world to disk, paired with transaction logs so restart can replay edits.
- **Content-addressed caches**: derived from node parameters, media hashes, and plugin code versions to avoid stale GPU/CPU outputs.
- **Proxy pyramids**: store multi-resolution proxies and choose between them based on timeline zoom and quality targets.
- **Configuration registry**: structured settings files (likely TOML/serde) for orchestrator tuning, plugin capabilities, and UI layouts.

## Implementation Notes
- Snapshots must capture both plugin state and orchestrator queues without breaking determinism.
- Caches should segregate by project ID to prevent collisions between workspaces.
- Storage versioning needs to align with `VERSION_*` constants emitted by `lunaris_core` build scripts.

Keep this page aligned with future commits under `main_repo/tools/` and any new persistence crates.
