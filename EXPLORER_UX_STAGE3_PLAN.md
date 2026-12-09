# Explorer UX Overhaul — Stage 3 Implementation Plan (`v1.0.115`)

**Title:** Explicit `Explorer -> Download` Handoff, `Browse in Explorer` Bridge & Progressive Disclosure (`▸ Advanced Filters`)  
**Target Repository:** `ImaterialC/Kyouka-Asset-Explorer-Beta` (`D:\Kyouka-Asset-Explorer-Beta`)  
**Baseline:** `origin/main` @ `2aa7c55b` (`v1.0.114`, Stage 2 merged; local branch inspected at identical Stage 2 tip `a7c8a7be`) -> **Target Version:** `1.0.115`  
**Prior Stages:**
- Stage 1 (`v1.0.113`, `c3d0ddde`): Headless `IntentResolver`, census-verified Explorer groups, What/Variant chip toolbar, Glossary `Search Aliases`.
- Stage 2 (`v1.0.114`, `2aa7c55b`): Pruned 14-entry non-leaky `PRESETS` catalog, CLI `_compose_preset_extra_filter()`, `describe_filter_scope()` multi-manifest fix, Task-First `F1` Quick Guide.

**Content Boundary:** English-only architecture & UX specification containing module contracts, state transitions, wireframes, widget invariants, and test plans; zero raw Japanese dialogue.

---

## Scope & Non-Negotiable Hard Invariants

1. **Strict `G-07` CDB isolation (defense-in-depth):** `.cdb`/`.sig` files NEVER enter the standard Download Queue, `Preview Queue`, or `UnityPy`. CDB-only Explorer selections route strictly to the isolated `Master Data (CDB)` panel (`_activate_cdb_panel_for_explorer()`). Mixed selections strip `.cdb`/`.sig` with an explicit warning. Validation is enforced at four boundaries: `build_explorer_handoff_plan()`, `explorer_target_to_metadata_match()`, `summarize_download_queue()` / `build_queue_preview_rows()`, and `Dataminer.download_cdn_assets()`.
2. **Strict `G-12` `set_busy` synchronization:** Every new interactive button/control participates in `_set_busy(True/False)` automatically, guards callbacks against `getattr(self, "_busy", False)`, and re-synchronizes live queue & badge state on `_set_busy(False)` so stale pre-run enabled/disabled snapshots never linger.
3. **Non-destructive `user_presets.json` compatibility:** Zero schema changes to `src/preset_store.py`. All existing download, Delta (including legacy `delta_scope != "all"`), and CDB recipes continue loading, applying, saving, and deleting without migration or data loss.
4. **Clean `src/ui/` boundary:** Pure `grid()` / `grid_remove()` (zero `pack()` / `place()`) and zero `src/gui.py` (or `PIL` / `UnityPy`) imports inside `src/ui/download_right_panel.py` and the new headless `src/download_handoff.py`.
5. **`980x680` @ 150% DPI safety:** Zero horizontal clipping or off-screen action buttons at `980x680` under `tk scaling` 150% (`2.0` on 96-DPI baseline). Collapsed standard view fits comfortably without unnecessary scroll; expanding `▸ Advanced Filters` seamlessly activates `SubtreeScrollController` with dynamic wraplengths.
6. **Delta Update & CDB right panels unaffected:** Both `delta_panel` and `cdb_panel` retain their exact layout, options, tooltips, and action buttons. Neither shows `▸ Advanced Filters` or exposes standard Download Queue execution.
7. **Raw datamining & failure-retention anchor:** Original downloaded bytes remain primary; never auto-download on handoff or preset selection; cancelled or partially failed queue runs retain unresolved targets in the queue so they stay visible and retryable.
8. **Version & doc sync:** Bump `1.0.114` -> `1.0.115` across `src/__init__.py`, `README.md`, `LEDGER.md`, `IMPLEMENTATION_STATUS.md`, and `docs/ledger/DELTA_AND_GUI.md`; preserve `QUICK_GUIDE_SECTIONS` strict 1:1 backtick coverage (`15/15` labels, `8` sections / `16` labels, English-only).

---

## 1. Live Wiring Audit — Pain Points Found in Current Source

Direct inspection of `src/gui.py`, `src/ui/download_right_panel.py`, `src/preset_capabilities.py`, and `src/cdn_explorer_tree.py` identified six concrete UX and architectural gaps:

| # | Current Location | Live Defect / Friction | Stage 3 Resolution |
|---|---|---|---|
| 1 | `src/gui.py:2381-2394`, `6177-6282` | Explorer multi-target selections enter `_metadata_download_queue` behind a gray button mislabeled **`Download Metadata (N)`** and log `"Added N exact Metadata target(s)"`. | Rename/re-present as unified **`Download Queue (N)`** with provenance-aware source badge (**`From Explorer`**, **`From Metadata`**, or **`From Explorer & Metadata`**) and prominent right-panel Queue card. |
| 2 | `src/gui.py:2661-2711` | **Split-brain single vs multi Explorer handoff:** 1 checked file overwrites manual regex boxes (`_apply_exact_download_target`), while 2+ checked files go into the queue. Picking 1 file, returning to Explorer, and picking 1 more *silently overwrites* the first file instead of accumulating. | Route **all** standard Explorer handoffs (`single_standard` and `multi_standard`) into the unified Exact Download Queue; keep `_apply_exact_download_target()` for Manifest Browser / Metadata single-target regex transfer. |
| 3 | `src/gui.py:2350-2395`, `9233-9275`, `9679-9736` | **Queue-vs-filter trap (R3):** After sending N files from Explorer, stale `story`/`storydata` regex filters stay visible and primary blue **`Start Download`** / **`Preview Targets`** still target those stale filters instead of the user's Explorer selection! Meanwhile 4 buttons crowd the bottom action bar (`Preview`, `Start Download`, `Download Metadata (0)`, `Clear`). | Introduce an explicit headless **`TargetSourceMode` (`"queue"` vs `"filter"`)**. In `"queue"` mode, primary buttons seamlessly become **`Preview Queue`** and **`Download Queue (N)`**, collapsing the action bar to 2 buttons (zero crowding at `980x680` @ 150% DPI) and eliminating accidental stale-filter downloads. |
| 4 | `src/gui.py:1989-2057`, `2396-2400` | No direct bridge from Download back to Explorer. Worse, Kyouka starts with row `0` (**Delta Update**) selected, so any bridge placed only inside `standard_panel` would be invisible on startup. | Place a compact **`Browse in Explorer…`** button in the Left Pane (`Quick Target Presets`, always visible across Delta/CDB/Standard) plus **`Return to Explorer`** inside the active Queue card. |
| 5 | `src/ui/download_right_panel.py:943-1052` | Raw `RegEx`, `CDN Path`, `Manifest Filter`, `AssetBundle Filter`, `File Filter`, and `Exclude Download Targets` fields sit permanently expanded for everyday users, intimidating beginners and inflating vertical height. | Collapse `filter_box` + `except_box` by default behind a **`▸ Advanced Filters`** toggle bar with a live status badge (preset / custom / invalid / paused-for-queue). |
| 6 | `src/gui.py:2038`, `2231`, `6816-6826`; `src/ui/download_right_panel.py:423-428` | **Two orphaned `StringVar`s + legacy defaults:** `preset_desc_var` (written in 22 places) and `filter_scope_var` (`describe_filter_scope()`) are updated live but have **no visible label** rendering them! Also `download_right_panel.py` still initializes `manifest_filter_var="story"` / `bundle_filter_var="storydata"` (pre-Stage-2 leaky defaults). | Surface `preset_desc_var` inside the compact **Active Target** summary card (collapsed everyday view), surface `filter_scope_var` inside `filter_box` (expanded `▸ Advanced Filters` view), and align default initial filter vars to Stage 2's anchored `^storydata2_assetmanifest$` / `^storydata_\d+\.unity3d$`. |

