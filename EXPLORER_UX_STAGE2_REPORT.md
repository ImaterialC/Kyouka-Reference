# Explorer UX Overhaul — Stage 2 Delivery Report (`v1.0.114`)

- **Repository:** `ImaterialC/Kyouka-Asset-Explorer-Beta` (`D:\Kyouka-Asset-Explorer-Beta`)
- **Branch:** `feat/explorer-ux-stage2-1.0.114` (pushed to `origin`, not merged)
- **Base (`origin/main`):** `c3d0ddde7c7dcdd4f620337888e0ac30b02c2a47`
- **Branch HEAD SHA:** `7fa49ac09782477093aea8eeecde3bac9f328f0b` (`7fa49ac`)
- **Target Version:** `1.0.114`
- **Plan Reference:** `EXPLORER_UX_STAGE2_PLAN.md` (`ff8087c6`) + Stage 2 implementation notes.
- **`git status --short`:** clean (only untracked `.agents/` workspace metadata).

## Changed Files (12 files: +689 / -226 vs `origin/main`)

- **Built-In Presets & CLI (`src/cli.py`):**
  - Replaced legacy 18-entry `PRESETS` with a 14-entry non-leaky, basename-anchored catalog (pinned `Master Data (CDB)` at `PRESETS[0]`, `All CDN Targets (* — clear filters)` at `PRESETS[-1]`; removed broken `hatsune`/`shiori`/`mypage` and Explorer-superseded `icon`/`unit`; tightened `storydata` (`^storydata_\d+\.unity3d$`), `storydata_still_` (`^storydata_still_`), `bg_bg_` (`^bg_bg_`), `se_` (`^se_`), `consttext`, `atlasngui`, `storydata_movie_`, `spine`, `vo_`, `bgm_`; split monolithic `movie2manifest` into `Union Burst Cut-Ins (m/ - cutin_*)`—noting per-character ★3/★6 `character_*` animations via Explorer's `UB / Char` chip—and `Story Cutscene Videos (m/ - story_*)`).
  - Added `_compose_preset_extra_filter(base_filter, extra)` validating both `extra` standalone and the final composed lookahead regex `(?=.*(?:{extra})){base_filter}` so `$`-anchored presets remain narrowable safely.
  - Updated `_preset_download_menu()` to use dynamic `f"[0-{len(PRESETS)}]"` bounds, valid manifest examples, Stage A CDB lock parity (skipping `extra` prompt for `target_family == "cdb"`), and clean abort on invalid composed `extra` regex.
- **Task-First `F1` Quick Guide (`src/gui.py`):**
  - Rewrote `QUICK_GUIDE_SECTIONS` into 8 English-only Task-First sections leading with targeted Character/Event hunts in **Explorer** (Stage 1 What/Variant chips, `Alias Inspector`, `Edit Aliases...`, `Send to Download`), followed by **Delta Update**, **Master Data (CDB) & Master DB Search**, overhauled bulk Download presets, **Custom Filters, Saved Recipes & Glossary Search Aliases**, and **Other Workspaces, Settings & Shortcuts**.
  - Enforced strict 1:1 backtick coverage (`count == 1` each) across all 15 labels (`DELTA_PRESET` + 14 `PRESETS`).
- **Tests (`tests/test_preset_resolver.py`, `tests/test_preset_capabilities_and_ui.py`, `tests/test_gui_settings_and_presets.py`, `tests/test_quick_guide_dialog.py`, `tests/test_gui_localization.py`):**
  - Replaced hardcoded preset indices and stale label lookups with dynamic capability/CDN lookups (including `test_real_tk_panels_switch_and_footer_constructs_cleanly_when_display_available` cycling all 6 capability kinds `DELTA -> CDB -> ASSET_BUNDLE -> SOUND -> MOVIE -> CUSTOM`).
  - Added structural filter-box discipline tests, synthetic cross-family non-leakage matrix tests, `_compose_preset_extra_filter()` standalone + final composed regex validation tests, CLI `_preset_download_menu()` dynamic bounds + CDB lock + invalid extra abort tests, non-destructive legacy `user_presets.json` coexistence tests, strict 1:1 Quick Guide backtick & Explorer/Glossary assertions, and CJK/kana localization guards.
- **Version & Owning Docs (`1.0.113` -> `1.0.114`):** `src/__init__.py`, `README.md`, `LEDGER.md`, `IMPLEMENTATION_STATUS.md`, `docs/ledger/DELTA_AND_GUI.md`.

## Verification Results

1. **Compile & Version Check:**
   - `python -m compileall -q src assets pae_gui.py priconne_asset_extractor.py kyouka_asset_explorer.py` -> PASS (exit 0).
   - `python -c "import src, src.gui, src.cli; assert src.__version__ == '1.0.114'"` -> PASS (`VERSION OK: 1.0.114 PRESETS: 14`).
2. **Live Read-Only `manifests/10071800` Dry-Run (49 manifests):**
   - `13/13` non-custom `PRESETS` resolved cleanly with `0` leaks:
     - `Master Data (CDB)`: `3` files / `136.71 MiB` (`cdb`)
     - `Story Dialogue Scripts`: `9,541` files / `76.87 MiB` (`asset_bundle`)
     - `Movie Subtitles`: `477` files / `1.17 MiB` (`asset_bundle`)
     - `UI & System Text`: `1` file / `0.19 MiB` (`asset_bundle`)
     - `NGUI UI Texture Atlases`: `580` files / `138.40 MiB` (`asset_bundle`)
     - `Story & Bond CG Illustrations`: `3,232` files / `714.73 MiB` (`asset_bundle`)
     - `Visual Novel Backgrounds`: `5,638` files / `1,372.18 MiB` (`asset_bundle`)
     - `Spine2D Chibi Rigs`: `8,563` files / `856.36 MiB` (`asset_bundle`)
     - `Character Voice Audio`: `25,038` files / `30,934.89 MiB` (`sound`)
     - `Background Music / BGM`: `2,504` files / `4,083.61 MiB` (`sound`)
     - `Sound Effects / SE`: `3,345` files / `1,540.41 MiB` (`sound`)
     - `Union Burst Cut-Ins`: `375` files / `993.47 MiB` (`movie`)
     - `Story Cutscene Videos`: `1,057` files / `65,225.05 MiB` (`movie`)
3. **Focused Stage 2 Suite (7 Modules):**
   - `test_preset_resolver`, `test_preset_capabilities_and_ui`, `test_gui_settings_and_presets`, `test_cdb_acquisition`, `test_quick_guide_dialog`, `test_gui_localization`, `test_scroll_helper` -> **122 / 122 OK** (`3.045s`, `0` failures, `0` errors, `0` skipped).
4. **Full CI-Equivalent Discovery Suite (`KYOUKA_STORY_SAMPLE_DIR=__nonexistent__ python -m unittest discover -s tests -q`):**
   - **835 tests discovered:** **810 passed, 25 skipped** (absent optional external sample fixtures), **0 failed, 0 errors** (`96.549s`, `OK`).
