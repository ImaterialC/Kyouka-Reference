# Kyouka Stage 4 for v1.0.116

Show which file is downloading, warn before risky actions and report how many bytes arrived. Keep raw files by default and limit optional cleanup to a successful standard download.

This draft rebases the [four deferred changes](./RELEASE_1.0.113_PLAN.md) onto [Beta v1.0.115 at cd97ae0a](https://github.com/ImaterialC/Kyouka-Asset-Explorer-Beta/tree/cd97ae0a71ccf49f789fbb42ab6d36f48358e6c8). The release target is **1.0.116**.

## In scope

### 1. Align Total, DL and Conv

- In `src/progress_telemetry.py`, keep Total monotonic across the batch and preserve Conv. Add defaulted active name, written bytes and expected bytes to `TelemetrySnapshot`. Use the lowest token among matched, unsettled transfers. Remove the batch watermark from DL only.
- Show the active file’s fraction, a shortened name, bytes and `(+N)` other transfers. For unknown sizes show `?` and cap estimated progress at 95%. Reset between files, on cancellation or failure. Show 100% only on clean completion with downloads or when the current file reaches its known size.
- In `src/ui/progress_telemetry.py`, use one expanding bar column and bounded details. Collapse both secondary rows together. In `src/gui.py`, keep batch counts in `_handle_ui_event()` without the per-file percentage.

### 2. Make “Delete raw file after conversion” opt-in

- Default `delete_raw_after_convert` to false. Preserve old `user_presets.json` recipes, filters and unknown fields. Treat missing or malformed flags as off. Use `_apply_saved_settings()`, `_apply_saved_preset()`, `_save_current_preset()` and quick settings sync. A saved preference alone must never authorize deletion.
- Project the checkbox through `_render_download_workspace()` and `apply_capability(..., queue_mode_active=queued)`. Require enabled, supported conversion. Respect G-12 during callbacks and restore state via `_set_busy(False)` without disturbing Queue reconciliation.
- **Proposed boundary.** Only an explicit standard Filter run through `_start_download() → datamine() → _run_pipeline()` can authorize cleanup. Keep raw files in Queue, Delta (`_download_delta_selection`), CDB including signatures (G-07), offline Local Converter, CLI and retries. Enforce this in the backend even with stale settings.
- **Proposed timing.** Record eligible paths during conversion. Wait for workers, inventory, scans and final writes to succeed before cleanup. Cancellation or any worker, inventory or scan error vetoes cleanup, even after positive output. Require a fresh download, positive converted count, verified output and unchanged raw identity. Keep skipped, filtered, zero-output and retry-dependent inputs. Warn on unlink failure. Preserve retry filters, literal flags and profiles.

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

- Should a successful Download Queue conversion always keep its raw file, or may a separate, explicit Queue opt-in authorize cleanup? Queue can use the standard panel while running a separate exact-target workflow.