---

## 2. Clean Architecture & Module Boundaries

### 2.1 New Pure Headless Module: `src/download_handoff.py`

Zero `tkinter`, zero `UnityPy`, zero `src.gui` imports. Owns all Stage 3 state calculations so every transition, badge, capability mapping, and `G-07` check is fast, deterministic, and unit-testable without a display server.

```python
TargetSourceMode = Literal["filter", "queue"]
QueueSourceOrigin = Literal["empty", "explorer", "metadata", "mixed"]
BadgeTone = Literal["muted", "info", "accent", "danger"]
```

#### Data Structures & Pure Functions

1. **`is_cdb_or_sig_match(match: MetadataAssetMatch) -> bool`**
   - Defense-in-depth `G-07` check: returns `True` if `match.kind.casefold() == "cdb"` or any of `match.asset_name`, `match.path`, `match.raw_path` ends with `.cdb` or `.sig` (case-insensitive).

2. **`DownloadQueueSummary` (frozen dataclass) + `summarize_download_queue(items: Sequence[MetadataAssetMatch]) -> DownloadQueueSummary`**
   - Rejects any item failing `is_cdb_or_sig_match()` or with `kind not in {"asset_bundle", "sound", "movie"}` by raising `ValueError` (`G-07`).
   - Classifies provenance from existing `MetadataAssetMatch` fields (zero schema changes):
     - Explorer item iff `"cdn_explorer"` in `match.matched_queries` or `"explorer_selection"` in `match.match_roles`.
     - Otherwise Metadata item.
   - Fields:
     - `count: int`
     - `total_bytes: int`
     - `explorer_count: int`
     - `metadata_count: int`
     - `manifest_count: int` (unique `manifest_name` count)
     - `by_kind: dict[str, int]` (`asset_bundle`, `sound`, `movie`)
     - `sample_names: tuple[str, ...]` (first 3 basenames)
     - `source_origin: QueueSourceOrigin` (`"empty"`, `"explorer"`, `"metadata"`, `"mixed"`)
     - `source_badge: str`: `""`, `"From Explorer"`, `"From Metadata"`, or `"From Explorer & Metadata"`
     - `capability_kind: PresetCapabilityKind`:
       - Only `asset_bundle` -> `PresetCapabilityKind.ASSET_BUNDLE`
       - Only `sound` -> `PresetCapabilityKind.SOUND`
       - Only `movie` -> `PresetCapabilityKind.MOVIE`
       - Mixed or empty -> `PresetCapabilityKind.CUSTOM`
       - **NEVER** returns `CDB` or `DELTA`.
   - Formatting helpers (concise, DPI-safe):
     - `headline() -> str`: e.g. `"Download Queue (5) · 42.8 MiB"`
     - `kind_breakdown() -> str`: e.g. `"3 Unity, 1 Audio, 1 Video"`
     - `sample_summary(max_names: int = 2) -> str`: e.g. `"cutin_103601.usm, vo_cmn_103601.acb (+3 more)"`
     - `action_summary_line() -> str`: e.g. `"Download Queue (5)  |  From Explorer  |  42.8 MiB  |  3 Unity, 1 Audio, 1 Video"`

3. **`build_queue_preview_rows(items: Sequence[MetadataAssetMatch], output_dir: Path | str) -> list[tuple[str, str, str, str]]`**
   - Rejects `.cdb`/`.sig` (`G-07`).
   - Maps each queued `MetadataAssetMatch` into exact `preview_tree` columns `(kind_label, asset_name, resolved_local_path, formatted_size)`:
     - `"asset_bundle"` -> `"AssetBundle (.unity3d)"`
     - `"sound"` -> `"Audio (.acb/.awb)"`
     - `"movie"` -> `"Video (.usm)"`
     - `resolved_local_path` = `str(Path(output_dir) / match.path)` (preserving absolute `match.path` if already absolute).

