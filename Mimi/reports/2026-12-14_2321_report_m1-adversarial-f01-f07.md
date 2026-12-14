# M1 Adversarial Audit Remediation Verification Report (F-01 through F-07)

- **Timestamp:** 2026-12-14 23:21 +07:00
- **Agent:** Antigravity
- **Branch:** `feat/m1-master-v1-steward-inventory`
- **Draft PR / Issue:** Draft PR [#16](https://github.com/ImaterialC/Leave-it-to-Mimi/pull/16) (`isDraft: true`), Issue #14
- **Base SHA (`main`):** `824648a5ade83bef6ecf9849ec990bae1adbed7d`
- **Prior Branch HEAD:** `df6058f0c26e984d3cb119ab16bb70a0ca412390`
- **Exact Pushed Head SHA:** `5b7b554ecad9b916ee092ef2f81c48e65e46fe17`
- **CI Run / Status:** Workflow `CI`, Run [`49332650379`](https://github.com/ImaterialC/Leave-it-to-Mimi/actions/runs/49332650379) — `completed` / `success` (`Validate (ubuntu-latest)` job `151805746111`: `success`; `Validate (windows-latest)` job `151805745549`: `success`)
- **Verification Summary:** Targeted pytest `59 passed`; repo hygiene `PASSED`; Ruff `All checks passed!`; full pytest `225 passed, 2 skipped` (227 total); private 10071800 reconciliation passed all assertions (`76,954` exact pairs, `0` `MISSING_JP`, `10,563` `EMPTY_PAIR`) with zero SHA-256 change on both read-only DB inputs.

## F-01 through F-07 Remediation Summary

Commit `5b7b554ecad9b916ee092ef2f81c48e65e46fe17` (`fix(m1): address adversarial audit findings F-01 through F-07`, 10 files, `+340/-50` lines):

- **`src/mimi/extract/catalog.py`:** Treats projected non-extractable display slots (`not is_extractable_text(display)`) as `None` (no `display_status`) and classifies projected blank pairs as `EMPTY_PAIR` rather than `MISSING_JP`.
- **`src/mimi/extract/mechanics.py`:** Normalizes `unit_id` and skill slot references in `unit_skill_data` via `_to_positive_int`; tracks `incomplete_skills` (missing refs or `None` values in `skill_data`, `unit_skill_data_rf`, or referenced `skill_action` rows) and propagates `INCOMPLETE` to both `skill_data` and parent `skill_action` observations.
- **`src/mimi/workflow/glossary_matcher.py` & `src/mimi/workflow/validator.py`:** Splits `UI_CONTEXT_FIELDS` (including `effective_version`) from `UI_EVIDENCE_FIELDS`; strips inherited `ui_evidence` in `routing_for` unless the winning field rule specifies `min_ui_char_budget`; enforces exact `int` `limit` typing and full `ui_context` field parity in `validate_candidate` and `validate_response`.
- **`src/mimi/xuat/auditor.py` & `src/mimi/xuat/regex_rules.py`:** Applies `SPLITTER_REGEX` `^`/`$` anchoring inside `compile_external_regex_rule` prior to `translate_dotnet_regex`; runs `re.compile` before `_has_nested_repeats`; catches `OverflowError`, `RecursionError`, `ValueError`, and `re.error` across `_required_literal`, `compile_external_regex_rule`, and worker batch evaluation (`"invalid"` message); structures `ordering` as `outer_sources` and `archive_members`.
- **`src/mimi/xuat/scanner.py`:** Adds `_output_relative_path` to validate `configured_output` before resolution (rejecting `..`, trailing `/`, `\x00`, anchors/colons/trailing spaces or dots, Windows reserved names, file-as-parent, root/non-file targets, and symlink/reparse components via `ensure_within_root`).
- **`tests/unit/test_m1_inventory.py`, `tests/unit/test_recovery.py`, `tests/unit/test_validator.py`:** Adds regression coverage for F-01..F-07; wraps `tests/unit/test_validator.py:420` tuple literal to satisfy Ruff `E501` (<= 100 chars).

## Local Verification Gates

Note: Initial Step B run caught one Ruff `E501` (`101 > 100`) on `tests/unit/test_validator.py:420`, which was wrapped per user instruction before re-running Step B completely.

- **Targeted pytest** (`py -3.12 -m pytest -q tests/unit/test_recovery.py tests/unit/test_validator.py tests/unit/test_m1_inventory.py`):
  - Output: `...........................................................              [100%]` (`59 passed`)
- **Repository hygiene** (`py -3.12 scripts/check_repo_hygiene.py`):
  - Output: `Repository hygiene check PASSED.`
- **Ruff lint** (`py -3.12 -m ruff check src tests scripts`):
  - Output: `All checks passed!`
- **Full pytest** (`py -3.12 -m pytest -q`):
  - Output:
    ```text
    ........................................................................ [ 31%]
    .....s..........................s....................................... [ 63%]
    ........................................................................ [ 95%]
    ...........                                                              [100%]
    ```
  - Counts: `225 passed, 2 skipped` (`227` items total)

## Private Release 10071800 Reconciliation (Isolated Scratch)

Executed against strictly read-only inputs in an isolated temporary directory (`D:\temp\mimi-f01-f07-093676a2-fed9-40f2-ba1f-945b3075b8d5`, removed after verification):

- **Projection cohorts:**
  - `('skill_data', 'description', 'EMPTY_PAIR')`: `5257`
  - `('skill_data', 'description', 'JP')`: `2935`
  - `('skill_data', 'name', 'EMPTY_PAIR')`: `5306`
  - `('skill_data', 'name', 'JP')`: `2886`
  - `('unit_data', 'unit_name', 'JP')`: `465`
  - `('unit_profile', 'unit_name', 'JP')`: `362`
- **`MISSING_JP`:** `0`
- **`EMPTY_PAIR`:** `10563`
- **`Persisted missing JP`:** `[]`
- **`Master mechanics`:** `[('INCOMPLETE', 9), ('OBSERVED', 19194)]`
- **`Handoff`:** `{'matched': 76954, 'context_changed': 2996, 'silent_mechanics_loss': 6650, 'not_observed_in_d': 19203}`
- **`Removed`:** `0`
- **`Exact pairs`:** `76954`
- **SQLite integrity:** `PRAGMA integrity_check` returned `('ok',)` and `PRAGMA foreign_key_check` returned empty.

### Read-Only Input SHA-256 Invariance

`Compare-Object $before $after -Property Path,Hash` reported zero differences (`HASH_COMPARE: ZERO_DIFFERENCES`):

| File | SHA-256 (Before & After) |
| :--- | :--- |
| `D:\Kyouka-Reference\sample\master.db` | `63E814C87A842BFD940687F965FC962F0A018E867113C8A410978D039F3C288E` |
| `D:\Kyouka-Asset-Explorer-Beta\master_cdb_derived.db` | `5CBCA3615A9BE857B37B37BE6C427C3E1A19023FF98CB491C688D8E957C2536C` |

## Exact-Head Dual-OS CI Verification

- **PR #16 State:** `isDraft: true`, `headRefOid: 5b7b554ecad9b916ee092ef2f81c48e65e46fe17`, `baseRefOid: 824648a5ade83bef6ecf9849ec990bae1adbed7d`
- **Workflow Run:** `CI` (`databaseId: 49332650379`, `headSha: 5b7b554ecad9b916ee092ef2f81c48e65e46fe17`, `status: completed`, `conclusion: success`)
  - `Validate (windows-latest)` (`151805745549`): `completed` / `success`
  - `Validate (ubuntu-latest)` (`151805746111`): `completed` / `success`
