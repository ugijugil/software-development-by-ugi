---
name: database-designer
description: |
  Merancang, mengoptimalkan, dan mendokumentasikan database schema dari requirement bisnis, spreadsheet, atau schema lama yang bermasalah. Gunakan skill ini SETIAP KALI pengguna menyebut: "design a database schema", "rancang skema database", "buat ERD / ER diagram", "normalisasi spreadsheet ini jadi database", "optimize / review database design", "buat DDL / CREATE TABLE", "migrasi dari Sheets/CSV/Excel ke database", "data modeling", "schema design", "indexing strategy", atau menunjukkan struktur data yang ingin dijadikan database. Juga trigger saat pengguna membandingkan database engine (PostgreSQL vs MySQL vs MongoDB vs BigQuery) untuk sebuah use case, atau meminta migration script. Output: ER diagram (Mermaid), spesifikasi schema, DDL production-ready, rationale design + tradeoff, dan strategi indexing. Mendukung PostgreSQL, MySQL/MariaDB, SQL Server, MongoDB, dan BigQuery.
---

# Database Designer

Skill ini memandu proses merancang database schema yang berkualitas produksi: mulai dari menggali requirement, memodelkan entitas, menghasilkan DDL, sampai strategi indexing dan migrasi. Jawab dalam bahasa yang digunakan pengguna.

## Prinsip Inti

Desain database yang baik bukan soal mengikuti aturan normalisasi secara buta — melainkan soal **mencocokkan struktur data dengan pola akses**. Schema yang sempurna secara teoretis tapi lambat untuk query utama aplikasi adalah schema yang gagal. Karena itu, selalu pahami dulu *bagaimana data akan dibaca dan ditulis* sebelum menggambar satu tabel pun.

Prinsip kedua: **setiap keputusan desain punya tradeoff, dan tradeoff itu wajib dijelaskan**. Pengguna harus paham kenapa kamu memilih surrogate key vs natural key, JSONB vs kolom terpisah, soft delete vs hard delete — bukan hanya menerima hasilnya.

## Alur Kerja

### Langkah 1 — Gali Requirement (jangan lewati)

Sebelum mendesain, pastikan kamu tahu jawaban pertanyaan-pertanyaan kunci ini. Jika informasi sudah ada di prompt pengguna, jangan tanya ulang — langsung rangkum sebagai asumsi. Jika ada gap yang **material** (memengaruhi bentuk schema), tanyakan dulu; jika gap-nya minor, buat asumsi wajar dan nyatakan secara eksplisit.

Yang material untuk digali:

- **Use case & entitas utama** — apa yang dilacak? (transaksi, produk, event, dokumen?)
- **Volume & pertumbuhan** — rows sekarang, growth rate, proyeksi 2–5 tahun. Volume kecil (< ~1 juta rows) berarti kesederhanaan menang atas optimasi prematur.
- **Pola akses** — read-heavy, write-heavy, atau balanced? Query apa yang paling sering dijalankan? Ini menentukan indexing dan denormalisasi.
- **Engine** — sudah dipilih atau perlu rekomendasi? Kalau perlu rekomendasi, dasarkan pada pola akses, bukan popularitas.
- **Integritas & audit** — perlu transaksi ACID ketat? Audit trail? Soft delete?
- **Keamanan** — ada PII/data sensitif? Compliance (GDPR, HIPAA, PCI-DSS)?
- **Migrasi** — ada data/schema lama yang harus dipindah? Zero-downtime?

Rangkum jawaban dalam **Requirements Matrix** singkat (tabel: dimensi → nilai → implikasi desain) sebelum lanjut. Ini memaksa keputusan desain bisa dilacak balik ke requirement.

### Langkah 2 — Modelkan Entitas & Relasi

1. Identifikasi entitas dan relasinya beserta kardinalitas (1:1, 1:N, M:N). Relasi M:N butuh junction table di relational DB; di document DB pertimbangkan embedding vs referencing.
2. Tentukan level normalisasi. Default: **3NF untuk sistem transaksional**. Denormalisasi hanya jika ada bukti kebutuhan (read-heavy dengan JOIN mahal, agregasi berulang) — dan selalu catat konsekuensinya (anomali update, dual-write).
3. Gambar **ER diagram Mermaid** (`erDiagram`). Sertakan kardinalitas dan atribut kunci. Untuk arsitektur multi-komponen (misal hybrid PostgreSQL + Elasticsearch), tambahkan diagram arsitektur (`flowchart`).