4. **`AdvancedFilterBadgeState` (frozen dataclass) + `compute_advanced_filter_badge(...) -> AdvancedFilterBadgeState`**
   - Inputs:
     - `manifest_filter: str`, `assetbundle_filter: str`, `file_filter: str`, `except_filter: str`
     - `literal: bool`, `cdn_path_filter: str`
     - `filters_valid: bool`, `validation_error: str = ""`
     - `queue_mode_active: bool = False`
     - `active_preset_kind: Literal["none", "builtin", "saved"] = "none"`
     - `manual_modified: bool = False`
   - Deterministic priority rules:
     1. `not filters_valid` (and not `queue_mode_active`): `tone="danger"`, `is_active=True`, `badge_text="Invalid filter — click to inspect"`.
     2. `queue_mode_active`: `tone="muted"`, `is_active=False`, `badge_text="Inactive while Download Queue is active"`.
     3. Count active clauses: non-empty `manifest`, `assetbundle`, `file`, parsed exclude term count, non-`*` `cdn_path`, `literal=True`.
     4. If zero clauses and `cdn_path == "*"` and `not literal`: `tone="muted"`, `is_active=False`, `badge_text="All CDN (*)"`.
     5. If `manual_modified` or `active_preset_kind == "none"` or `exclude_count > 0` or `literal`: `tone="accent"`, `is_active=True`, concise summary e.g. `"Custom · a/ · 2 filters · Literal"` / `"Active · a/ · 2 filters · 1 excl."`.
     6. If `active_preset_kind == "saved"`: `tone="info"`, `is_active=True`, e.g. `"Saved recipe · a/ · 2 filters"`.
     7. If `active_preset_kind == "builtin"`: `tone="info"`, `is_active=True`, e.g. `"Preset · a/ · 2 filters"`.
   - Helper `format_advanced_toggle_text(expanded: bool) -> str`: `"▾ Advanced Filters"` when expanded, `"▸ Advanced Filters"` when collapsed.

5. **Pure Mode & Drawer Transition Helper: `resolve_download_mode_transition(event, *, current_mode, queue_count, advanced_expanded) -> DownloadModeTransition`**
   - Pure transition table making every GUI event verifiable without Tk:

| Trigger Event | Next `mode` | Next `advanced_expanded` | Queue Preserved? |
|---|---|---|---|
| `queue_added` (`queue_count > 0`) | `"queue"` | `False` (collapse to focus on Queue card) | Yes (accumulated & deduplicated) |
| `queue_resumed` (`queue_count > 0`) | `"queue"` | `False` | Yes |
| `queue_cleared` | `"filter"` | unchanged | Cleared (`0`) |
| `queue_run_finished` (`remaining == 0`) | `"filter"` | unchanged | Cleared (`0`) |
| `queue_run_finished` (`remaining > 0`, fail/cancel) | `"queue"` | `False` | **Retained** (retryable) |
| `preset_selected` (Delta / CDB / Built-in / Saved) | `"filter"` | unchanged | **Parked** (never silently dropped!) |
| `preset_applied` (Built-in / Saved) | `"filter"` | unchanged | Parked |
| `preset_all_cdn_cleared` (`__CUSTOM__`) | `"filter"` | `True` (user wants custom filters) | Parked |
| `exact_target_applied` / `manifest_sent` | `"filter"` | `True` (explicit "Edit Filters" action) | Parked |
| `manual_filter_edit` | `"filter"` | unchanged (already open if user typed) | Parked |
| `validation_error_on_action` | `"filter"` | `True` (reveal red error label!) | Unchanged |
| `user_toggled_drawer` | unchanged | `not advanced_expanded` | Unchanged |

---

### 2.2 Visual Layout & Wireframe (`src/gui.py` + `src/ui/download_right_panel.py`)

#### A. Download Tab Overall Layout (Standard — Everyday Collapsed View)

```text
+----------------------------------+------------------------------------------------------+
| Quick Target Presets             | [Active Target]                                      |
| +------+-----------------------+ |  Story Dialogue Scripts (storydata -> .json)         |
| | CDN  | Target Category       | |  [VERIFIED · 9,541 matching target(s) in 1 exact     |
| +------+-----------------------+ |  manifest(s)] storydata2_assetmanifest. Preview...   |
| |  Δ   | Delta Update — New... | |                                                      |
| |  a/  | Master Data (CDB)     | |  [▸ Advanced Filters]     Preset · a/ · 2 filters    |
| |  a/  | Story Dialogue ...    | |                                                      |
| |  ... | ...                   | | [Filter by Bundle Content]                           |
| +------+-----------------------+ |  Include bundles containing: [All supported     ▾]   |
| [     Browse in Explorer…      ] |  [ ] Strict cache-only: skip bundles not indexed yet |
| [ Save Preset… ][Delete Preset ] |                                                      |
|                                  | [Download Options]                                   |
|                                  |  Existing File Mode: [skip — Skip when size...  ▾]   |
|                                  |  [x] Enable conversion after download                |
|                                  |      [x] Images  [x] Storydata  [x] TextAssets       |
|                                  |      [ ] Spine                                       |
|                                  |  [ ] Flatten extracted output folders                |
|                                  |  [ ] Prefix extracted filenames with bundle name     |
+----------------------------------+------------------------------------------------------+
| Targets  |  Path: a/  |  Manifest: ^storydata2_...  |  Bundle: ^storydata_\d+...        |
| Preview: not generated for these filters  |  Content: All supported                     |
|                                               [ Preview Targets ]  [ Start Download ]   |
+-----------------------------------------------------------------------------------------+
```

#### B. Download Tab — Active Explorer Handoff View (`target_source_mode == "queue"`)

```text
+----------------------------------+------------------------------------------------------+
| Quick Target Presets             | +--------------------------------------------------+ |
| (no row selected; presets stay   | | [From Explorer]   Download Queue (5) · 42.8 MiB  | |
|  clickable anytime — clicking a  | | 3 Unity, 1 Audio, 1 Video — cutin_103601.usm,    | |
|  preset parks the queue safely)  | | vo_cmn_103601.acb (+3 more)                      | |
|                                  | | Exact queued targets (all bundle content incl.). | |
|                                  | | [ Return to Explorer ]           [ Clear Queue ] | |
| [     Browse in Explorer…      ] | +--------------------------------------------------+ |
| [ Save Preset… ][Delete Preset ] |                                                      |
|                                  |  [▸ Advanced Filters]  Inactive while Queue active   |
|                                  |                                                      |
|                                  | [Download Options] (scoped to queue kinds: e.g.      |
|                                  |  ASSET_BUNDLE / SOUND / MOVIE / CUSTOM conversions)  |
|                                  |  Existing File Mode: [skip — Skip when size...  ▾]   |
|                                  |  [x] Enable conversion after download                |
|                                  |      [x] Images  [x] Storydata ... [x] Audio/Video   |
|                                  |  [ ] Flatten  /  [ ] Prefix                          |
+----------------------------------+------------------------------------------------------+
| Download Queue (5)  |  From Explorer  |  42.8 MiB  |  3 Unity, 1 Audio, 1 Video         |
| Preview: click Preview Queue to inspect exact paths  |  Exact queued targets            |
|                                               [ Preview Queue ]  [ Download Queue (5) ] |
+-----------------------------------------------------------------------------------------+
```

