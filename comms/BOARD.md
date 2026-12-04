# Active Research Status Board

**Last reconciled:** 2026-12-05  
**Repository:** `ImaterialC/Kyouka-Reference`  
**Companion application repository:** `ImaterialC/Kyouka-Asset-Explorer-Beta` — not modified by this cleanup.

This board is the active status summary. Detailed evidence remains in the dated reports and linked review records. Statuses are scoped and must not be promoted beyond the evidence listed.

## Current gates

| Workstream / gate | Status | Scope and evidence |
|---|---|---|
| M4A Stage A acquisition | **VERIFIED — Windows TruthVersion 10071800** | Live CDN acquisition scope documented in [the 2026-12-04 operator report](2026-12-04/2026-12-04_Operator_CDB-Acquisition-Stage-A.md). This verifies acquisition only; it does not establish CDB decode or runtime acceptance. |
| PR #130 Stage A safeguards | **MERGED** | F1–F6 closure work is merged in the Beta repository. Historical closure reports are preserved under `Archive/reports/2026-12-04/stage-a/`. |
| Gate 1 — synthetic vector | **VERIFIED — synthetic only** | The synthetic vector validates the tested fixture path; it is not a retail CDB replay or independent live-certificate proof. |
| Gate 2 — dual implementation / replay | **RESEARCHER-REPORTED — pending maintainer replay** | Reported results are not maintainer-verified. Do not mark this gate verified until exact inputs and outputs are independently replayed. |
| Gate 3 | **OPEN** | Required reconciliation/review work is incomplete. |
| Gate 4 | **OPEN** | Required independent acceptance work is incomplete. |
| CDB Phase C | **NOT AUTHORIZED** | No writer, signer, repacker, rebuild, Apply/Replace, runtime acceptance, or production integration is approved. |
| `0004.cdb` / detached `.sig` | **UNKNOWN** | The staged split ZIP volumes and signature sidecar have not established the `0004.cdb` format or authenticity semantics. The Coneshell reader does not support `0004`. |
| IL2CPP sample inspection | **ARCHIVED / OUT OF SCOPE** | The 2026-12-04 inspection is preserved under `Archive/reports/2026-12-04/il2cpp/`; it is not evidence about CDB cryptography or `0004`. |

## Coneshell V3 research package

PR #8 is merged in Kyouka Reference. The candidate lives at [`sandbox/coneshell-v3/`](../sandbox/coneshell-v3/), with the cross-platform synthetic workflow at `.github/workflows/coneshell-v3-research.yml`.

The current package has synthetic Windows and Ubuntu CI evidence. This does not close the independent certificate golden-vector, maintainer replay of the actual Windows `0003.cdb`/tally/certificate, full SQLite-to-SQL-export reconciliation, or separate independent review requirements. Phase B remains a research gate; Phase C remains not authorized.

## Evidence vocabulary

- **VERIFIED:** confirmed for the specific scope stated; never generalize it automatically.
- **RESEARCHER-REPORTED:** reported evidence awaiting maintainer replay or independent reproduction.
- **OPEN:** incomplete gate.
- **UNKNOWN:** not established by the currently available evidence.
- **NOT AUTHORIZED:** explicit approval is absent.
- **ARCHIVED / OUT OF SCOPE:** preserved history, not active evidence for this workstream.

## Preservation notes

- Seven Beta-linked root compatibility files remain at their original paths.
- The `sample/` inputs remain unchanged; `sample/MANIFEST.md` is documentation only and its SHA-256 fields are deliberately pending local hashing.
- Three historical ZIP snapshots remain in `Archive/`: member-by-member SHA-256 parity has not yet been independently verified, so cleanup does not delete them.
- Beta repository files and the historical review branch link have not been changed.
