# Rendering Overview

Rendering currently lives in plugins, but the long-term plan is a GPU-first, DAG-driven pipeline implemented with wgpu. Each render pass is a node in a directed acyclic graph; edges express resource dependencies so only the affected portions of the graph recompute after an edit.

## Goals
- Express compositing, colour, and effects as graph nodes so we can diff and reuse results per node.
- Drive colour-sensitive work in linear float space with OCIO/ACES integration (see [[Performance Roadmap]]).
- Recompute only dirty regions/spans whenever the [[Timeline Model]] changes, propagating dirtiness through the DAG.
- Keep decode surfaces on the GPU (NVDEC, VA-API, VideoToolbox, etc.) to avoid round-trips.
- Generate automatic proxies (full/half/quarter resolution, bit-depth reductions) and swap transparently based on zoom/quality.

## Current Status
- Rendering nodes are authored as plugins that operate on ECS components and schedule work via the [[Orchestrator]].
- `RawImage` (from [[lunaris_api]]) acts as a placeholder for frame data; GPU textures and DAG node outputs will replace it as the pipeline matures.

## Roadmap
- Build a minimal render graph with pass fusion, persistent pipelines, and descriptor pools.
- Implement tile/region-of-interest rendering for the timeline viewer inside the [[UI Shell]].
- Track textures/buffers with strict lifetime management and content-addressed caches tied into [[Reliability and Recovery]].
- Surface metrics (frame time, cache hits, node recompute counts) through [[Diagnostics & Tooling]] and future HUD instrumentation.