#### C. Parked Queue View (`target_source_mode == "filter"` with `queue_count > 0` in Standard Mode)

When the user has 5 Explorer items queued and then clicks a standard built-in preset or edits `▸ Advanced Filters`:
- The large `queue_card` collapses into a single-row compact **`queue_parked_bar`** at row 0 of `standard_panel`:
  ```text
  Paused: Download Queue (5) · 42.8 MiB (From Explorer)       [ Use Queue (5) ]  [ Clear ]
  ```
- Clicking **`Use Queue (5)`** immediately restores Queue Mode without losing a single file!
- Clicking **`Delta Update`** or **`Master Data (CDB)`** hides `standard_panel` (including `queue_parked_bar`), keeping Delta & CDB 100% uncluttered and `G-07`-isolated; switching back to any standard preset reveals the parked bar again.

#### D. Expanded `▸ Advanced Filters` Drawer (`advanced_expanded == True`)

```text
  [▾ Advanced Filters]                                   Custom · a/ · 2 filters · 1 excl.
  +--------------------------------------------------------------------------------------+
  | Target Filters                                                                       |
  | [x] RegEx                                            Valid filter (Regex; 1 excl.)   |
  | [ a/ — Unity AssetBundles                                                        ▾ ] |
  | Manifest Filter    [ ^storydata2_assetmanifest$                                    ] |
  | AssetBundle Filter [ ^storydata_\d+\.unity3d$                                      ] |
  | File Filter        [                                                               ] |
  | ASSET MODE — AssetBundle Filter selects .unity3d files BEFORE download. File Filter  |
  | selects Unity object names INSIDE each downloaded bundle... (describe_filter_scope)  |
  +--------------------------------------------------------------------------------------+
  | Exclude Download Targets                                                             |
  | Skip names containing: [ thumb, dummy                                              ] |
  +--------------------------------------------------------------------------------------+
```

---

## 3. UX Alternatives & Architecture Trade-Offs

| Decision | Recommended Design | Alternative Considered | Why Recommended Wins |
|---|---|---|---|
| **1. Single-file (`1`) vs Multi-file (`N`) Explorer handoff** | **Option 1A (Unified Queue):** Both `single_standard` and `multi_standard` route into `Download Queue (N)` with `From Explorer` provenance. `_apply_exact_download_target()` remains for Manifest Browser / Metadata single-target regex edits. | **Option 1B:** Keep `single_standard` on `_apply_exact_download_target()`. | Eliminates split-brain behavior between 1 file and 2 files; returning to Explorer to pick a 2nd file *accumulates* into Queue (2) instead of overwriting file #1; avoids dumping `^(?:...\.unity3d)$` regexes into collapsed Advanced fields. |
| **2. `Browse in Explorer…` entry point placement** | **Option 2A (Left Pane Row 1 + Queue Strip `Return to Explorer`):** Always visible in `Quick Target Presets` panel (above `Save Preset…` / `Delete Preset`), plus contextual `Return to Explorer` inside the Queue card. | **Option 2B:** Banner inside `standard_panel` only. | Kyouka defaults to row `0` (`Delta Update`) at launch; Left-Pane placement makes Explorer discoverable immediately on startup regardless of whether Delta, CDB, or Standard is selected, without duplicating buttons inside the right pane. |
| **3. Queue vs Filter action buttons** | **Option 3A (Mode-Driven Primary CTA):** Primary `btn_preview` & `btn_download` dynamically become `Preview Queue` & `Download Queue (N)` in `"queue"` mode; hide `btn_metadata_queue` / `btn_clear_metadata_queue` via `grid_remove()` (keeping attributes synced). Parked queue surfaces in `queue_parked_bar`. | **Option 3B:** Keep permanent 4-button action bar (`Preview`, `Start Download`, `Download Queue (N)`, `Clear`). | Fixes the dangerous R3 trap where clicking primary blue `Start Download` downloads stale filters instead of Explorer picks; shrinks bottom action bar from 4 cramped buttons to 2 crisp buttons for `980x680` @ 150% DPI safety. |
| **4. Bundle Content box in Queue Mode** | Hide `content_box` in active `"queue"` mode and state truthfully inside `queue_card`: `"All supported bundle content is included for exact queued targets."` | Leave `content_box` visible and editable during Queue mode. | `Dataminer.download_cdn_assets()` defaults to `BundleContentProfile.ALL.value` so explicit exact selections are never silently dropped; showing an editable dropdown that is ignored would mislead users. |
| **5. `Save Preset…` while in Queue Mode** | Show clear `messagebox.showinfo` explaining that exact Explorer/Metadata queues are one-off file lists and inviting the user to switch to a preset or `▸ Advanced Filters` to save a reusable recipe. | Silently save whatever stale filters sit inside collapsed `▸ Advanced Filters`. | Prevents users from thinking they saved their Kyouka Explorer selection when they actually saved stale `storydata` regexes! |

---

## 4. Detailed Component Changes

### 4.1 `src/ui/download_right_panel.py` (Pure `grid()`, Zero `src/gui.py` Imports)

1. **Extend `build_download_right_panel(...)` parameters (all new callbacks optional with safe defaults for backward compatibility with existing tests):**
   - `preset_desc_var: tk.StringVar | None = None` (if omitted, creates an internal `tk.StringVar(value="")` and exposes it on `widgets.target_summary_desc_var`)
   - `on_return_to_explorer: Callable[[], None] | None = None`
   - `on_return_to_metadata: Callable[[], None] | None = None`
   - `on_clear_queue: Callable[[], None] | None = None`
   - `on_resume_queue: Callable[[], None] | None = None`
   - `on_drawer_toggled: Callable[[bool], None] | None = None`

