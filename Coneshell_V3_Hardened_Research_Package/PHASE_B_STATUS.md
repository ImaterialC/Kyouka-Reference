# Coneshell V3 reader — Phase B status

**Status:** hardened synthetic research prototype; **not approved for Kyouka integration**.

## Completed in this branch

- Read-only V3 parser with the 316-byte header boundary and source-defined AES preprocessing.
- Separate mandatory-by-default RSA publisher verification and AES-GCM authentication. Explicit signature skip is `partial` (exit 2); invalid/missing certificate/signature cannot produce `complete` or promote output.
- Exact 472-byte certificate / 524-byte tally handling; certificate transform follows the pinned source's final-byte trim. Synthetic end-to-end certificate/RSA test added.
- Expected size, manifest MD5, input SHA-256, and output SHA-256 are acceptance gates.
- Signed little-endian Int32 prefix, raw LZ4 decoding with in-loop bounds, expansion-ratio limit, and conservative workspace estimate.
- SQLite read-only validation; `quick_check` must return exactly `ok`; schema inventory is bounded and includes internal tables such as `sqlite_stat1`.
- Input/output/report/certificate/tally path-alias checks; symlink/reparse rejection; existing destination safety; no-clobber atomic promotion when overwrite is disabled.
- Stable CLI outcomes: complete 0, failed 1, explicit partial 2, unsupported 3, usage 64.
- No UnityPy dependency, no CDB writer, no signature generation, no 0004 support, no game sample/certificate/tally/private key.

## Validation performed here

| Check | Result |
|---|---|
| `python -m compileall -q coneshell_v3.py test_coneshell_v3.py` | Passed |
| `python -m pytest -q` | **31 passed** |
| Python | 3.13.5 |
| cryptography | 46.0.4 |
| SQLite library | 3.46.1 |
| OS | Linux x86_64 |

The tests use synthetic V3 fixtures and synthetic RSA certificates. The fixture constructor exists only in the test file; there is no production writer or repacker. No Windows execution is claimed.

## Still blocked / not proven

1. The proprietary Windows TruthVersion 10071800 `0003.cdb` bytes and the actual 472-byte certificate / 524-byte tally were not available in this runtime. Therefore the Qwen-reported input SHA-256 `6d93bf48b4c8ef28bff14045c92fc056f99f786df27d6ae3d39c80f938b2a473` and output SHA-256 `e953afdb6397498226d1aacc4b8f8e22e09fca8f5661ca3be0250e901c2a2c8d` remain **RESEARCHER-REPORTED**.
2. Windows CI / real Windows filesystem behavior has not been tested by this session.
3. A separate independent reviewer must inspect this revised exact source and run its tests. This work is not the independent second-pass approval required by Phase B.
4. The discrepancy between 2,024 hashed SQLite tables and 2,030 SQL export files remains unresolved. This reader can produce the complete bounded schema inventory; it does not prove table equality.
5. `0004.cdb` and the detached `.sig` remain opaque. No writer, rebuild, publisher signature generation, or game/runtime acceptance path is demonstrated.

## Gate

This package is a research candidate for Phase B review only. Do not integrate it into `Kyouka-Asset-Explorer-Beta`, add it to the application dependency set, or expose a CDB edit/Apply/Replace command until the exact Windows binary replay, independent source/security review, SQLite/export reconciliation, Windows validation, and explicit GPT-6 Phase C approval are complete.
