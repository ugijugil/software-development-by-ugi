# BigQuery — Desain untuk Analitik

BigQuery adalah columnar warehouse: biaya & performa ditentukan oleh **berapa banyak data yang di-scan**, bukan berapa baris yang dikembalikan. Seluruh desain berputar pada meminimalkan scan.

## Prinsip desain

- **Denormalisasi adalah normal** — JOIN besar mahal; nested/repeated fields menggantikan junction table.
- **Partitioning wajib** untuk tabel time-series/event — hampir selalu `PARTITION BY DATE(timestamp_col)`.
- **Clustering** untuk kolom filter sekunder (maks 4 kolom, urutan penting).
- Tidak ada PK/FK yang ditegakkan (bisa dideklarasikan `NOT ENFORCED` untuk optimizer & dokumentasi).
- Streaming insert vs batch load: batch gratis, streaming berbayar — relevan untuk pipeline IoT.

## Template DDL

```sql
CREATE TABLE `project.dataset.sensor_events`
(
  event_id     STRING NOT NULL,
  sensor_id    STRING NOT NULL,
  metric_type  STRING NOT NULL,
  value        FLOAT64 NOT NULL,
  recorded_at  TIMESTAMP NOT NULL,
  attributes   JSON
)
PARTITION BY DATE(recorded_at)
CLUSTER BY sensor_id, metric_type
OPTIONS (
  partition_expiration_days = 365,      -- retention otomatis
  require_partition_filter = TRUE       -- paksa query menyertakan filter tanggal (kontrol biaya)
);
```

`require_partition_filter = TRUE` adalah guardrail biaya terpenting — sebutkan selalu.

## Nested & repeated fields (pengganti JOIN)

```sql
CREATE TABLE `project.dataset.orders`
(
  order_id    STRING NOT NULL,
  customer    STRUCT<id STRING, email STRING, name STRING>,
  items       ARRAY<STRUCT<sku STRING, qty INT64, unit_price NUMERIC>>,
  total       NUMERIC,
  created_at  TIMESTAMP NOT NULL
)
PARTITION BY DATE(created_at)
CLUSTER BY order_id;

-- Query items: UNNEST
SELECT o.order_id, i.sku, i.qty
FROM `project.dataset.orders` o, UNNEST(o.items) AS i
WHERE DATE(o.created_at) = '2026-07-01';
```

## Agregasi cepat: materialized view

```sql
CREATE MATERIALIZED VIEW `project.dataset.hourly_sensor_avg` AS
SELECT sensor_id, metric_type,
       TIMESTAMP_TRUNC(recorded_at, HOUR) AS hour,
       AVG(value) AS avg_value, COUNT(*) AS n
FROM `project.dataset.sensor_events`
GROUP BY 1, 2, 3;
```

Refresh otomatis & incremental — ideal untuk dashboard per jam/hari.

## Estimasi biaya (on-demand, angka kasar untuk orientasi)

- Storage aktif ~ $0.02/GB/bulan; query ~ $6.25/TB scanned (verifikasi harga terkini bila penting).
- Contoh hitung: 1 juta event/hari × ~100 byte ≈ 100 MB/hari ≈ 3 GB/bulan → storage receh; query harian yang menyentuh 1 partisi ≈ scan 100 MB → praktis gratis. Tunjukkan hitungan semacam ini ke pengguna — ini yang membedakan rekomendasi beralasan dari tebakan.

## Kapan BigQuery vs PostgreSQL/TimescaleDB

| Sinyal | Pilihan |
|---|---|
| Agregasi analitik atas miliaran baris, tim sudah di GCP | BigQuery |
| Butuh latensi ms, update per baris, aplikasi transaksional | PostgreSQL |
| Time-series + butuh SQL operasional & retensi otomatis, self-host | TimescaleDB |
| Keduanya: OLTP di PostgreSQL + export harian ke BigQuery | Hybrid (umum & sehat) |
