# PostgreSQL — Template & Fitur Khas

## Tipe data idiomatik

| Kebutuhan | Tipe | Catatan |
|---|---|---|
| PK auto-increment | `BIGINT GENERATED ALWAYS AS IDENTITY` | Lebih standar daripada `SERIAL` |
| PK terdistribusi | `UUID DEFAULT gen_random_uuid()` | Pertimbangkan UUIDv7 (ekstensi) untuk index locality |
| Uang | `NUMERIC(15,2)` | Jangan pernah float |
| Timestamp | `TIMESTAMPTZ` | Selalu timezone-aware; simpan UTC |
| Teks | `TEXT` | `VARCHAR(n)` hanya bila batas panjang bermakna bisnis |
| Status/kategori tetap | `ENUM` atau `TEXT + CHECK` | CHECK lebih mudah diubah (ALTER enum butuh perhatian) |
| Semi-terstruktur | `JSONB` | Bisa di-index dengan GIN |
| Multi-nilai sederhana | `TEXT[]` / `INT[]` | GIN index untuk pencarian anggota |

## Template DDL

```sql
CREATE TABLE customers (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email         TEXT NOT NULL UNIQUE,
    full_name     TEXT NOT NULL,
    metadata      JSONB NOT NULL DEFAULT '{}',
    -- kolom audit standar (wajib di setiap tabel):
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by    BIGINT REFERENCES users(id),
    updated_by    BIGINT REFERENCES users(id)
);

CREATE TABLE orders (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id   BIGINT NOT NULL REFERENCES customers(id),
    status        TEXT NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending','paid','shipped','cancelled')),
    total_amount  NUMERIC(15,2) NOT NULL CHECK (total_amount >= 0),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by    BIGINT REFERENCES users(id),
    updated_by    BIGINT REFERENCES users(id)
);

-- FK TIDAK otomatis di-index di PostgreSQL — buat manual:
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);
```

## updated_at otomatis

```sql
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_customers_updated
BEFORE UPDATE ON customers
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

## Index khas PostgreSQL

```sql
-- Partial index (mis. soft delete):
CREATE UNIQUE INDEX idx_users_email_active ON users(email) WHERE deleted_at IS NULL;

-- JSONB:
CREATE INDEX idx_products_meta ON products USING GIN (metadata);
-- Query: WHERE metadata @> '{"brand":"acme"}'

-- Full-text search:
ALTER TABLE articles ADD COLUMN search_vec tsvector
  GENERATED ALWAYS AS (to_tsvector('simple', coalesce(title,'') || ' ' || coalesce(body,''))) STORED;
CREATE INDEX idx_articles_fts ON articles USING GIN (search_vec);

-- Expression index:
CREATE INDEX idx_users_email_lower ON users (lower(email));
```

## Partitioning (tabel besar / time-series)

```sql
CREATE TABLE events (
    id         BIGINT GENERATED ALWAYS AS IDENTITY,
    sensor_id  BIGINT NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL,
    value      DOUBLE PRECISION NOT NULL,
    PRIMARY KEY (id, recorded_at)
) PARTITION BY RANGE (recorded_at);

CREATE TABLE events_2026_07 PARTITION OF events
  FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');
```

Aturan praktis: partisi baru relevan mulai puluhan–ratusan juta baris, atau saat butuh drop data lama per periode (retention). Untuk time-series serius, sebut **TimescaleDB** (hypertable, kompresi kolom, continuous aggregates, retention policy otomatis) sebagai alternatif — jauh lebih ergonomis daripada partisi manual.

## Row-Level Security (multi-tenant / compliance)

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = current_setting('app.tenant_id')::bigint);
```

## Hal yang perlu diwaspadai

- `NUMERIC` tanpa presisi = presisi tak terbatas, lebih lambat — beri presisi.
- ENUM sulit dihapus nilainya; `TEXT + CHECK` lebih fleksibel untuk domain yang mungkin berubah.
- JSONB bagus, tapi kolom yang selalu ada dan sering difilter tetap harus jadi kolom biasa.
- `ON DELETE`: pilih sadar — `RESTRICT` (default aman), `CASCADE` (anak ikut terhapus, hati-hati), `SET NULL`.
