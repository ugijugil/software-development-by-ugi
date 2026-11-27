# Panduan Strategi Indexing

## Metode: dari query ke index

Jangan mulai dari tabel ("kolom apa yang di-index?"), mulai dari query ("query apa yang harus cepat?"). Untuk setiap query utama:

1. Tulis querynya (atau minta pengguna menyebut pola aksesnya).
2. Identifikasi: kolom equality filter → kolom sort → kolom range filter.
3. Susun composite index dengan urutan **equality → sort → range** (aturan ESR).
4. Cek apakah index yang sudah ada meng-cover (prefix rule: index `(a,b,c)` melayani filter `a` dan `a,b` — tak perlu index `(a)` terpisah).

## Composite index: urutan kolom menentukan segalanya

```sql
-- Query: WHERE status = 'paid' AND created_at >= '2026-01-01' ORDER BY created_at DESC
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);  -- ✅ equality dulu
-- (created_at, status) TIDAK optimal: range di depan mematahkan equality setelahnya
```

## Jenis index & kapan dipakai

| Jenis | Kapan | Contoh |
|---|---|---|
| B-tree (default) | Equality, range, sort | hampir semua kasus |
| Partial/filtered | Query selalu punya filter tetap (soft delete, status aktif) | `WHERE deleted_at IS NULL` |
| Covering (INCLUDE) | Query sering SELECT kolom yang sama → index-only scan | `(customer_id) INCLUDE (status, total)` |
| Expression | Filter pada hasil fungsi | `lower(email)` |
| GIN/multikey | Array, JSONB, tags | `USING GIN (metadata)` |
| Full-text | Pencarian kata dalam teks | tsvector / FULLTEXT / text index |
| Unique | Menegakkan aturan bisnis, bukan cuma performa | email, slug, kombinasi (tenant_id, kode) |

## Kesalahan umum

- **FK tanpa index** — JOIN dan `ON DELETE` jadi table scan. PostgreSQL & SQL Server TIDAK otomatis meng-index FK (MySQL/InnoDB otomatis).
- **Over-indexing** — setiap index memperlambat setiap INSERT/UPDATE/DELETE dan memakan storage. Tabel write-heavy: pertahankan hanya index yang terbukti dipakai. Sebutkan cara audit: `pg_stat_user_indexes` (PostgreSQL), `sys.dm_db_index_usage_stats` (SQL Server).
- **Index redundan** — `(a)` di samping `(a,b)`.
- **Index pada kolom kardinalitas sangat rendah sendirian** (boolean, status 2 nilai) — jarang berguna kecuali sebagai kolom pertama composite yang sangat selektif dalam kombinasi, atau sebagai partial index.
- **Fungsi membungkus kolom di WHERE** (`WHERE lower(email) = …` tanpa expression index) — index biasa tidak terpakai.
- **Wildcard depan** `LIKE '%kata'` — B-tree tak bisa; butuh full-text atau trigram (`pg_trgm`).

## Verifikasi

Selalu tutup rekomendasi dengan cara memverifikasi: `EXPLAIN (ANALYZE, BUFFERS)` di PostgreSQL, `EXPLAIN` di MySQL, execution plan di SSMS, `.explain("executionStats")` di MongoDB. Index yang tidak muncul di plan = kandidat dihapus.
