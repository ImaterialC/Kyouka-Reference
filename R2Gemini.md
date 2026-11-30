**Created:** 11/30/2026 18:57:45  
**Updated:** 11/30/2026 18:57:45  
**Exported:** 11/30/2026 19:00:38  

## Gemini:

Saya tidak dapat mengakses langsung tautan repositori GitHub yang Anda bagikan (`Kyouka-Reference`, `Kyouka-Asset-Explorer`, dan `priconne-asset-extractor`). Oleh karena itu, kritik dan penyempurnaan di bawah ini disusun berdasarkan isi dokumen audit `R2Qwen.md` yang Anda lampirkan—berfokus pada **celah teknis di dalam usulan patch R2 itu sendiri**, risiko bug nyata di Windows/SQLite/PyInstaller, serta potensi pemborosan token Codex yang belum tertutup\[R2Qwen.md\].

`​`​`markdown
# R2-B — Meta-Audit & Penyempurnaan Patch R2 (Berbasis R2Qwen.md)
**Cakupan:** Validasi silang terhadap usulan patch R2 + deteksi bug tersembunyi (Windows, SQLite, FTS5, PyInstaller, Codex token budget).
**Catatan keterbatasan:** File asli v1.3 (`00_`–`04_`, `PHASE_1`–`PHASE_6`, dan `resolver-rule-table.md`) belum diverifikasi langsung; item bertanda `[VERIFY IN v1.3]` wajib dicek ke dokumen asli sebelum freeze.

---

## 1. Perbaikan Kritis pada Usulan Patch R2 (Bug & Ambiguitas di Patch-nya Sendiri)

### G1 — R2-B1 Jangan Menyisakan Dua Opsi (Kunci ke `resolver-rules.json` + SQL Terparameter)
**Masalah pada usulan R2-B1:** Menyediakan opsi "derive SQL dari kolom MD" sekaligus "alternatif `config/resolver-rules.json`" berisiko membuat kontrak tidak tegas. Jika opsi parsing SQL dari Markdown yang dipakai, Codex harus menulis parser SQL mini untuk membedakan `WHERE` sampel (`WHERE u.unit_id=100101`) dari `WHERE` fungsional yang sah—rawan bug dan boros token.
**Penyempurnaan (kunci 1 jalur saja):**
- Jadikan `config/resolver-rules.json` (dibuat sekali di Phase 0b) sebagai **satu-satunya** artefak runtime yang dibaca resolver.
- Jangan suruh Codex merakit query dari array `joins:[{left,right,on}]`. Simpan langsung **template SQL terparameter yang sudah terverifikasi** (`"sql": "SELECT ... WHERE u.unit_id = ?"`) plus daftar `param_names` dan `patterns` (sudah berbentuk array JSON).
- Markdown `resolver-rule-table.md` tetap menjadi sumber kebenaran dokumentasi + diverifikasi oleh test paritas `MD <-> JSON`.

### G2 — R2-B2 Kurang Aturan `NULL`, Tipe Data, dan Tidak Perlu Parser `;`/`and` di Runtime
**Masalah pada usulan R2-B2:**
- Jika hasil query SQL mengembalikan `NULL` (`None`) pada kolom placeholder (mis. `<still_id>` atau `<unit_id//100>`), evaluasi `None // 100` akan melempar `TypeError`, atau interpolasi naif menghasilkan string `..._None.unity3d`.
- Jika R2-B1 sudah dikunci ke `resolver-rules.json`, memecah sel berdasarkan `";"` atau `" and "` cukup dilakukan di skrip/test paritas, bukan di runtime resolver.
- Regex `[a-z0-9_/.]` perlu dicek terhadap manifest live: pastikan tidak ada nama bundle sah yang mengandung tanda hubung `-` atau huruf kapital.
**Patch tambahan (English, untuk `03_` / `PHASE_2`):**
`​`​`text
Resolver placeholder evaluation rules:
- If any required placeholder column value is NULL/None, skip emitting that candidate
  (never raise TypeError on //N or emit literal "None").
- For <column//N>, coerce/validate integer before Python floor division; log and skip
  non-integer values.
- Store concrete CDN patterns as a JSON list of strings in config/resolver-rules.json;
  runtime code never parses prose or ";"/ " and " delimiters from Markdown.
`​`​`