2. **New `DownloadRightPanelWidgets` fields & methods:**
   - **Queue Card (`queue_card`, `standard_panel` row 0, initially `grid_remove()`):**
     - `queue_source_badge_label` (`tk.Label`, accent pill tint using `colors["surface_alt"]` / `colors["accent"]`)
     - `queue_headline_var` / `queue_headline_label` (`"Download Queue (N) · 42.8 MiB"`)
     - `queue_detail_var` / `queue_detail_label` (breakdown + sample filenames + truthful all-content note when Unity bundles are present)
     - `btn_queue_return_explorer` (`ttk.Button`, dynamically labeled `"Return to Explorer"` when `explorer_count > 0` else `"Return to Metadata"`, dispatching to `on_return_to_explorer` or `on_return_to_metadata`)
     - `btn_queue_clear` (`ttk.Button`, `"Clear Queue"`, calls `on_clear_queue`)
   - **Parked Queue Strip (`queue_parked_bar`, `standard_panel` row 0 alternate, initially `grid_remove()`):**
     - `queue_parked_var` / `queue_parked_label` (`"Paused: Download Queue (N) · 42.8 MiB (From Explorer)"`)
     - `btn_queue_resume` (`ttk.Button`, `"Use Queue (N)"`, calls `on_resume_queue`)
     - `btn_queue_parked_clear` (`ttk.Button`, `"Clear"`, calls `on_clear_queue`)
   - **Active Target Summary Card (`target_summary_box`, `standard_panel` row 1):**
     - `target_summary_title_var` / `target_summary_title_label` (`style="Section.TLabel"`, e.g. preset label or `"Manual Filter Targets"`)
     - `target_summary_desc_var` / `target_summary_desc_label` (bound to `preset_desc_var`, `style="Muted.TLabel"`, dynamic wraplength)
   - **Advanced Toggle Bar (`advanced_toggle_bar`, `standard_panel` row 2):**
     - `btn_advanced_toggle` (`ttk.Button`, `"▸ Advanced Filters"`, calls `widgets.toggle_advanced_drawer()`)
     - `advanced_badge_var` / `advanced_badge_label` (`tk.Label`, color-coded by `AdvancedFilterBadgeState.tone`: `muted`, `info` -> `colors["navy"]`, `accent` -> `colors["accent"]` / `colors["gold"]`, `danger` -> `colors["danger"]`)
   - **Advanced Drawer (`advanced_drawer_frame`, `standard_panel` row 3, initially `grid_remove()`):**
     - Contains existing `filter_box` (row 0) and `except_box` (row 1) as direct children.
     - Inside `filter_box` row 5 (`column=0, columnspan=2, sticky="ew"`): new `filter_scope_label` (`ttk.Label`, `textvariable=filter_scope_var`, `style="Muted.TLabel"`, dynamic wraplength) so `describe_filter_scope()` is visibly rendered whenever power users expand `▸ Advanced Filters`.
   - **Methods:**
     - `is_advanced_expanded() -> bool`
     - `set_advanced_expanded(expanded: bool, *, notify: bool = True) -> None`: grids/ungrids `advanced_drawer_frame`, updates `btn_advanced_toggle` text (`▸` / `▾`), invokes `on_drawer_toggled(expanded)` when `notify=True`.
     - `toggle_advanced_drawer() -> bool`: flips state and calls `set_advanced_expanded(...)`.
     - `update_advanced_badge(state: AdvancedFilterBadgeState) -> None`: updates text and tone foreground safely.
     - `update_queue_strip(summary: DownloadQueueSummary | None, *, mode: TargetSourceMode) -> None`: shows `queue_card` when `mode == "queue"` and `summary.count > 0`, shows `queue_parked_bar` when `mode == "filter"` and `summary.count > 0`, hides both when empty; toggles `target_summary_box` inversely with active `queue_card`.
     - `apply_capability(profile: CapabilityProfile, *, queue_mode_active: bool = False) -> None`:
       - Preserves 100% of existing `delta`, `cdb`, and `standard` child toggling (`bundle_filter_entry`, `file_filter_entry`, `except_box`, `content_box`, `run_box`, `quick_conv_checks_by_field`, flatten/prefix).
       - In `standard` mode with `queue_mode_active=True`: hides `content_box` (truthful all-content queue contract) and `target_summary_box`; keeps `run_box` with queue-appropriate conversion checkboxes (`ASSET_BUNDLE`/`SOUND`/`MOVIE`/`CUSTOM`) and flatten/prefix visible.
       - Never forces `advanced_drawer_frame` open during `apply_capability()`.
   - **Default initial filter values:** Update `manifest_filter_var` to `r"^storydata2_assetmanifest$"` and `bundle_filter_var` to `r"^storydata_\d+\.unity3d$"` (matching Stage 2 `PRESETS[1]`).
   - **DPI / Wraplength:** Add `queue_headline_label`, `queue_detail_label`, `queue_parked_label`, `target_summary_title_label`, `target_summary_desc_label`, and `filter_scope_label` to `update_wraplengths()`. Reduce `asset_content_profile_combo` nominal `width` from `38` -> `24` (retaining `sticky="ew"`, `weight=1` so it stretches identically at wide widths while preventing 150%-DPI horizontal push).
   - **Tooltips:** Explicit `bind_tooltip(...)` on `btn_advanced_toggle`, `btn_queue_return_explorer`, `btn_queue_clear`, `btn_queue_resume`, `btn_queue_parked_clear`, and `advanced_badge_label` (zero banned phrases, passing `test_wave5a_cdb_panel_simplification_tooltips_and_neutral_browse_fallback`).

### 4.2 `src/gui.py` Wiring

1. **Download Tab Left Pane (`_build_tab_download`):**
   - Add `self.btn_browse_explorer = ttk.Button(left, text="Browse in Explorer…", command=self._open_explorer_tab)` at `row=1, column=0, columnspan=2, sticky="ew", pady=(5, 0)`, moving `preset_actions` (`Save Preset…` / `Delete Preset`) to `row=2`.
   - Register explicit tooltip explaining character/costume/UB/CG/voice/event visual selection without RegEx.
