# UI Shell

Lunaris uses `eframe` + `egui` with `egui_tiles` for a dockable interface. The UI is optional—the application can be compiled with `--features headless` (see [[CLI & Headless Workflows]]) to run without GUI components.

## Structure
- `LunarisApp` owns an `egui_tiles::Tree` whose panes correspond to GUI plugins created via [[Plugin System]].
- Each GUI plugin implements `Gui::ui` and renders into its pane; multiple tabs reuse the same plugin instance thanks to the adapters described in [[Plugin Manager]].
- Top-level menus (`File`, `Tabs`, etc.) are provided by the host. Plugins can extend them through `register_menu` hooks documented in [[lunaris_api]].

## Behaviour
- Layout state is rebuilt at startup using every discovered GUI plugin. Users can add/remove tabs at runtime via the `+` tab menu.
- Input handling (scroll, zoom, drag) is delegated to plugin UIs—e.g. the timeline plugin outlined in [[Timeline Model]].
- Closing the viewport triggers `orchestrator.join_foreground()` so outstanding foreground jobs finish cleanly before the app exits.

## Roadmap
- Decouple UI framerate from engine framerate to avoid slowdowns on heavy scenes.
- Provide custom GPU widgets for the timeline and viewer while continuing to rely on egui for docking/tooling.
- Localise user-facing strings (JP/EN) by mapping structured error codes from [[Reliability and Recovery]] to translated text.
