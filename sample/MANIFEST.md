# Sample Staging Manifest

**Purpose:** inventory of the 18 sample files present in Sample Staging. The files themselves are preserved unchanged.

**Digest provenance:** the MD5 and SHA-256 values below are the verified local byte digests supplied by Antigravity after read-only inspection. The sample files were not modified. These are content hashes, not Git blob identifiers.

| Filename | Category | Size (bytes) | MD5 | SHA-256 |
|---|---|---:|---|---|
| `0000011.unity3d` | Unity asset | 3,148 | `5e15c9685c0e9bbc1b97759d352d6488` | `4c6e682d9f09b996e769ce533e7443c1aef06c42fcf999f5cf0e2f1b63523494` |
| `1001012.unity3d` | Unity asset | 21,354 | `12feafa5793939ebd679dc9d85968964` | `c7b14c38892f811398e4a249661cff827322ff499db819c67a2c55adc031dd3a` |
| `1209003.unity3d` | Unity asset | 24,482 | `f6513c0822d16f6c9768f24bf8d64edb` | `fe121177c8bda3f92df9fdec6e07d9c06a325b556c907ee257c65742805589ef` |
| `1236001.unity3d` | Unity asset | 19,623 | `4eae5c720b427b775882fadfd55a3b59` | `25904609e52a037e1306dc36154223b9466950827c4f9cbaa1853b19fe1ae05c` |
| `2103004.unity3d` | Unity asset | 12,664 | `6e81183e2ae31bf1b6592c5a4eb3f57b` | `6d36d20acd950a16ef31ed980b78553c079ac8408873db3b1e78d3e2cf5f992a` |
| `3006001.unity3d` | Unity asset | 12,550 | `64438273bc07885ce94553baf9c6b3d4` | `5e7c0dd2b3184ca53ffde2505cc5ea265bb28a82975986eea6d7f2ed4d9c28a5` |
| `4007003.unity3d` | Unity asset | 9,529 | `11ab5eb6cb761a8e0af59c31b26c4db9` | `2dbaf7009c82e07826e6a98d55fa6bdae9ece3b06ed4c6655c618c5b1a093157` |
| `5004408.unity3d` | Unity asset | 2,666 | `e491765c6f581fbc0a84b2a6ddaa5604` | `7bd65c0984b5984ccfd43ca5ddc80b8c199683488dd6f175a33c73ea1ffd19bd` |
| `6052110.unity3d` | Unity asset | 4,177 | `f4a0b1a78de7b8693c021370dc772634` | `03aa480e9cc3dee83008b44aac918dcff241717429b04395cacb3164c8c95a8c` |
| `7025000.unity3d` | Unity asset | 7,001 | `3d3f850384101ceb3c6efd4a3d428c28` | `4dfb64054ae3599d903d79b3c1237e40c0306deee8a707cc47729443b7e15aa3` |
| `9100312.unity3d` | Unity asset | 6,892 | `6b04b5d05f84d6ac661194aec58ad561` | `0c3db69b204e22ee00f05076f5c59eb57a45fd49131f5fa8b7f830e92d450316` |
| `9500017.unity3d` | Unity asset | 5,039 | `e44e794c09f22e579827179ce0eb0fbc` | `095d91f1d623d83c31cadfcd34a3b6c46b69fa25188d5cf6132dc9dc7fc72aa1` |
| `movie_210800901.unity3d` | Unity subtitle MonoBehaviour (SubtitleData — recordList, 28 JP lines) | 3,005 | `19592f26611f2a1bd6a3d25bcbcb3623` | `5a9c8dfb6540f84286dcbbb233dff592224b0c638f7c1ee2aba73b5876845b06` |
| `masterdata_master_0003.cdb` | CDB sample (0003) | 30,506,739 | `94cbee8de322e37c14764107de642741` | `6d93bf48b4c8ef28bff14045c92fc056f99f786df27d6ae3d39c80f938b2a473` |
| `masterdata_master_0004.cdb.sig` | Signature sidecar (0004 set) | 256 | `d6846173542abd47ac4d50be88b6d9de` | `2830bebdcac6fcef426979c6b0a82d229fc4cb835cd7bca790420f9deb684e60` |
| `masterdata_master_0004.z01` | Split ZIP volume (0004 set) | 52,428,800 | `e2d6d265aa1b9b579c6967420a560632` | `a3d55b73564a36596574fcf7c6b44b009f023bd8e641e347a44d64b9b996de06` |
| `masterdata_master_0004.z02` | Split ZIP volume (0004 set) | 52,428,800 | `e380cb9b60f936fd05ea60e0b0ac9d4b` | `11c60c20b45767cf967b724ad521a3264c170bf6571527e98a9b391235d9828f` |
| `masterdata_master_0004.zip` | Split ZIP volume (0004 set) | 7,987,390 | `8182cb34e799dcef03fb7bd2c1519e5a` | `d12987fa82d93beeed285b6553e82db0b7262d7c51843865572c349cf9e10bc7` |

**File count:** 18  
**Combined size:** 143,484,115 bytes

## Handling notes

- These are staged research inputs, not application resources or an authorization to process/rebuild game data.
- `movie_210800901.unity3d` is identified as a Unity subtitle MonoBehaviour containing `Elements.SubtitleData` and `recordList` with 28 Japanese lines; it is not classified as a video asset.
- The `.z01`, `.z02`, and `.zip` files are listed as a split ZIP set; this manifest does not assert that a standalone `masterdata_master_0004.cdb` is present.
- The `0004` signature sidecar and split archive contents remain unverified for format/authenticity semantics.
- Re-check these digests against the original local sample files before any future sample migration or replacement.