2. **Persistent Bottom `action_bar`:**
   - Bind `<Configure>` on `action_bar` to update `wraplength` on `action_target_summary_label` and `action_preview_summary_label` dynamically (`max(240, event.width - action_buttons.winfo_reqwidth() - 36)`), preventing horizontal button clipping at `980x680` @ 150% DPI.
   - Keep `self.btn_metadata_queue` and `self.btn_clear_metadata_queue` constructed and updated (`text=f"Download Queue ({count})"`), but `grid_remove()` them from the bottom bar so the persistent bar ALWAYS holds at most 2 crisp buttons (`Preview Targets` / `Start Download`, or `Preview Queue` / `Download Queue (N)`).
   - Dynamic tooltips for both `btn_preview` and `btn_download` covering CDB Stage A, Queue Mode (`From Explorer` / `From Metadata`), and Standard Filter Mode.
3. **New & Updated Methods on `KyoukaAssetExplorerApp`:**
   - `self._target_source_mode: TargetSourceMode = "filter"` (initialized in `__init__` and `_build_tab_download`).
   - `self._last_queue_preview_sig: tuple[Any, ...] | None = None`.
   - `_open_explorer_tab(self) -> None`: busy-guarded; selects `self.explorer_tab`; focuses `explorer_widgets.search_entry` if manifests are loaded else `explorer_widgets.btn_load_manifests` (zero surprise network I/O).
   - `_open_metadata_tab(self) -> None`: busy-guarded; selects `self.metadata_tab` when user clicks `Return to Metadata` on a Metadata-only queue.
   - `_is_queue_mode_active(self) -> bool`: `True` iff `self._target_source_mode == "queue"`, `bool(self._metadata_download_queue)`, and no active Delta/CDB preset or capability override.
   - `_active_capability_profile(self) -> CapabilityProfile`: if `_is_queue_mode_active()`, returns `capability_profile_for_kind(summarize_download_queue(queue).capability_kind)`; otherwise existing preset/override/CDN resolution unchanged.
   - `_handle_explorer_send_to_download(self, plan: ExplorerHandoffPlan) -> bool`:
     - `empty` / `_busy` -> `False`.
     - `cdb_only` -> unchanged `_activate_cdb_panel_for_explorer()` + warning log + info dialog (`G-07`).
     - `single_standard` & `multi_standard`:
       - Large-batch confirmation (`count > EXPLORER_LARGE_BATCH_CONFIRM_THRESHOLD`).
       - Convert all `plan.standard_targets` via `explorer_target_to_metadata_match()` (strict `G-07`).
       - Clear Delta/CDB locks (`_set_legacy_delta_scope_badge("all")`, `_active_capability_override = None`, `_clear_preset_selection()`).
       - Call `self._queue_metadata_targets(matches, source="Explorer")` (deduplicates, sets `_target_source_mode = "queue"`, collapses `▸ Advanced Filters`, switches to Download tab, syncs capability UI & action bar).
       - Show mixed-CDB warning dialog when `plan.warning_message` is non-empty.
   - `_queue_metadata_targets(self, matches: list[MetadataAssetMatch], *, source: str = "Metadata") -> int`:
     - Reject `.cdb`/`.sig` via `is_cdb_or_sig_match()` (`G-07`).
     - Deduplicate by `_metadata_match_identity`, invalidate `_last_queue_preview_sig`, set `self._target_source_mode = "queue"`, clear preset/Delta/CDB lock, collapse `▸ Advanced Filters`, call `_refresh_metadata_queue_controls()`, `_sync_download_capability_ui()`, select `download_tab`, and set accurate source-aware `stage_var` and log entry (`"Added N exact Explorer target(s) to Download Queue (T queued)."` vs `"Metadata"`).
   - `_resume_download_queue(self) -> None`: busy-guarded; if queue non-empty, clears Delta/CDB/preset selection, sets `_target_source_mode = "queue"`, collapses `▸ Advanced Filters`, syncs UI.
   - `_clear_metadata_queue(self) -> None`: busy-guarded; clears `_metadata_download_queue`, resets `_target_source_mode = "filter"` and `_last_queue_preview_sig = None`, refreshes controls + capability UI + action summary.
   - `_start_preview(self, *, confirm_download: bool = False) -> None`:
     - Delta check unchanged.
     - If `_is_queue_mode_active()`: build rows via `build_queue_preview_rows(queued, output_dir)`, populate `preview_tree`, update `preview_summary_var`, save `_last_queue_preview_sig`, select `preview_tab`, update action summary (instant, zero regex/network wait).
     - Otherwise filter mode: if `not self._validate_filters_live()`, **auto-expand `▸ Advanced Filters`** before showing `"Invalid Filter"` warning!
   - `_start_download(self) -> None`:
     - Delta check & CDB Stage A path unchanged.
     - If `_is_queue_mode_active()`: delegate to `self._download_metadata_queue()`.
     - Otherwise filter mode: if `not self._validate_filters_live()`, **auto-expand `▸ Advanced Filters`** before showing `"Invalid Filter"` warning!
   - `_download_metadata_queue(self) -> None`:
     - Guard `_busy`, validate non-empty + `G-07` check via `summarize_download_queue(queued)`.
     - Confirmation dialog shows source badge (`From Explorer` / `From Metadata` / `From Explorer & Metadata`), exact count, byte estimate, and manifest/hash revalidation notice.
     - Uses `sanitize_settings_for_capability(self.settings, active_profile, force_all_bundle_content=True)`.
     - On `_done`: removes completed IDs only if `not summary.cancelled and summary.failed_downloads == 0`; if queue becomes empty sets `_target_source_mode = "filter"`, otherwise retains `"queue"` mode for immediate retry!
   - `_save_current_preset(self) -> None`:
     - If `_is_queue_mode_active()`: show concise `messagebox.showinfo` explaining that exact Explorer/Metadata queues are one-off lists and cannot be saved as filter presets; return without writing stale filters.
   - `_on_preset_selected()`, `_on_manual_filter_edit()`, `_apply_selected_quick_preset()`, `_apply_saved_preset()`, `_apply_all_target_fallback()`, `_apply_exact_download_target()`, `_send_manifest_to_download_tab()`:
     - Transition `self._target_source_mode = "filter"` (parking any queued items non-destructively!).
     - Auto-expand `▸ Advanced Filters` on `_apply_all_target_fallback()`, `_apply_exact_download_target()`, and `_send_manifest_to_download_tab()`.
     - Update Active Target title/desc and `▸ Advanced Filters` badge.
   - `_on_except_filter_changed()` (or inside `_validate_filters_live()`): when `not _applying_preset` and `self._target_source_mode == "queue"` and user edits `except_filter_var`, switch to `"filter"` mode; always call `_refresh_advanced_badge()`.
   - `_on_advanced_drawer_toggled(self, expanded: bool) -> None`:
     - If collapsing (`not expanded`), call `_move_focus_from_unmapped_widget(self._active_capability_profile())`.
     - Call `self._schedule_download_panel_refresh()` so `right_canvas` scrollbars and `SubtreeScrollController` update immediately.
   - `_move_focus_from_unmapped_widget()`: add `panel.btn_advanced_toggle` and `panel.btn_queue_return_explorer` before `self.preset_tree`.
   - `_set_busy(self, busy: bool)`: on `not busy`, also call `self._refresh_metadata_queue_controls()` and `self._refresh_advanced_badge()` (`G-12`).