### G3 — Bug Path Windows pada Patch R2-C9 (`ATTACH DATABASE`)
**Masalah pada usulan R2-C9:**
Usulan `ATTACH DATABASE 'file:<prev>?mode=ro&immutable=1' AS prev` akan **gagal/rusak di Windows** jika path mengandung spasi, karakter `#`, `?`, `%`, atau tanda kutip tunggal `'` (mis. folder user `D:\User's Data\...`), karena string URI tidak di-encode dan diinterpolasi langsung ke SQL.
**Patch perbaikan (English, untuk `PHASE_4`):**
`​`​`text
Open diff connection with sqlite3.connect(":memory:", uri=True).
Build each read-only URI via Path(path).resolve().as_uri() + "?mode=ro&immutable=1"
(properly percent-encoding spaces, #, ?, %) and bind it as a SQL parameter:
  conn.execute("ATTACH DATABASE ? AS prev", (prev_uri,))
  conn.execute("ATTACH DATABASE ? AS curr", (curr_uri,))
Never string-interpolate filesystem paths into ATTACH statements.
`​`​`

### G4 — R2-C1 & R2-C2: Kontrak FTS5 Masih Menyisakan 3 Jebakan SQLite
**Masalah pada usulan R2-C1 & R2-C2:**
1. **Konflik transaksi:** R2-C1 menyebut "single writer transaction" untuk `DELETE` + set `'building'`, sementara Fase 2 mengisi secara *chunked*. Jika semua dalam 1 transaksi, status `'building'` tidak terlihat; jika dipecah, harus ditegaskan urutan commit-nya.
2. **Syarat tabel bukan contentless:** R2-C2 memakai `LIKE` ke `fts_db_text.content`. Di SQLite FTS5, `LIKE` terhadap kolom tabel FTS5 **gagal/mengembalikan NULL** jika tabel dibuat sebagai *contentless* (`content=''`).
3. **Full scan tanpa batas pada query 1–2 karakter:** Mencari 1 karakter Jepang (mis. `あ` atau `の`) dengan `LIKE` bisa menghasilkan puluhan ribu baris dan membuat UI membeku. Selain itu, pastikan tokenizer dikunci eksplisit (mis. `trigram`) agar Codex tidak memakai default `unicode61` yang memecah teks Jepang secara salah.
**Patch tambahan (English, untuk `03_` §5 A5 & `PHASE_2`):**
`​`​`text
FTS5 contract clarifications:
- fts_db_text MUST be a stored-content FTS5 table (NEVER content='') using
  tokenize='trigram'.
- Rebuild lifecycle:
  (1) Commit 1: DELETE FROM fts_db_text; set fts_meta db_status='building', db_sha256=NULL.
  (2) Chunked commits: insert rows in batches; abort cleanly on cancellation.
  (3) Final commit: set db_status='ready', db_sha256=<curr_sha256>; optionally run
      INSERT INTO fts_db_text(fts_db_text) VALUES('optimize').
- <3-char LIKE fallback on fts_db_text.content MUST enforce ESCAPE '\', a hard SQL LIMIT
  (e.g., 500), and worker-side cancellation so 1-2 char CJK queries never flood the UI.
`​`​`

