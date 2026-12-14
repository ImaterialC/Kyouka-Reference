# Kyouka Stage 4 for v1.0.116

Show which file is downloading, warn before risky actions and report how many bytes arrived. Keep raw files by default and limit optional cleanup to one successful standard Filter run at a time. Download Queue always retains the raw files.

This draft rebases the [four deferred changes](./RELEASE_1.0.113_PLAN.md) onto [Beta v1.0.115 at cd97ae0a](https://github.com/ImaterialC/Kyouka-Asset-Explorer-Beta/tree/cd97ae0a71ccf49f789fbb42ab6d36f48358e6c8). The release target is **1.0.116**.

## In scope

### 1. Align Total, DL and Conv

- In `src/progress_telemetry.py`, keep Total monotonic across the batch and preserve Conv. Add defaulted active name, written bytes and expected bytes to `TelemetrySnapshot`. Use the lowest token among matched, unsettled transfers. Remove the batch watermark from DL only.
- Show the active file’s fraction, a shortened name, bytes and `(+N)` other transfers. For unknown sizes show `?` and cap estimated progress at 95%. Reset between files, on cancellation or failure. Show 100% only on clean completion with downloads or when the current file reaches its known size.
- In `src/ui/progress_telemetry.py`, use one expanding bar column and bounded details. Collapse both secondary rows together. In `src/gui.py`, keep batch counts in `_handle_ui_event()` without the per-file percentage.

### 2. Make “Delete raw file after conversion” opt-in

**Reset after every run.** The checkbox starts unchecked. Checking it authorizes only the next eligible standard Filter run. A second run with identical targets must keep the raw files unless the user checks it again.

| Entry point | Effective behavior |
| --- | --- |
| Standard Filter with supported conversion enabled | Allow a fresh opt-in for this run only. |
| Download Queue from Explorer or Metadata | Always retain raw files, including after successful conversion. Hide the checkbox. |
| Delta, CDB and signatures (G-07), offline Local Converter, CLI and retries | Never grant cleanup permission. Preserve existing processing and recovery behavior. |

**Proposed wiring in `src/gui.py` and `src/ui/download_right_panel.py`**

- Keep the checkbox in a transient Tk variable. Use `_render_download_workspace()` and `apply_capability(..., queue_mode_active=queued)` to project availability. Clear it on entry to Queue, loss of conversion eligibility, replacement of the active target or application of a saved preset. A highlighted preset alone does not change the applied target.
- In `_start_download()`, check the mode, actual target and sanitized settings from `_settings_for_current_target()`. After validation and any required confirmation, capture the choice in a local boolean and immediately clear the checkbox on the Tk thread before `_run_in_background()`. Pass the captured value only to this task. Never read widgets in the worker.
- Respect the G-12 busy lock. A startup exception, cancellation, worker failure or successful finish must leave the next run unchecked. Clear before dispatch because both terminal paths in `_handle_ui_event()` call `_set_busy(False)` before callbacks. Restoring widget availability must never restore consent.
- Keep the choice out of `RuntimeSettings`, `_push_quick_settings()`, `_save_current_preset()` and retry records. Ignore any stray `delete_raw_after_convert` field on load. Neither `_apply_saved_settings()` nor `_apply_saved_preset()` may arm the control. No schema migration is needed in `src/config.py` or `src/preset_store.py`. Preserve legacy `user_presets.json` filters, literal flags, profiles and defaults.
- Keep `_download_metadata_queue()` on all bundle content. Queue shares the standard panel and takes a separate path through `download_cdn_assets()`. Leave cleanup disabled there and in `_download_delta_selection()`, `_start_local_convert()` and `retry_failed()`. Let `reconcile_queue_after_run()` remove resolved entries from the selection while retaining unresolved identities for retry.

**Proposed cleanup in `src/dataminer.py`**

- Pass a keyword-only `delete_raw_after_convert=False` from `datamine()` to `_run_pipeline()`. Only the eligible standard GUI task may supply true. Reject CDB and unsupported kinds independently of the GUI. Preserve normal capability sanitization in `src/preset_capabilities.py`.
- In `_process_conversion_result()`, record bounded candidate metadata only. Require a fresh download, positive converted count, verified output and no worker errors. Keep skipped, zero-output and retry-dependent inputs. Leave the existing content-profile exclusion policy separate.
- Defer deletion until all workers finish, the index and failure records are saved and the final cancellation check passes. Carry forward preview failures. Cancellation, worker errors, broken pools, inventory or scan failures, or uncertain final writes veto cleanup even after positive output. Recheck raw identity and cancellation before removal. Warn on unlink failure without changing successful conversion counts.

**Regression cases**

- Run the same standard download twice with fresh downloads both times. Opt in only for the first. Verify that only the first can remove a raw file. Repeat after cancellation, startup error, worker failure, zero output, late scan failure, preset reload and application restart. Assert the setting never appears in newly saved settings or presets.
- Check the option in Filter, switch to Queue and convert two exact targets. Verify both raw files match their original bytes and both resolved entries leave the queue. Repeat with stale settings, a failed scan and late cancellation. Verify unresolved identities remain retryable and returning to Filter leaves the box unchecked.
- Cover these paths in `test_gui_settings_and_presets.py`, `test_download_handoff.py`, `test_preset_capabilities_and_ui.py`, `test_pipelined_dataminer.py` and `test_download_reliability.py`.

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

None remain on scope or deletion behavior. The wiring, palette and GIF budget above are implementation proposals.