### 4.3 `QUICK_GUIDE_SECTIONS` Alignment (`src/gui.py:300-360`)

- **Section 1 (`Find One Character or Event (Explorer Tab)`):** Mention clicking `Browse in Explorer…` in the Download tab (or opening Explorer directly) and reviewing the `From Explorer` Download Queue (`Preview Queue`, `Download Queue (N)`, `Return to Explorer`, `Clear Queue`).
- **Section 7 (`Custom Filters, Saved Recipes & Glossary Search Aliases`):** Mention expanding `Advanced Filters` to edit CDN Path, Manifest/AssetBundle/File RegEx or Literal rules, and Exclude keywords (with the live active badge and filter-scope hint).
- **Strict Invariants Preserved:**
  - Exact 8 sections (16 `tk.Label` widgets).
  - Backticks wrap **ONLY** `DELTA_PRESET["label"]` and the 14 `PRESETS[i]["label"]` strings (`count == 1` each, 0 extra backticks).
  - 100% English-only (zero CJK/kana, zero Indonesian tokens).

---

## 5. Edge Cases & Verification Matrix

| Edge Case | Expected Behavior | Regression Test |
|---|---|---|
| Explorer checks **1** standard file -> `Send to Download` | Queues into `Download Queue (1) · From Explorer`; clears Delta/CDB lock; collapses `▸ Advanced Filters`; does NOT overwrite manual filter vars; `Preview Queue` & `Download Queue (1)` run exact target. | `test_explorer_tab.py` + `test_gui_settings_and_presets.py` |
| User returns to Explorer, checks 2nd file -> `Send to Download` | Deduplicates & accumulates to `Download Queue (2) · From Explorer` instead of overwriting file #1. | `test_gui_settings_and_presets.py` |
| Explorer checks **only** `.cdb`/`.sig` -> `Send to Download` | Activates isolated `Master Data (CDB)` panel; queue untouched; `target_source_mode != "queue"` (`G-07`). | `test_explorer_tab.py` |
| Explorer checks mixed standard + `.cdb`/`.sig` -> `Send to Download` | Strips `.cdb`/`.sig` with warning; queues ONLY standard targets; `summarize_download_queue()` & `build_queue_preview_rows()` refuse `.cdb`/`.sig` with `ValueError` (`G-07`). | `test_download_handoff.py` + `test_explorer_tab.py` |
| User queues 5 Explorer files, then selects **Delta Update** or **Master Data (CDB)** | Switches cleanly to Delta/CDB panel; `standard_panel` & queue strip hidden; `Run Delta Update` / `Download / Update Raw CDB` ignore queue; parked 5 items survive when switching back to a standard preset. | `test_preset_capabilities_and_ui.py` |
| User queues 5 Explorer files, then clicks a standard preset or edits `▸ Advanced Filters` | Switches to `"filter"` mode; shows 1-row `Paused: Download Queue (5) [Use Queue (5)] [Clear]` bar; `Preview Targets` / `Start Download` run filters; clicking `Use Queue (5)` resumes Queue Mode cleanly. | `test_gui_settings_and_presets.py` + `test_preset_capabilities_and_ui.py` |
| Queue download fails or is cancelled | Unresolved targets remain in `_metadata_download_queue` AND stay in `"queue"` mode so they remain visible and immediately retryable (`AGENTS.md`). | `test_gui_settings_and_presets.py` |
| Invalid regex in collapsed `▸ Advanced Filters`, user clicks `Preview Targets` / `Start Download` | Badge turns danger red; clicking Preview/Download **auto-expands `▸ Advanced Filters`** so the red `filter_status_label` is immediately visible. | `test_gui_settings_and_presets.py` |
| User clicks `Save Preset…` while in Queue Mode | Shows informative dialog explaining queues aren't saved as filter recipes; does NOT save stale hidden filters. | `test_gui_settings_and_presets.py` |
| Busy lock round-trip (`_set_busy(True)` -> `_set_busy(False)`) | Disables all new buttons (`Browse in Explorer…`, `▸ Advanced Filters`, `Return to Explorer`, `Clear Queue`, `Use Queue`) during busy; restores & re-syncs live queue/badge states on unlock (`G-12`). | `test_preset_capabilities_and_ui.py` |
| Focus inside `manifest_filter_entry` when collapsing `▾ Advanced Filters` | Moves Tk focus safely to `btn_advanced_toggle` (never stranded on unmapped Entry). | `test_preset_capabilities_and_ui.py` |
| Narrow `980x680` window at 150% DPI scaling (`tk scaling 2.0`) | Collapsed standard, expanded Advanced, active Queue, parked Queue, Delta, and CDB views all keep `reqwidth <= 980`, persistent action bar buttons fully visible (`winfo_x() + winfo_width() <= 980`), and scrollbar updates cleanly on drawer toggle. | `test_preset_capabilities_and_ui.py` |

---

## 6. Test Impact Inventory & Required Updates

