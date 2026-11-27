# Pola Desain Schema

## Soft delete

```sql
ALTER TABLE items ADD COLUMN deleted_at TIMESTAMPTZ;  -- NULL = aktif
CREATE UNIQUE INDEX idx_items_code_active ON items(code) WHERE deleted_at IS NULL;
```

Konsekuensi yang wajib disebut: (1) semua query harus filter `deleted_at IS NULL` — bungkus di view atau ORM scope; (2) UNIQUE constraint harus jadi partial, kalau tidak, nilai lama yang "terhapus" memblokir nilai baru; (3) FK ke baris soft-deleted tetap valid — putuskan kebijakannya.

## Audit trail

Dua pendekatan, pilih berdasar kebutuhan:

**A. Tabel audit generik (trigger-based)** — jejak per perubahan, hemat kerja aplikasi:
```sql
CREATE TABLE audit_log (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name  TEXT NOT NULL,
    row_id      BIGINT NOT NULL,
    action      TEXT NOT NULL CHECK (action IN ('INSERT','UPDATE','DELETE')),
    old_data    JSONB,
    new_data    JSONB,
    changed_by  TEXT NOT NULL,        -- dari current_setting('app.user_id')
    changed_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Append-only: REVOKE UPDATE, DELETE ON audit_log FROM app_role;
```

**B. Event/status history table (eksplisit per domain)** — lebih mudah di-query untuk kebutuhan bisnis (mis. riwayat approval):
```sql
CREATE TABLE approval_history (
    id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    transaction_id BIGINT NOT NULL REFERENCES transactions(id),
    from_status    TEXT,
    to_status      TEXT NOT NULL,
    actor_id       BIGINT NOT NULL REFERENCES users(id),
    note           TEXT,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
Untuk workflow approval, pola B hampir selalu lebih tepat — historinya adalah data bisnis, bukan sekadar forensik. SQL Server: pertimbangkan temporal tables sebagai pengganti A.

## Approval workflow / state machine

Status sebagai kolom + CHECK constraint, transisi ditegakkan di aplikasi (atau trigger bila kritikal), history di tabel terpisah (pola B di atas). Simpan juga `current_approver_id`/`approved_at` di tabel utama untuk query cepat — history table untuk jejak lengkap.

## Multi-tenant

| Model | Kapan |
|---|---|
| Kolom `tenant_id` di semua tabel + composite index `(tenant_id, …)` | Default; puluhan–ribuan tenant |
| + Row-Level Security | Bila isolasi harus ditegakkan di DB, bukan cuma aplikasi |
| Schema-per-tenant | Puluhan tenant besar dengan kebutuhan kustom |
| Database-per-tenant | Isolasi regulasi keras; mahal operasional |

Aturan emas model kolom: `tenant_id` masuk sebagai kolom **pertama** di hampir semua index, dan UNIQUE constraint selalu `(tenant_id, natural_key)`.

## Data hierarkis (folder, org chart, workspace→project→task)

| Pola | Cocok untuk |
|---|---|
| Adjacency list (`parent_id`) + recursive CTE | Default modern; kedalaman dinamis |
| Materialized path (`path TEXT` mis. `1.5.23`) | Query subtree cepat, jarang re-parent |
| Closure table | Query leluhur/keturunan intensif dua arah |

Untuk hierarki organisasi SaaS yang levelnya TETAP (org → workspace → project), jangan pakai pola generik — tabel eksplisit per level dengan FK berantai jauh lebih sederhana dan type-safe.

## Lookup/reference table vs ENUM/CHECK

Nilai yang punya atribut tambahan atau dikelola admin (kategori pengeluaran, departemen) → tabel referensi + FK. Nilai yang fixed di kode aplikasi (status workflow) → CHECK/ENUM. Pertanyaan penentu: "apakah menambah nilai baru butuh deploy?" Kalau tidak boleh butuh deploy → tabel.

## Slowly Changing Dimensions (data warehouse)

- **Type 1**: overwrite — history tak penting.
- **Type 2**: baris baru per perubahan + `valid_from/valid_to/is_current` — standar untuk dimensi penting (pelanggan, produk). Index `(natural_key, is_current)`.

## Optimistic locking

`version INT NOT NULL DEFAULT 1` — `UPDATE … SET version = version + 1 WHERE id = ? AND version = ?`. Sebut bila ada risiko edit bersamaan (dua orang mengubah transaksi yang sama).
