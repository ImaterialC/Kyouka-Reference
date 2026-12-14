# Kyouka Stage 4 for v1.0.116

Show which file is downloading, warn before risky actions and report how many bytes arrived. Keep raw files by default and limit optional cleanup to a successful standard download.

This draft rebases the [four deferred changes](./RELEASE_1.0.113_PLAN.md) onto [Beta v1.0.115 at cd97ae0a](https://github.com/ImaterialC/Kyouka-Asset-Explorer-Beta/tree/cd97ae0a71ccf49f789fbb42ab6d36f48358e6c8). The release target is **1.0.116**.

## In scope

### 1. Align Total, DL and Conv

- In `src/progress_telemetry.py`, keep Total monotonic across the batch and preserve Conv. Add defaulted active name, written bytes and expected bytes to `TelemetrySnapshot`. Use the lowest token among matched, unsettled transfers. Remove the batch watermark from DL only.
- Show the active file’s fraction, a shortened name, bytes and `(+N)` other transfers. For unknown sizes show `?` and cap estimated progress at 95%. Reset between files, on cancellation or failure. Show 100% only on clean completion with downloads or when the current file reaches its known size.
- In `src/ui/progress_telemetry.py`, use one expanding bar column and bounded details. Collapse both secondary rows together. In `src/gui.py`, keep batch counts in `_handle_ui_event()` without the per-file percentage.

### 2. Make “Delete raw file after conversion” opt-in

- **Queue Mode always keeps raw files.** This covers Explorer and Metadata selections even when every conversion succeeds. Hide the checkbox in `src/ui/download_right_panel.py` whenever `queue_mode_active` is true. Queue can share the standard panel, so checking `panel_mode` alone is unsafe.
- **Enforce the boundary at dispatch and in the pipeline.** In `src/gui.py`, keep `_download_metadata_queue()` on all bundle content and force cleanup off in its run settings. In `src/dataminer.py`, pass no deletion permission from `download_cdn_assets()` to `_run_pipeline()`, even if the caller supplies a stale true flag. Let `reconcile_queue_after_run()` remove resolved entries from the selection and retain unresolved identities for retry. Neither action deletes files.
- **Standard Filter runs only.** Propose a separate permission for one run, passed from `_start_download()` through `datamine()` after explicit consent. Require enabled, supported conversion. Delta (`_download_delta_selection`), CDB and signatures (G-07), offline Local Converter, CLI and retries get no permission. Check the actual target kind as well as the mode.
- **Settings and presets.** Default `delete_raw_after_convert` to false. A missing or malformed value must stay off. Preserve existing `user_presets.json` recipes and legacy filter defaults. Check `src/config.py`, `src/preset_store.py` and `src/preset_capabilities.py`. Never let `_apply_saved_settings()`, `_apply_saved_preset()`, `_save_current_preset()` or `_push_quick_settings()` grant permission silently.
- **Mode changes and G-12.** Project the control via `_render_download_workspace()` and `apply_capability(..., queue_mode_active=queued)`. Clear any pending consent on entering Queue. Guard callbacks while busy and let `_set_busy(False)` restore the current mode without parking the queue or enabling deletion.
- **Proposed timing.** In `_process_conversion_result()`, record only fresh downloads with verified output, a positive converted count and no errors. Wait for workers, inventory, scans and final writes to succeed. Carry forward preview failures. Cancellation or any worker, inventory or scan error vetoes cleanup, even after positive output. Recheck raw identity and cancellation before removal. Keep skipped, zero-output and retry-dependent inputs. Leave the existing content-profile exclusion policy separate. Warn on unlink failure and preserve retry filters, literal flags and profiles.
- **Regression case.** Start with a checked Filter option, switch to Queue and convert two exact targets. Assert both raw files are byte-identical to their downloads and both resolved entries leave the queue. Repeat with a stale preset, a failed scan and late cancellation. Check raw retention, unresolved identities and the return to Filter in `test_gui_settings_and_presets.py`, `test_download_handoff.py`, `test_preset_capabilities_and_ui.py` and `test_pipelined_dataminer.py`.

### 3. Warn about risky controls

Use `HoverTooltip` and existing injected tooltip callbacks. Lead with ⚠️ and state the consequence. Cover both download mode selectors, raw deletion, CDB bypass and overwrite, local overwrite, reset, preset deletion, clearing failures or Queue, and Cancel. Distinguish clearing selections from deleting files. Test normal tips separately. Proposed red text `#991B1B` on `#FFF5F5` gives 7.77:1 against the WCAG AA minimum of 4.5:1.

### 4. Compact the completion dialog and restore two animations

| Little Lyrical grid | Left | Center | Right |
| --- | --- | --- | --- |
| Top | Downloaded | Converted | Total Size |
| Bottom | Skipped | Failed DL | Failed Conv |

- Add `DatamineSummary.downloaded_bytes = 0`. Count actual committed bytes once in `_handle_download_result()` for `downloaded` only, before cleanup. Sum in `retry_failed().merge_summary` and `_merge_download_summaries()`. Show two decimals in MB, switching to GB above 1,000 MB using 1,024-based units. Put filtered counts beside duration.
- Both Beta GIFs currently share one 240×130, 26-frame, 429,614-byte blob. Keep `assets/Done2.gif`. Optimize a copy of [Done1.gif](./Done1.gif) (498×270, 52 frames, 3,649,488 bytes) for Beta. Propose 240×130, 2–40 frames and ≤512,000 bytes each. Preserve aspect ratio, loop timing and motion by combining dropped frame delays. Check both animations visually and assert distinct content.
- In `src/ui/completion_dialog.py`, center a snug banner. Replace existing `pack()` layout with `grid()`. Reserve actions and scroll long CDB details. Keep the DPI cap and explicit `gif_path` override. Choose once per dialog with injectable randomness. On missing or corrupt data try the other GIF, then show text only. Release frames and timers on close.

## Release checks

- Keep `src/ui/` independent of `src/gui.py` and use only `grid()` for affected layouts. Check actual bar edges, warnings, Queue transitions, CDB isolation, busy locks and visible dialog actions at **980×680 and 150% DPI**.
- Extend telemetry, settings migration, preset, handoff, pipeline, reliability, CDB and popup/tray tests. Include parallel retries, late cancellation, partial errors, byte totals and forced GIF fallbacks. Run the full suite and compile/import checks, then verify Windows and Ubuntu CI on the exact PR and merged heads.
- Target one Beta PR for **1.0.116**. Recheck live main before promotion. Update `src/__init__.py`, `README.md`, `LEDGER.md`, `IMPLEMENTATION_STATUS.md`, `docs/ledger/DELTA_AND_GUI.md` and `docs/ledger/DOWNLOAD_PIPELINE.md` together. This reference draft consumes no patch.

## Open questions

- For standard Filter downloads, should the checkbox reset after each run, or should settings and presets remember the preference and ask for confirmation before each cleanup-enabled run? Queue always keeps raw files either way.