### G5 — R2-C3: Paradoks `reindex_workspace()` + Normalisasi Path Windows
**Masalah pada usulan R2-C3:**
Mengandalkan join `output_path` ke `StateStore.local_inventory.output_path` hanya bisa **memvalidasi/memangkas** entri yang hilang dari disk, tetapi tidak bisa memulihkan file *orphan* di disk jika `state.db` baru dibuat ulang. Selain itu, di Windows, perbedaan huruf besar/kecil drive (`D:\` vs `d:\`) dan separator (`\` vs `/`) akan membuat join `output_path` gagal cocok.
**Penyempurnaan:**
- Simpan `local_inventory.output_path` sebagai **path relatif terhadap workspace root dengan separator POSIX (`/`)**, bukan path absolut Windows.
- Tegaskan apakah `output_path` menunjuk ke **file** atau **direktori output** (krusial untuk bundle UnityPy yang mengekstrak banyak sprite/sub-aset dalam satu folder).
- Pisahkan perilaku `reindex_workspace()` menjadi dua hasil eksplisit: (a) hapus/tandai baris `local_inventory` yang file-nya hilang di disk, dan (b) laporkan direktori di disk yang tidak punya baris di `local_inventory` sebagai `untracked` (atau cocokkan hanya jika `(logical_path, md5[:8])` unik di `cdn_entries`, jangan pernah mengarang MD5 penuh).

### G6 — R2-C5 & R2-C6: Skenario Handoff Tertunda & Aset Tanpa Tahap Convert
**Masalah pada usulan R2-C5 & R2-C6:**
- Untuk R2-C6: **Pilih satu sekarang**—rekomendasi kuat: **hapus `workspace/raw/`** dan jadikan cache content-addressed sebagai satu-satunya penyimpan raw agar tidak menggandakan pemakaian disk.
- Untuk R2-C5: Bagaimana jika `keep_raw_originals=False` memangkas cache setelah convert, lalu 10 menit kemudian pengguna menekan tombol **Handoff** di GUI untuk aset tersebut? Dan bagaimana untuk aset yang berhenti di tahap `extracted` (tanpa `convert`)?
**Patch tambahan (English, untuk `PHASE_3`):**
`​`​`text
Cache & pruning semantics:
- Remove workspace/raw/ from all layouts; content-addressed cache is the sole raw store.
- When keep_raw_originals=False, prune cached raw ONLY after the asset reaches its
  terminal requested stage (convert if applicable, else extract) AND no queued handoff
  references (pool, md5_hash).
- On-demand later handoff: if the raw file was previously pruned from cache, re-fetch it
  into cache (verifying MD5) before copying to handoff; never crash with FileNotFoundError.
`​`​`

### G7 — R2-C7: Risiko Folder Read-Only untuk `get_runtime_root()` di Windows
Menyimpan `config/user_labels.json` dan `settings.json` di `get_runtime_root()/config/` sudah tepat untuk mode portable, tetapi pastikan `03_` menegaskan kontrak Windows-nya: apakah Kyouka v2 **strictly portable** (wajib dijalankan di folder writable; jika gagal tulis saat startup tampilkan pesan jelas) atau jatuh ke `%LOCALAPPDATA%\KyoukaAssetExplorer`. Jangan biarkan Codex mengarang fallback sendiri.

---

## 2. Celah Risiko Baru yang Belum Ditangkap R2Qwen.md `[VERIFY IN v1.3]`

### N1 — `multiprocessing.freeze_support()` Wajib untuk Windows + PyInstaller + `ProcessPool(spawn)`
**Risiko (BLOCKER di Phase 6):** Di Windows, aplikasi frozen PyInstaller yang menjalankan `ProcessPoolExecutor` (mode `spawn`) **akan mengalami infinite fork-bomb** jika `multiprocessing.freeze_support()` tidak dipanggil paling awal di entrypoint (`__main__.py` / launcher GUI) *sebelum* inisialisasi PySide6 atau modul berat lainnya.
**Patch (untuk `PHASE_3` & `PHASE_6`):**
`​`​`text
Windows frozen multiprocessing guard:
- Call multiprocessing.freeze_support() as the first executable statement inside
  if __name__ == "__main__": in both CLI and GUI entrypoints (before QApplication init).
- Add a frozen Phase 6 smoke test that actually executes a 1-item ProcessPool extract job
  to prove no spawn recursion occurs.
`​`​`

### N2 — `db_delta` `EXCEPT` Crash Saat Schema `master.db` Berubah Antar-Update Priconne
**Risiko (TINGGI di Phase 4):** Update live Priconne JP sesekali menambah kolom baru pada tabel `master.db`. Jika `db_delta` memakai `SELECT * FROM curr.t EXCEPT SELECT * FROM prev.t`, SQLite akan langsung crash dengan `OperationalError: SELECTs to the left and right of EXCEPT do not have the same number of result columns`.
**Patch (untuk `PHASE_4`):**
`​`​`text
Schema-drift resilience in db_delta:
- Before diffing a shared table, inspect PRAGMA prev.table_info(t) and curr.table_info(t).
- Report added/removed columns as table_schema_changes.
- Run row-level EXCEPT / diff ONLY over the ordered intersection of common quoted columns
  (never SELECT *).
`​`​`

### N3 — Shutdown & Pembatalan Worker Saat GUI Ditutup Paksa di Windows
**Risiko (SEDANG di Phase 3 / Phase 5B):** Jika pengguna menutup jendela PySide6 saat download atau `ProcessPoolExecutor` masih berjalan, worker anak di Windows bisa menggantung (*orphan process*) dan mengunci file `state.db` atau file di `workspace/`.
**Patch (untuk `PHASE_5B`):**
`​`​`text
GUI closeEvent contract:
- Trigger cancellation event, cancel pending futures, call executor.shutdown(wait=False,
  cancel_futures=True) (and terminate stuck worker processes on timeout), and cleanly
  close SQLite connections before exiting.
`​`​`

---

## 3. Penajaman Disiplin Token Codex (Tambahan untuk R2-M1 & R2-M9)

1. **Cegah false-positive di `test_cut_absence.py` (R2-M1):** Jangan pakai grep mentah ke seluruh repo atau menyertakan komentar/test file sendiri (karena komentar larangan atau file test itu sendiri berisi kata `reinject_db`). Batasi pemindaian ke `src/kyouka/**/*.py` dengan mengabaikan komentar (atau pakai Python `tokenize` untuk memeriksa token `NAME`/`STRING` saja).
2. **Circuit breaker anti-thrashing untuk Codex:** Tambahkan aturan keras di `03_` G8: jika kegagalan test/lint yang sama berulang **maksimal 3 kali**, Codex WAJIB berhenti dan melaporkan traceback ringkas + hipotesis, bukan terus mencoba variasi acak yang membakar kuota token.
3. **Format Exit Report ultra-ringkas:** Batasi Exit Report tiap fase hanya berisi: daftar file berubah (`git status --short`), hasil akhir `ruff` + `pytest` (1 baris ringkasan), dan daftar signature publik baru (jika ada). Hindari narasi panjang yang memperbesar konteks fase berikutnya.
4. **Satu sumber kebenaran sebelum freeze:** Setelah semua patch R2 + R2-B masuk, terbitkan **v1.4 final** yang bersih (tanpa catatan "opsi A atau opsi B" yang tersisa), lalu baru jalankan Codex per fase.

---

## 4. Ringkasan Prioritas Tambahan (Pelengkap Urutan R2)
- **Sebelum freeze `03_`:** Kunci G1 (JSON + SQL terparameter saja), G2 (`NULL` guard), G6 (hapus `workspace/raw/`), G7 (aturan writability), dan aturan circuit breaker Codex.
- **Sebelum Phase 2:** Tambahkan G4 (FTS5 non-contentless + `trigram` + `LIMIT` pada `LIKE`).
- **Sebelum Phase 3:** Tambahkan N1 (`freeze_support()`), G6 (re-fetch untuk handoff tertunda), dan klarifikasi `output_path` file vs direktori (G5).
- **Sebelum Phase 4:** Ganti implementasi R2-C9 dengan G3 (`as_uri()` + parameter binding) dan tambahkan N2 (ketahanan schema-drift `EXCEPT`).
- **Sebelum Phase 5A/5B/6:** Tambahkan G5 (path relatif POSIX di `local_inventory`), N3 (clean shutdown `closeEvent`), dan frozen smoke test `ProcessPool` (N1).
`​`​`

Catatan penting: seluruh temuan di atas mengkritisi kontrak dan patch yang tercantum di `R2Qwen.md`\[R2Qwen.md\]. Jika Anda ingin saya melakukan audit langsung terhadap isi file rencana v1.3 (`00_`–`04_`, `PHASE_1`–`PHASE_6`, serta `resolver-rule-table.md`) untuk mengecek item bertanda `[VERIFY IN v1.3]` sekaligus menyusun patch siap-commit, silakan tempel atau unggah isi file tersebut di sini dan saya akan mengerjakannya berdasarkan konten tersebut.

Powered by Gemini Exporter (https://www.ai-chat-exporter.com)
