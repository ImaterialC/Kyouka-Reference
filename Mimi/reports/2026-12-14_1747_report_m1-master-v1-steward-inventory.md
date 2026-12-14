# M1 execution and private smoke report

- Timestamp 2026-12-14 17:47 UTC+07
- Agent Codex / GPT-6
- Branch feat/m1-master-v1-steward-inventory
- Draft PR [#16](https://github.com/ImaterialC/Leave-it-to-Mimi/pull/16), Issue #14
- Base SHA 7393a2f8099c5e0ff36628ba15a94ae41280c68f
- Exact head SHA df6058f0c26e984d3cb119ab16bb70a0ca412390
- Exact-head [push CI 49268097735](https://github.com/ImaterialC/Leave-it-to-Mimi/actions/runs/49268097735) SUCCESS. Ubuntu job 151578985634 and Windows job 151578985153 SUCCESS.
- [PR CI 49268152090](https://github.com/ImaterialC/Leave-it-to-Mimi/actions/runs/49268152090) SUCCESS. Ubuntu job 151579176039 and Windows job 151579175433 SUCCESS.
- Verification 216 passed, 2 skipped locally. 5 upgrade paths. 76,954 exact pairs, 2,996 context changes and 6,650 additional losses. 245,525 pinned TL lines. Zero observed file changes during pinned audit.
- [Approved plan](../plans/2026-12-14_1300_plan_m1-master-v1-steward-inventory.md) at c518fd0b6d42088721977323f783094253eb8e62

## Changes and review boundaries

The isolated worktree started at the requested main revision. M0 subsequently advanced main to 824648a5ade83bef6ecf9849ec990bae1adbed7d. The M1 commit has exactly the approved parent. The original M0 checkout was left alone. The PR contains Closes #14 and remains a draft.

Schema 0006 adds four tables and uses the existing source, work, ownership and event structures. The current selector drives default readers and v_compiled. Explicit historical reads retain the requested source with current editorial state. Pre-0006 restore retains unknown capability and holds mechanical eligibility. Batch generation pins prevent A to B to A reuse. Stage 4 seeding, review, approval, compiled eligibility and batch creation enforce the skill hold.

Local checks used the isolated worktree src on PYTHONPATH because the workstation's editable package otherwise imports the other checkout. Repository hygiene and Ruff passed. Full Python 3.12 pytest passed 216 tests with 2 Windows-specific skips (symlink privilege and NTFS trailing spaces). The Windows junction test passed. Upgrade coverage includes 0001 through 0005, integrity and foreign-key checks, generation races, rollback, historical versus active reads, mechanical holds, query-only WAL refusal and both Gate 6 paths. Prior SQL, readonly.py and the derived profile are unchanged. The two new or updated config mirrors match their root versions byte for byte.

## Private 10071800 smoke

The standalone Reference sample and derived input matched SHA-256 prefixes 63e814c8 and 5cbca361 before and after. The Explorer Master copy with adjacent sidecars was never opened. Initial bootstrap exhausted the two-million instruction budget. Only the pinned master-v1 extraction now uses eight million instructions. Master inspect reported 998 tables, zero warnings. A fresh run yielded the following measurements.

| Check | Result |
|---|---:|
| Eligible M and D field instances | 76,954 each |
| Exact same entry, source version and raw text | 76,954 |
| Display observations attached to JP entries | 6,648 |
| Display differs from JP | 4,686 |
| Missing JP observations with no canonical binding | 10,563 |
| M and D skill slots | 36 and 14 |
| M and D action or dependency slots | 40 and 7 |
| Changed context | 2,996 (161 skill_data, 2,835 skill_action) |
| Unchanged context and lost nonzero values 4 through 7 | 6,650 (3,969 description, 2,681 level_up_disp) |
| Disjoint union | 9,646 |
| Retained literal newline sequences | 550 entries per input |
| False removals on handoff | 0 |

The capability hold is intentionally wider than proven nonzero loss. D lacks the columns for all 19,203 skill field instances. M has 19,194 observed and 9 incomplete eligible skill instances. The source pair supports no claim of cross-release stability or official display authentication.

State integrity returned ok with zero foreign-key violations. Activation selected M at generation 3 and D at 4, rechecking 2,996 contexts each way. Re-ingesting M returned snapshot 1, noop true, while D remained selected at generation 4.

## Inventory and zero-write evidence

The audit ran on an isolated text-tree extraction from TL commit 5ec159e2c37ce1f2b887054f58f98de4b5bff32b. File names, sizes, mtimes and SHA-256 were equal before and after across 1,833 files including State DB. Audit reported 1,824 global streams and 245,525 lines. The 220,308 literals comprised 13,885 unique exact links, 1,745 shared exact links, 4,315 whitespace-only links and 200,363 without a literal link. There were 2,337 regular rules, 344 splitters, 15,404 blank and 7,132 other lines. Conflicts comprised 2,784 exact groups and 75 fully trimmed groups.

| First signal | Distinct DB keys | Field instances |
|---|---:|---:|
| Literal | 15,266 | 27,644 |
| Whitespace | 4,272 | 4,352 |
| Regular fallback | 1,557 | 2,186 |
| Splitter candidate | 8,549 | 12,871 |
| No signal | 15,610 | 29,901 |
| Total | 45,254 | 76,954 |

A separate read-only scan of the local checkout at ecc69062ca9e1431f699cbdc4b51326fe12a5153 found 1,825 streams and 245,740 lines, including local overlays after exclusions. These figures use different inputs. Audit labels checkout and decoded stream manifests separately and leaves unavailable Git blob evidence null. It refuses nonempty WAL and rollback journals without attempting recovery. Regex results are Python lookup signals only. Splitter candidates do not prove rendered translations.

No corpus edits or deployment actions were performed. M2, M3, M4, old Stage 4B and pilot execution remain deferred. No independent approval is claimed. Require independent APPROVED_FOR_MERGE and explicit Maintainer GO before readiness or merge.
