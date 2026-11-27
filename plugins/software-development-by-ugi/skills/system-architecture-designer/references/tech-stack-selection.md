# Referensi: Pemilihan Tech Stack (Bab 2)

Tujuan bab ini: memberi rekomendasi stack yang **defensible** — bisa dipertahankan saat ditanya "kenapa bukan X?". Nama teknologi tanpa justifikasi trade-off tidak diterima.

## Prinsip Pemilihan

1. **Skala aktual, bukan skala aspirasional.** Ukur dari angka nyata di requirement (jumlah user, request/detik, volume data). Aplikasi internal 500 pegawai ≠ aplikasi publik 5 juta user.
2. **Tim yang ada mengalahkan teknologi ideal.** Stack terbaik yang tidak dikuasai tim = risiko delivery. Jika tim existing kuat di PHP dan timeline ketat, migrasi ke Golang harus dijustifikasi dengan masalah nyata (bottleneck performa, maintainability), bukan tren.
3. **Bottleneck menentukan bahasa.** Aplikasi I/O-bound (mayoritas aplikasi bisnis: DB query, API call) → Golang/Node.js/Java sudah lebih dari cukup; bahasa "lebih cepat" seperti Rust tidak menyelesaikan apa-apa. CPU-bound berat (image processing, komputasi) → baru pertimbangkan opsi lain.
4. **Konsistensi dengan skill lain.** Opsi backend mengikuti menu skill `backend-developer`, opsi mobile mengikuti `mobile-developer`.

## Decision Table: Backend

| Skenario | Rekomendasi utama | Alternatif | Trade-off yang wajib ditulis |
|---|---|---|---|
| Aplikasi internal, CRUD-dominan, tim kecil, timeline ketat | **Node.js (NestJS)** atau **PHP (Laravel)** jika tim sudah kuat di situ | Golang | Cepat delivery, ekosistem matang; PHP monolith bisa jadi hutang teknis saat skala naik |
| Aplikasi skala menengah-besar, concurrent tinggi, butuh efisiensi resource | **Golang** | Java Spring Boot | Golang: footprint kecil, concurrency murah (goroutine), cocok microservice; kurva belajar untuk tim non-Go |
| Enterprise dengan ekosistem Java existing, integrasi legacy, kebutuhan tooling korporat | **Java Spring Boot** | Vert.x (jika butuh reactive/high-throughput) | Ekosistem & talent pool besar; resource footprint lebih berat dari Golang |
| High-throughput event-driven (rare) | **Java Vert.x** atau Golang | Node.js | Performa reactive tinggi; kompleksitas mental model reactive |
| Sistem existing PHP yang di-re-engineer | **Golang** (rewrite bertahap per service) | Modernisasi PHP (Laravel Octane) | Rewrite = risiko + biaya, tapi menyelesaikan akar masalah; modernisasi PHP lebih murah tapi plafonnya terbatas |

## Decision Table: Mobile

| Skenario | Rekomendasi utama | Alternatif | Trade-off |
|---|---|---|---|
| Dua platform (iOS+Android), tim terbatas, UI standar bisnis | **Flutter** | React Native | Satu codebase, UI konsisten; ukuran binary lebih besar, akses API native butuh channel |
| Tim sudah kuat JavaScript/React | **React Native** | Flutter | Reuse skill tim & ekosistem JS; performa animasi kompleks di bawah Flutter |
| Butuh performa native maksimal / fitur platform dalam (sensor, background service berat) | **Kotlin (Android) + Swift (iOS)** | KMP | Performa & akses API penuh; biaya 2x tim/codebase |
| Ingin share business logic tapi UI native | **Kotlin Multiplatform (KMP)** | Flutter | Logic shared, UI native; ekosistem lebih muda, talent lebih langka |
| Web-only (tidak ada mobile) | Skip bagian ini | — | Jangan paksa cantumkan track mobile |

## Decision Table: Frontend Web

| Skenario | Rekomendasi | Trade-off |
|---|---|---|
| Backoffice/admin internal | **React** atau **Vue** + component library (Ant Design/Element) | Cepat, pola matang; jangan over-engineer dengan SSR jika tidak perlu SEO |
| Publik dengan kebutuhan SEO | **Next.js** / **Nuxt** | SSR menambah kompleksitas deploy; hanya jika SEO/first-load benar-benar kebutuhan |
| Form-heavy sederhana, tim minim frontend | Server-rendered (template engine backend) | Paling murah dipelihara; interaktivitas terbatas |

## Decision Table: Infrastruktur & Pendukung

| Komponen | Kapan pakai | Kapan TIDAK pakai |
|---|---|---|
| **PostgreSQL** | Default RDBMS untuk hampir semua kasus | — (MySQL acceptable jika standar organisasi) |
| **Connection pooler (PgBouncer)** | Microservices banyak koneksi ke satu DB | Monolith kecil dengan pool internal cukup |
| **Redis** | Cache, session, rate-limit | Jangan jadikan primary store |
| **Message queue (RabbitMQ)** | Async antar service, load ratusan–ribuan msg/detik | **Kafka hanya jika** event streaming jutaan msg/hari + kebutuhan replay; untuk load ~100–200 msg/detik Kafka adalah overkill operasional |
| **Docker + Kubernetes (HPA)** | Multi-service, butuh autoscaling & rolling deploy | Aplikasi tunggal kecil → docker-compose di VM cukup |
| **API Gateway (Kong dsb.)** | Butuh manajemen API lintas banyak tim/consumer eksternal | Jika sudah ada load balancer korporat (misal F5) + Nginx, gateway tambahan = redundan |
| **Read replica + materialized view** | Beban reporting mengganggu transaksi | OLAP terpisah (warehouse) hanya jika volume analitik benar-benar besar |
| **Hasura/PostgREST** | Submodul CRUD master data sederhana | Jangan untuk logika bisnis kompleks |

## Format Output Bab 2

Tulis dalam struktur:

1. **Tabel keputusan ringkas** — komponen (backend/mobile/web/DB/infra) × pilihan × alasan satu kalimat.
2. **Justifikasi per keputusan besar** (2–4 paragraf masing-masing) — untuk keputusan yang mahal diubah: bahasa backend, gaya arsitektur, database. Format: konteks masalah → opsi yang dipertimbangkan → keputusan → trade-off yang diterima.
3. **Yang sengaja TIDAK dipakai** — daftar singkat teknologi yang dievaluasi dan ditolak beserta alasannya (misal "Kafka ditolak: load aktual 150 msg/detik, RabbitMQ cukup dan lebih murah dioperasikan"). Bagian ini sering jadi yang paling dihargai stakeholder karena menunjukkan evaluasi sungguhan.
