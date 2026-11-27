# SQL Server — Template T-SQL

## Tipe data idiomatik

| Kebutuhan | Tipe | Catatan |
|---|---|---|
| PK | `BIGINT IDENTITY(1,1)` | |
| UUID | `UNIQUEIDENTIFIER DEFAULT NEWSEQUENTIALID()` | `NEWID()` acak → fragmentasi index; sequential lebih baik untuk PK |
| Uang | `DECIMAL(15,2)` | Hindari tipe `MONEY` (masalah pembulatan) |
| Timestamp | `DATETIME2(3)` + `DATETIMEOFFSET` bila perlu TZ | `DATETIME` lama presisinya buruk |
| Teks | `NVARCHAR(n)` / `NVARCHAR(MAX)` | `N` = unicode; selalu pakai N kecuali yakin ASCII |
| Boolean | `BIT` | |
| JSON | `NVARCHAR(MAX)` + fungsi `JSON_VALUE` | SQL Server 2022+ ada tipe & index JSON native |

## Template DDL

```sql
CREATE TABLE dbo.customers (
    id          BIGINT IDENTITY(1,1) NOT NULL CONSTRAINT PK_customers PRIMARY KEY,
    email       NVARCHAR(255) NOT NULL CONSTRAINT UQ_customers_email UNIQUE,
    full_name   NVARCHAR(200) NOT NULL,
    -- kolom audit standar (wajib di setiap tabel):
    created_at  DATETIME2(3) NOT NULL CONSTRAINT DF_customers_created DEFAULT SYSUTCDATETIME(),
    updated_at  DATETIME2(3) NOT NULL CONSTRAINT DF_customers_updated DEFAULT SYSUTCDATETIME(),
    created_by  BIGINT NULL,
    updated_by  BIGINT NULL
);

CREATE TABLE dbo.orders (
    id           BIGINT IDENTITY(1,1) NOT NULL CONSTRAINT PK_orders PRIMARY KEY,
    customer_id  BIGINT NOT NULL,
    status       NVARCHAR(20) NOT NULL CONSTRAINT DF_orders_status DEFAULT 'pending',
    total_amount DECIMAL(15,2) NOT NULL,
    created_at   DATETIME2(3) NOT NULL CONSTRAINT DF_orders_created DEFAULT SYSUTCDATETIME(),
    CONSTRAINT FK_orders_customer FOREIGN KEY (customer_id) REFERENCES dbo.customers(id),
    CONSTRAINT CK_orders_status CHECK (status IN ('pending','paid','shipped','cancelled')),
    CONSTRAINT CK_orders_amount CHECK (total_amount >= 0)
);

-- FK tidak otomatis di-index:
CREATE INDEX IX_orders_customer_id ON dbo.orders(customer_id);
```

Konvensi penamaan constraint eksplisit (`PK_`, `FK_`, `UQ_`, `CK_`, `DF_`, `IX_`) — memudahkan ALTER/DROP di kemudian hari.

## Fitur khas yang layak dimanfaatkan

**Filtered index** (setara partial index):
```sql
CREATE UNIQUE INDEX IX_users_email_active ON dbo.users(email) WHERE deleted_at IS NULL;
```

**Temporal tables** — audit trail bawaan engine, sangat kuat untuk kebutuhan history/compliance:
```sql
CREATE TABLE dbo.contracts (
    id INT IDENTITY PRIMARY KEY,
    amount DECIMAL(15,2) NOT NULL,
    valid_from DATETIME2 GENERATED ALWAYS AS ROW START,
    valid_to   DATETIME2 GENERATED ALWAYS AS ROW END,
    PERIOD FOR SYSTEM_TIME (valid_from, valid_to)
) WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.contracts_history));
-- Query: SELECT * FROM dbo.contracts FOR SYSTEM_TIME AS OF '2026-01-01';
```

**Included columns** (covering index):
```sql
CREATE INDEX IX_orders_customer ON dbo.orders(customer_id) INCLUDE (status, total_amount);
```

**Row-Level Security** via `CREATE SECURITY POLICY` — relevan untuk multi-tenant.

## Catatan

- Clustered index default = PK; tabel besar dengan pola akses range berbeda kadang lebih baik clustered di kolom tanggal.
- `NVARCHAR(MAX)` tidak bisa di-index langsung — full-text index atau kolom computed.
- Gunakan `SYSUTCDATETIME()` bukan `GETDATE()` — simpan UTC.