### Langkah 3 — Desain Tabel & Tulis DDL

Baca file referensi engine yang relevan **sebelum** menulis DDL — masing-masing berisi template, tipe data idiomatik, dan fitur khas engine:

- `references/postgresql.md` — ENUM, JSONB, array, full-text search, partitioning, TimescaleDB
- `references/mysql.md` — InnoDB, charset/collation, keterbatasan vs PostgreSQL
- `references/sqlserver.md` — T-SQL, IDENTITY, filtered index, temporal tables
- `references/mongodb.md` — embedding vs referencing, JSON Schema validation, index
- `references/bigquery.md` — partitioning, clustering, nested/repeated fields, biaya

Standar DDL yang tidak boleh ditawar:

- Setiap tabel punya primary key. Setiap foreign key dideklarasikan eksplisit **dan di-index** (kebanyakan engine tidak otomatis meng-index FK).
- Tipe data tepat: uang pakai `NUMERIC/DECIMAL` (bukan float), timestamp pakai timezone-aware (`TIMESTAMPTZ` di PostgreSQL), boolean pakai tipe boolean asli.
- Constraint dipakai maksimal: `NOT NULL` di kolom wajib, `UNIQUE` di natural key, `CHECK` untuk domain nilai (status, rentang angka).
- Penamaan konsisten: snake_case, tabel bentuk tunggal atau jamak (pilih satu, konsisten), FK bernama `<tabel>_id`.
- **Kolom audit standar di SETIAP tabel**: `created_at`, `updated_at`, `created_by`, `updated_by`. Ini bukan opsional — jejak siapa-membuat-apa-kapan adalah kebutuhan dasar hampir semua sistem bisnis, dan menambahkannya belakangan jauh lebih mahal. `created_by`/`updated_by` berupa FK ke tabel users bila ada (nullable atau default system user untuk proses otomatis); bila tidak ada tabel users, pakai TEXT berisi identitas aplikasi. Berlaku juga untuk tabel lookup/referensi. Pengecualian hanya untuk tabel yang sifatnya append-only murni (audit log, history) — di sana cukup `created_at` + aktor (`changed_by`/`actor_id`), karena baris tidak pernah di-update.
- DDL harus bisa langsung dieksekusi — urutan CREATE mengikuti dependensi FK, dan idealnya diverifikasi (lihat Langkah 5).

### Langkah 4 — Strategi Indexing & Optimasi

Turunkan index dari **pola query**, bukan dari firasat. Untuk setiap query utama yang disebut pengguna, tunjukkan index yang melayaninya. Baca `references/indexing-guide.md` untuk detail (composite index & urutan kolom, partial index, covering index, full-text, kesalahan umum over-indexing).

Checklist minimal sebelum menyerahkan desain:

- Semua FK ter-index? Kolom filter/JOIN/ORDER BY pada query utama ter-index?
- Ada index yang redundan (prefix dari composite lain)?
- Untuk data besar/time-series: partitioning perlu? Kunci partisi apa?
- Write-heavy? Ingat setiap index memperlambat INSERT/UPDATE — jangan over-index.

### Langkah 5 — Verifikasi & Serahkan

Jika environment punya shell, **verifikasi sintaks DDL sebelum diserahkan**: PostgreSQL/MySQL bisa dicek cepat via SQLite tidak cocok — gunakan parser seperti `python -c` dengan `sqlglot` (`pip install sqlglot --break-system-packages`) untuk parse DDL per statement dan tangkap error sintaks. Kalau tidak memungkinkan, baca ulang DDL dengan teliti (urutan dependensi, koma, tipe).

Format output final — gunakan struktur ini:

```
# Desain Database: [Nama]

## 1. Ringkasan Requirement & Asumsi   (Requirements Matrix)
## 2. ER Diagram                        (Mermaid erDiagram)
## 3. Spesifikasi Schema                (per tabel: kolom, tipe, constraint, alasan)
## 4. DDL                               (lengkap, siap eksekusi)
## 5. Strategi Indexing                 (query pattern → index, dengan alasan)
## 6. Rationale & Tradeoff              (keputusan penting + alternatif yang ditolak)
## 7. [Jika relevan] Migrasi            (langkah, urutan, validasi, rollback)
## 8. [Jika relevan] Skalabilitas & Keamanan
```

