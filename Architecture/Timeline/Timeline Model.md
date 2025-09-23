# Timeline Model

This section describes the data model and UI behaviour provided by the timeline plugin (`plugins/core/timeline`). The plugin relies on ECS components exposed by [[lunaris_api]] and renders its interface through the [[UI Shell]].

## ECS Components
- `TimelineElement`: identifies clips or effects placed on tracks. Stores `track_num` and a `TimelineSpan` defining start/end ticks.
- `Properties`: key-value store for plugin-defined metadata (strings, integers, curves, entities, paths).
- `Renderable`: caches the last render result (`Result<RawImage>`) to support incremental redraws.
- `BindTo`: links helper entities back to their owner (e.g. keyframe handles).
- `Playhead`: tracked as a resource; the timeline UI mutates its `current` tick when scrubbing.

## Timebase
- `lunaris_api::consts::tps()` exposes ticks-per-second. The timeline plugin uses it to derive zoom levels and convert scroll/drag distances.
- Zooming adjusts `ticks_per_px`; panning changes `scroll_x_ticks` / `scroll_y_px` inside `TimelineUiState`.

## Rendering Flow
1. Remove `TimelineUiState` from the world each frame, mutate locally, and reinsert after drawing to avoid borrow conflicts.
2. Layout sections: top ruler, left track gutter, central canvas, bottom controls.
3. Iterate entities with `TimelineElement` to paint clips by projecting spans into pixel coordinates.
4. Render the playhead as a vertical stroke across ruler+canvas. Clicking the ruler updates the playhead tick and the shared `Playhead` resource.

## Interaction Patterns
- **Scroll wheel**: vertical scroll; `Shift+wheel` pans horizontally; `Ctrl+wheel` zooms around the cursor.
- **Middle-drag**: pans both axes by adjusting the scroll offsets.
- **Selection roadmap**: `TimelineUiState.selection` will back multi-clip selection as the model grows.
- **Future work**: schedule proxy prerenders via the [[Orchestrator]], integrate edit diff logs from [[Reliability and Recovery]], and expose keyframe editors in companion panes.

Reference implementation: see `main_repo/plugins/core/timeline/src/lib.rs`.
