# Performance Roadmap

Derived from `main_repo/PLANS.md` and current implementations.

## Scheduling & Concurrency
- Replace coarse mutexes with lock-free or bounded MPMC queues for hot paths (partially done via `crossbeam_queue::ArrayQueue`).
- Maintain separate executor pools: frame-critical, default, IO, and background within the [[Orchestrator]]. Implement task aging to avoid starvation.
- Provide admission-control metrics (queue depth, wait time) so the [[UI Shell]] and [[CLI & Headless Workflows]] can react to backpressure.
- Support cooperative cancellation tokens and frame budgets to keep interactive work responsive; ties into [[Reliability and Recovery]].

## Media Pipeline
- Ingest/decode stages prefetch data and lean on hardware decoders (NVDEC, VideoToolbox, VA-API). Keep surfaces on the GPU when possible.
- Rendering nodes target a minimal wgpu render graph with aggressive caching and dirty-span recompute (see [[Rendering Overview]]).
- Proxy media is generated automatically with tiered resolutions/bit depths; swap transparently based on [[Timeline Model]] zoom and quality settings.

## GPU Discipline
- Use persistent pipelines, descriptor pools, and command buffer reuse to limit driver overhead.
- Region-of-interest rendering (tiles) for timeline previews; cache intermediates via content-addressed keys.
- Offload colour grading and LUT work to compute shaders and keep conversions in linear colour space.

## Audio Engine
- Dedicated real-time thread with lock-free ring buffers and zero allocations in callbacks.
- High-quality resampling/time-stretch (phase vocoder/WSOLA) with SIMD acceleration and precise A/V sync primitives.

## Determinism & Testing
- Golden-frame tests for render nodes and scenario replay harnesses for timeline diffs.
- Stable system ordering and seeded RNGs to guarantee reproducibility.
- Tracing spans across CPU/GPU and CLI commands to dump render graphs for inspection (integrated with [[Diagnostics & Tooling]]).

## Tooling
- Split crates to reduce rebuilds; use `sccache` and fast linkers (`lld`, `mold`).
- Feature-gate expensive subsystems for lightweight preview builds.
- Surface worker instrumentation through the Profiler plugin and future HUD tooling.