Jika hasil berupa deliverable panjang, simpan sebagai file markdown (dan file `.sql` terpisah untuk DDL) supaya mudah dipakai ulang.

## Skenario Khusus

**Migrasi dari spreadsheet/CSV/Sheets** — pola paling umum: satu sheet lebar penuh kolom campuran → dipecah jadi entitas ternormalisasi. Identifikasi kolom yang berulang (jadi tabel referensi/lookup), kolom multi-nilai dalam satu sel (jadi tabel anak), dan kolom "catatan bebas" (kandidat JSONB atau tetap teks). Selalu sertakan strategi migrasi data: ekstraksi → pembersihan (duplikat, format tanggal, nilai kosong) → load dengan validasi → rekonsiliasi jumlah baris.

**Memperbaiki schema buruk** — mulai dengan mendiagnosis anti-pattern secara eksplisit dan sebutkan namanya (comma-separated values dalam satu kolom, JSON-as-TEXT, kolom "metadata" serba guna, tabel god-object, FK tanpa index, tipe salah). Lalu desain ulang + rencana migrasi bertahap: buat tabel baru → backfill → dual-write/sinkronisasi → cutover → drop lama. Beri estimasi dampak performa yang jujur (kualitatif boleh, jangan mengarang angka presisi).

**Perbandingan multi-engine** — jika pengguna minta perbandingan (mis. PostgreSQL vs MongoDB vs hybrid), desain schema untuk MASING-MASING opsi secara utuh (bukan hanya prosa), lalu tabel perbandingan: kemampuan query, skalabilitas, kompleksitas operasional, biaya. Akhiri dengan rekomendasi tegas + justifikasi — pengguna minta perbandingan untuk mengambil keputusan, jangan gantung.

**Compliance (HIPAA/GDPR/PCI)** — pisahkan data sensitif ke tabel tersendiri dengan akses lebih ketat, rancang audit log yang append-only (tanpa UPDATE/DELETE), jelaskan opsi enkripsi (at-rest level DB vs field-level di aplikasi) beserta tradeoff kemampuan query, dan sertakan kebijakan retensi/purge. Jangan mengklaim desain "sudah compliant" — katakan desain *mendukung* compliance dan aspek prosedural tetap tanggung jawab organisasi.

## Pola & Anti-Pattern Cepat

| Pola | Pakai ketika | Hindari ketika |
|---|---|---|
| Soft delete (`deleted_at`) | Butuh audit/restore | Volume sangat besar; ingat semua query wajib filter `deleted_at IS NULL` + partial index |
| UUID sebagai PK | Sistem terdistribusi, ID tidak boleh ditebak | Single server — `BIGINT` identity lebih ringkas & index lebih cepat (atau pakai UUIDv7) |
| Kolom JSON/JSONB | Atribut semi-terstruktur, jarang difilter | Field yang sering di-JOIN/filter/agregasi → jadikan kolom biasa |
| Denormalisasi | Read-heavy terbukti, JOIN mahal terukur | Data sering berubah — anomali update |
| EAV (entity-attribute-value) | Hampir tidak pernah — pakai JSONB | Hampir selalu |
| Audit via trigger + tabel audit | Butuh jejak perubahan per baris | Volume tulis ekstrem → pertimbangkan event log di level aplikasi |

Detail implementasi pola-pola ini (multi-tenant, audit trail, hierarchical data, state machine untuk approval workflow) ada di `references/design-patterns.md` — baca saat relevan.

## Yang Sering Salah (pelajari dari sini)

- Menyerahkan DDL yang urutannya salah sehingga FK gagal dibuat — selalu urutkan berdasarkan dependensi.
- Meng-index semua kolom "biar aman" — index tak terpakai membebani write dan storage.
- Memakai `VARCHAR(255)` refleks untuk semuanya — pikirkan panjang aktual; di PostgreSQL cukup `TEXT` + `CHECK` bila perlu.
- Melupakan kolom status/enum butuh constraint — string bebas akan berisi typo dalam sebulan.
- Mendesain untuk skala yang tidak akan pernah datang — sharding untuk 100 ribu baris adalah pemborosan; katakan itu terus terang.
- Menjawab perbandingan engine dengan "tergantung kebutuhan" tanpa rekomendasi — selalu beri keputusan yang bisa dieksekusi.