| Test File | Existing Coupling / Impact | Exact Stage 3 Action |
|---|---|---|
| `tests/test_download_handoff.py` *(new)* | Pure headless unit suite for `src/download_handoff.py` | Add comprehensive tests for `summarize_download_queue()`, `G-07` `.cdb`/`.sig` rejection, capability mapping (`ASSET_BUNDLE`/`SOUND`/`MOVIE`/`CUSTOM`), `build_queue_preview_rows()`, `compute_advanced_filter_badge()` across all 5 tones/states, and every transition in `resolve_download_mode_transition()`. |
| `tests/test_explorer_tab.py` | Lines `465-474` and `846-888` assert `single_standard` calls `_apply_exact_download_target()`. | Update both tests to assert unified Stage 3 queue handoff (`single_standard` -> `_queue_metadata_targets([match], source="Explorer")` + Delta/CDB lock cleared + `G-07` enforced), keeping `cdb_only`, mixed CDB warning, and `>500` large-batch confirmation assertions intact. Add test for `_open_explorer_tab()` focus routing (loaded vs unloaded model). |
| `tests/test_gui_settings_and_presets.py` | Line `1017` asserts `text="Download Metadata (2)"`. | Update line `1017` to `text="Download Queue (2)"`. Add tests for Queue Mode `Preview Queue` / `Start Download` delegation, failure retention in queue mode, parked queue preservation across Delta/CDB/preset switches, `Save Preset…` queue guard, invalid-regex auto-expand, and source-aware Explorer vs Metadata logs. |
| `tests/test_preset_capabilities_and_ui.py` | Lines `183-263` (`_make_fake_panel`, `_make_capability_app`), `440-483` (`apply_capability`), `1107-1195` (real Tk panel cycle), `2236-2370` (Wave 5A strict tooltip audit across `standard_panel`). | Extend `_make_fake_panel` with Stage 3 drawer/queue/summary attributes (keeping `apply_capability` graceful via `getattr` when omitted). Verify default collapsed `▸ Advanced Filters`, expand/collapse toggle, visible `filter_scope_label` + `preset_desc_var`, queue card & parked bar, `G-12` `set_busy` sync, 100% explicit tooltip audit (zero banned phrases), and real-Tk `980x680` @ 150% DPI geometry checks across collapsed/expanded/queue/Delta/CDB states. |
| `tests/test_quick_guide_dialog.py` & `tests/test_gui_localization.py` | Strict `8` sections / `16` labels, `15/15` 1:1 backticks, English-only guard. | Verify Stage 3 updates (`Browse in Explorer`, `Download Queue`, `Advanced Filters`) preserve 1:1 backticks and English-only invariant. |
| `tests/test_cdb_acquisition.py`, `tests/test_scroll_helper.py`, `tests/test_preset_store.py`, `tests/test_preset_resolver.py` | Regression gates for `G-07` CDB, mousewheel scroll, `user_presets.json` compatibility, and Stage 2 presets. | Run unchanged as mandatory regression gates (zero breakage expected). |

---

## 7. Version & Owning Documentation Sync (`1.0.114` -> `1.0.115`)

Per `AGENTS.md` versioning and ownership rules, update these exact 5 files in the Stage 3 PR (verifying live `origin/main` is `1.0.114` before branching):

1. `src/__init__.py` — `__version__ = "1.0.115"`.
2. `README.md` — `**Version 1.0.115**` (briefly mention `Browse in Explorer…` and `▸ Advanced Filters` in the quick workflow bullets if relevant, without duplicating ledger internals).
3. `LEDGER.md` — `**Ledger revision:** 1.0.115`.
4. `IMPLEMENTATION_STATUS.md` — update top baseline header (`1.0.114` · `2aa7c55b` -> proposed `1.0.115`), add concise Stage 3 summary to row `GUI, tooltips, CLI workflows` and the `Current limits and next work` summary bullet.
5. `docs/ledger/DELTA_AND_GUI.md` — document `src/download_handoff.py`, unified `Explorer -> Download` Queue handoff (`Download Queue (N)`, `From Explorer` status strip, parked queue isolation, instant `Preview Queue` / `Start Download` routing), Left-Pane `Browse in Explorer…` bridge, and `▸ Advanced Filters` progressive-disclosure drawer + active badge + visible `describe_filter_scope()` / `preset_desc_var`.

---

## 8. Execution & Verification Sequence

1. **Branch from live `origin/main` (`2aa7c55b`, `v1.0.114`):**
   - `git fetch origin && git checkout -b feat/explorer-ux-stage3-1.0.115 origin/main`
   - Verify `src/__init__.py` is `1.0.114` before incrementing to `1.0.115`.
2. **Implement Stage 3 in clean layers:**
   - Create `src/download_handoff.py` + `tests/test_download_handoff.py`.
   - Update `src/ui/download_right_panel.py` (queue card, parked bar, Active Target summary, `▸ Advanced Filters` drawer + active badge, visible `filter_scope_label`, explicit tooltips, wraplengths).
   - Update `src/gui.py` (Left-Pane `Browse in Explorer…`, action bar dynamic wraplength & 2-button queue/filter CTA, unified Explorer handoff, Queue Mode `Preview Queue` / `Start Download` / `Save Preset…` guard, `_set_busy` sync, `QUICK_GUIDE_SECTIONS`).
   - Update affected tests and add real-Tk `980x680` @ 150% DPI + tooltip + `G-12` + `G-07` tests.
   - Sync version `1.0.115` and owning docs.
3. **Run Mandatory Verification Gates:**
   - Compile & version + import-boundary check:
     ```bash
     python -m compileall -q src tests pae_gui.py priconne_asset_extractor.py kyouka_asset_explorer.py
     python -c "import src, src.download_handoff, src.ui.download_right_panel, src.gui; assert src.__version__ == '1.0.115'"
     ```
   - Pure-`grid()` and zero-`src/gui`-import check in `src/ui/download_right_panel.py` and zero-Tk check in `src/download_handoff.py`.
   - Focused Stage 3 test suite:
     ```bash
     python -m unittest tests.test_download_handoff tests.test_explorer_tab tests.test_preset_capabilities_and_ui tests.test_gui_settings_and_presets tests.test_quick_guide_dialog tests.test_gui_localization tests.test_scroll_helper tests.test_cdb_acquisition tests.test_preset_store tests.test_preset_resolver -q
     ```
   - Full discovery suite (CI-equivalent):
     ```bash
     KYOUKA_STORY_SAMPLE_DIR=__nonexistent__ python -m unittest discover -s tests -q
     ```
4. **Open focused PR & verify exact-head CI** on both `Validate (windows-latest)` and `Validate (ubuntu-latest)` before merge.
