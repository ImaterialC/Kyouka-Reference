# Kyouka Reference

> **This is a research/reference repository — NOT the production application repository.** The production desktop application is maintained in `ImaterialC/Kyouka-Asset-Explorer-Beta`. This repository is not a place to ship application features or silently stage code for Beta.

Kyouka Reference preserves research artifacts, acquired sample inputs, review packages, and the evidence trail needed to assess work in the companion application repository. Historical files are retained for provenance; their presence does not mean a proposal is current or approved.

## Repository roles

1. **Sandbox** — isolated research prototypes and their synthetic tests. The hardened Coneshell V3 reader is in [`sandbox/coneshell-v3/`](sandbox/coneshell-v3/). It is a read-only research candidate, not an integrated Beta component.
2. **Sample Staging** — source samples preserved as inputs for controlled inspection. See [`sample/MANIFEST.md`](sample/MANIFEST.md). The manifest now records verified local MD5 and SHA-256 digests for all 18 files; the sample binaries themselves remain unchanged. Do not modify the existing sample files as part of documentation cleanup.
3. **AI Comms** — dated handoffs, acquisition reports, and the active [`comms/BOARD.md`](comms/BOARD.md). The board is the current status index; dated reports remain the underlying evidence.
4. **Archive** — superseded plans, historical transcripts, closure reports, and out-of-scope research preserved for traceability. Archive content is intentionally excluded from the AI code bundle while its file paths remain visible in the repository tree index.

## Evidence labels

Use these labels consistently. A status applies only to the scope stated beside it.

- **VERIFIED** — evidence was inspected for the stated claim and scope; it does not automatically imply independent review or wider product acceptance.
- **RESEARCHER-REPORTED** — reported by an investigator but still awaiting maintainer replay or independent reproduction.
- **OPEN** — the gate or question remains unresolved.
- **UNKNOWN** — available evidence does not establish the answer.
- **NOT AUTHORIZED** — no approval exists to proceed.
- **ARCHIVED / OUT OF SCOPE** — retained for reference but not part of the active workstream.

## Current boundaries

- PR #8 merged the hardened Coneshell V3 reader into this repository under `sandbox/coneshell-v3/`. It remains a **synthetic, research-only** package; Phase B acceptance blockers remain.
- M4A Stage A acquisition is **VERIFIED for Windows TruthVersion 10071800 only**. This is an acquisition-scope status, not proof of CDB decryption, publisher-signature acceptance, or `0004` semantics. See [the dated acquisition report](comms/2026-12-04/2026-12-04_Operator_CDB-Acquisition-Stage-A.md).
- **CDB Phase C is NOT AUTHORIZED.** No CDB writer, signer, repacker, game-runtime Apply/Replace path, or Beta integration is approved.
- `0004.cdb` and its detached `.sig` remain **UNKNOWN**. The existing staged `.z01/.z02/.zip` files are not treated as a proven decoded `0004.cdb`.
- Historical ZIP snapshots under `Archive/` are retained pending member-by-member SHA-256 parity verification. No ZIP is removed merely because its contents appear redundant.
- The separate `IL2CPP` sample inspection is archived and out of scope for the current CDB workstream.

## Root Compatibility Paths

The following seven root files are deliberately retained at their historical paths because archived Beta material refers to them. Do not rename, move, replace with pointer stubs, or repurpose them as part of reorganization:

- `2neon.txt`
- `2Qwen.txt`
- `3qwen.txt`
- `5qwen.txt`
- `Qwen1.txt`
- `Coneshell_V3_Qwen2_Code_Audit.md`
- `Coneshell_V3_Independent_RedTeam_Validation.md`

The `review/coneshell-v3-phase-b-gpt6-r1` branch is also retained because historical Beta records link to it by branch name.

## Navigation

| Location | Purpose |
|---|---|
| `sandbox/coneshell-v3/` | Hardened Coneshell V3 research candidate and synthetic CI |
| `sample/` | Staged source inputs and sample manifest |
| `comms/BOARD.md` | Single active status board |
| `comms/YYYY-MM-DD/` | Dated handoffs and operational reports |
| `Archive/plans/` | Superseded planning drafts |
| `Archive/transcripts/` | Historical AI/research transcripts |
| `Archive/reports/` | Dated closure and out-of-scope reports |

The companion Beta repository has **not** been modified by this reorganization. Research artifacts must not be treated as production capabilities until their explicit gates and approvals are satisfied.
