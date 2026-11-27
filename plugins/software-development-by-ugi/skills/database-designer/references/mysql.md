# MySQL / MariaDB — Template & Perbedaan Penting

## Dasar

- Selalu **InnoDB** (default modern): transaksi, FK, row-level locking. MyISAM hanya legacy.
- Charset: `utf8mb4` + collation `utf8mb4_0900_ai_ci` (MySQL 8) — `utf8` lama hanya 3 byte, emoji gagal.
- MySQL **otomatis membuat index untuk FK** (beda dengan PostgreSQL) — jangan duplikasi.

## Tipe data idiomatik

| Kebutuhan | Tipe | Catatan |
|---|---|---|
| PK | `BIGINT UNSIGNED AUTO_INCREMENT` | |
| Uang | `DECIMAL(15,2)` | |
| Timestamp | `TIMESTAMP` atau `DATETIME` | `TIMESTAMP` menyimpan UTC & konversi otomatis, tapi rentang terbatas (s.d. 2038 di versi lama); `DATETIME(6)` untuk presisi mikro |
| Boolean | `TINYINT(1)` | Tidak ada tipe boolean asli |
| Teks pendek | `VARCHAR(n)` | Perlu panjang eksplisit, memengaruhi index |
| Teks panjang | `TEXT` | Tidak bisa punya DEFAULT; index perlu prefix length |
| Status | `ENUM('a','b')` | Ringkas, tapi ALTER menambah nilai butuh perhatian |
| JSON | `JSON` | Ada sejak 5.7; index via generated column |

## Template DDL

```sql
CREATE TABLE customers (
    id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email       VARCHAR(255) NOT NULL UNIQUE,
    full_name   VARCHAR(200) NOT NULL,
    -- kolom audit standar (wajib di setiap tabel):
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    created_by  BIGINT UNSIGNED NULL,
    updated_by  BIGINT UNSIGNED NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE orders (
    id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    customer_id  BIGINT UNSIGNED NOT NULL,
    status       ENUM('pending','paid','shipped','cancelled') NOT NULL DEFAULT 'pending',
    total_amount DECIMAL(15,2) NOT NULL,
    created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers(id),
    INDEX idx_orders_status_created (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`ON UPDATE CURRENT_TIMESTAMP` menggantikan trigger updated_at — fitur bawaan yang enak.

## Index JSON via generated column

```sql
ALTER TABLE products
  ADD COLUMN brand VARCHAR(100) GENERATED ALWAYS AS (metadata->>'$.brand') STORED,
  ADD INDEX idx_products_brand (brand);
```

## Full-text search

```sql
CREATE FULLTEXT INDEX idx_articles_fts ON articles(title, body);
-- SELECT ... WHERE MATCH(title, body) AGAINST ('kata kunci' IN NATURAL LANGUAGE MODE);
```

Cukup untuk kebutuhan dasar; untuk relevansi serius sarankan Elasticsearch/Meilisearch.

## Perbedaan vs PostgreSQL yang memengaruhi desain

- `CHECK` constraint baru **ditegakkan sejak MySQL 8.0.16** — di versi lama diabaikan diam-diam.
- Tidak ada partial index → simulasikan dengan generated column + index, atau terima full index.
- Tidak ada `RETURNING` (MariaDB punya) — pengaruh ke pola aplikasi.
- Partitioning ada (`PARTITION BY RANGE`), tapi tabel terpartisi **tidak boleh punya FK** — tradeoff besar, sebutkan bila menyarankan partisi.
- DDL besar bisa mengunci tabel — untuk migrasi produksi sebut `pt-online-schema-change` / `gh-ost`.
