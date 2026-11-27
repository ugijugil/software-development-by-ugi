# Artifak 2 — Dokumen Pengujian Performa

Baca file ini sepenuhnya sebelum menyusun Artifak 2.

## Prasyarat WAJIB: konfirmasi tools dulu

Sebelum menyusun apa pun, **tanyakan tools/metodologi yang dipakai tim**: k6, JMeter, Gatling, Locust, atau lainnya. **Jangan asumsi default.** Alasannya: struktur skenario, format script, dan cara mendefinisikan load profile berbeda total antar tools — dokumen yang disusun untuk k6 tidak berguna bagi tim yang standarnya JMeter.

Kalau tim belum punya tools sama sekali dan minta rekomendasi, baru boleh memberi perbandingan singkat:

| Tools | Cocok untuk | Catatan |
|-------|-------------|---------|
| k6 | Tim yang nyaman JavaScript, integrasi CI/CD modern | Script as code, ringan, output metrik bagus |
| JMeter | Tim dengan standar enterprise/lama, butuh GUI | Berbasis XML test plan, ekosistem plugin luas |
| Gatling | Tim JVM (Scala/Java/Kotlin), butuh laporan HTML detail | Performa generator load tinggi |
| Locust | Tim Python | Script Python murni, distributed mudah |

Satu prasyarat lagi: pastikan **endpoint/halaman target sudah konkret**. Kalau aplikasi masih tahap awal dan API contract belum matang, sarankan tunda Artifak 2 dan fokus dulu ke Artifak 1 (lihat edge case di SKILL.md).

## Struktur Dokumen

### A. Skenario Pengujian

Definisikan jenis pengujian yang relevan — tidak semua wajib, pilih sesuai risiko aplikasi:

| Skenario | Tujuan | Profil load |
|----------|--------|-------------|
| Normal load | Validasi perilaku di beban harian rata-rata | Concurrent user rata-rata (dari data/estimasi PRD), durasi 10–15 menit |
| Peak load | Validasi di beban puncak (misal jam sibuk, tanggal tagihan) | 2–3× normal load, durasi 15–30 menit |
| Stress test | Cari titik jenuh sistem | Naikkan bertahap sampai error rate/latency melewati threshold |
| Soak test | Deteksi memory leak/degradasi jangka panjang | Normal load, durasi 4–8 jam |

Ambil estimasi jumlah user dari PRD (target user, proyeksi trafik). Kalau tidak ada, tanyakan ke user atau nyatakan asumsi secara eksplisit di dokumen.

### B. Target Metrik

Definisikan target per skenario. Kolom standar:

| Metrik | Definisi | Contoh target |
|--------|----------|---------------|
| Response time p50 | Median waktu respons | ≤ 300 ms |
| Response time p95 | 95% request di bawah nilai ini | ≤ 800 ms |
| Response time p99 | 99% request di bawah nilai ini | ≤ 1.500 ms |
| Throughput | Request per detik yang berhasil | ≥ 100 req/s |
| Concurrent user | Jumlah user simultan yang ditahan | sesuai skenario |
| Error rate | Persentase request gagal (non-2xx/timeout) | ≤ 1% |

Angka target harus dinegosiasikan dari kebutuhan bisnis di PRD (SLA, ekspektasi UX) — jangan asal pasang angka. Kalau PRD tidak menyebut, ajukan angka wajar sebagai usulan dan tandai sebagai asumsi yang perlu disepakati.

### C. Endpoint/Halaman Prioritas

**Bukan semua endpoint diuji performa.** Pilih dari fitur kritis di PRD:

- Endpoint di flow bisnis utama (login, transaksi, submit form utama)
- Endpoint dengan trafik tertinggi (dashboard, listing)
- Endpoint dengan operasi berat (laporan, agregasi, upload)

Buat tabel prioritas:

| Endpoint/Halaman | Alasan prioritas | Skenario yang dikenakan |
|------------------|------------------|-------------------------|
| POST /api/v1/login | Gerbang semua user, puncak pagi hari | Normal, Peak, Stress |
| GET /api/v1/dashboard | Trafik tertinggi | Normal, Peak, Soak |

### D. Test Scenario Detail (sesuai tools terkonfirmasi)

Sertakan struktur script/test plan dasar sesuai tools yang dikonfirmasi user. Contoh per tools:

**k6 — struktur script dasar:**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    peak_load: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 100 },  // ramp-up
        { duration: '15m', target: 100 }, // tahan di peak
        { duration: '2m', target: 0 },    // ramp-down
      ],
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<800', 'p(99)<1500'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.post(`${__ENV.BASE_URL}/api/v1/login`, JSON.stringify({
    email: 'loadtest@example.com',
    password: __ENV.TEST_PASSWORD,
  }), { headers: { 'Content-Type': 'application/json' } });

  check(res, {
    'status 200': (r) => r.status === 200,
    'ada token': (r) => r.json('token') !== undefined,
  });
  sleep(1);
}
```

**JMeter — struktur test plan:**

```
Test Plan
├── User Defined Variables (BASE_URL, jumlah thread)
├── Thread Group "Peak Load" (threads: 100, ramp-up: 120s, duration: 900s)
│   ├── HTTP Header Manager (Content-Type: application/json)
│   ├── HTTP Request "POST Login"
│   │   └── JSON Assertion (cek field token)
│   ├── Response Assertion (status 200)
│   └── Constant Timer (1000 ms)
└── Listeners: Summary Report, Aggregate Report (p90/p95/p99)
```

**Gatling — kerangka simulation (Java/Scala):** definisikan `ScenarioBuilder` dengan `exec(http(...))`, injection profile `rampUsers(100).during(2.minutes)` lalu `constantUsersPerSec`, dan `assertions` untuk p95/p99 + error rate.

**Locust — kerangka locustfile.py:** class `HttpUser` dengan `@task` per endpoint, `wait_time = between(1, 3)`, jalankan dengan `--users 100 --spawn-rate 10 --run-time 15m`.

Tulis hanya contoh untuk tools yang dikonfirmasi — jangan penuhi dokumen dengan keempat tools sekaligus.

Sertakan juga catatan operasional: environment target (jangan production kecuali disepakati eksplisit), kebutuhan test data, dan cara membaca hasil.

### E. Kriteria Pass/Fail

Ikat langsung ke target metrik di bagian B:

| Skenario | Pass jika | Fail jika |
|----------|-----------|-----------|
| Normal load | Semua metrik memenuhi target | Salah satu metrik melewati threshold |
| Peak load | p95 ≤ target, error rate ≤ 1% | p95 > target ATAU error rate > 1% |
| Stress test | Titik jenuh ≥ X concurrent user (sepakati X) | Sistem jenuh sebelum X |
| Soak test | Tidak ada degradasi latency/memori progresif | Latency naik konsisten atau error muncul seiring waktu |

Tutup dokumen dengan template ringkasan hasil (tabel metrik aktual vs target per skenario, kesimpulan pass/fail, rekomendasi).
