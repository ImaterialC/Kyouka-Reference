# Sample Staging Manifest

**Purpose:** inventory of the 18 sample files present before this documentation-only reorganization. The files themselves are preserved unchanged.

**Hash status:** SHA-256 values must be calculated from local file bytes. No Git blob SHA-1 is presented as a SHA-256 value.

| Filename | Category | Size (bytes) | SHA-256 |
|---|---|---:|---|
| `0000011.unity3d` | Unity asset | 3,148 | PENDING LOCAL HASH |
| `1001012.unity3d` | Unity asset | 21,354 | PENDING LOCAL HASH |
| `1209003.unity3d` | Unity asset | 24,482 | PENDING LOCAL HASH |
| `1236001.unity3d` | Unity asset | 19,623 | PENDING LOCAL HASH |
| `2103004.unity3d` | Unity asset | 12,664 | PENDING LOCAL HASH |
| `3006001.unity3d` | Unity asset | 12,550 | PENDING LOCAL HASH |
| `4007003.unity3d` | Unity asset | 9,529 | PENDING LOCAL HASH |
| `5004408.unity3d` | Unity asset | 2,666 | PENDING LOCAL HASH |
| `6052110.unity3d` | Unity asset | 4,177 | PENDING LOCAL HASH |
| `7025000.unity3d` | Unity asset | 7,001 | PENDING LOCAL HASH |
| `9100312.unity3d` | Unity asset | 6,892 | PENDING LOCAL HASH |
| `9500017.unity3d` | Unity asset | 5,039 | PENDING LOCAL HASH |
| `movie_210800901.unity3d` | Unity video asset | 3,005 | PENDING LOCAL HASH |
| `masterdata_master_0003.cdb` | CDB sample (0003) | 30,506,739 | PENDING LOCAL HASH |
| `masterdata_master_0004.cdb.sig` | Signature sidecar (0004 set) | 256 | PENDING LOCAL HASH |
| `masterdata_master_0004.z01` | Split ZIP volume (0004 set) | 52,428,800 | PENDING LOCAL HASH |
| `masterdata_master_0004.z02` | Split ZIP volume (0004 set) | 52,428,800 | PENDING LOCAL HASH |
| `masterdata_master_0004.zip` | Split ZIP volume (0004 set) | 7,987,390 | PENDING LOCAL HASH |

**File count:** 18  
**Combined size:** 143,484,115 bytes

## Handling notes

- These are staged research inputs, not application resources or an authorization to process/rebuild game data.
- The `.z01`, `.z02`, and `.zip` files are listed as a split ZIP set; this manifest does not assert that a standalone `masterdata_master_0004.cdb` is present.
- The `0004` signature sidecar and split archive contents remain unverified for format/authenticity semantics.
- Replace each `PENDING LOCAL HASH` only after computing SHA-256 over the exact local bytes. Do not substitute Git blob SHA-1 values.
