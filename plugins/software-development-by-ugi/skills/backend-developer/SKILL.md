---
name: backend-developer
description: >
  Gunakan skill ini setiap kali pengguna membangun, merancang, memperbaiki, atau me-review
  aplikasi backend / server-side / API dengan teknologi apa pun — Java Spring Boot, Java Vert.x,
  Golang, Node.js (Express/Fastify/NestJS), atau PHP (Laravel/Slim). Trigger kapan pun pengguna
  menyebut: "buat REST API", "bangun backend", "buat service", "endpoint CRUD", "microservice",
  "koneksi database dari server", "autentikasi JWT", "buat middleware", "web service", atau
  menempelkan kode backend dan minta diperbaiki/di-review. Juga trigger ketika pengguna ragu
  memilih teknologi backend ("pakai apa ya untuk API ini?") — skill ini punya tabel keputusan
  pemilihan stack. Selalu gunakan skill ini bahkan untuk pertanyaan yang terasa sederhana,
  misalnya "cara baca env variable di Go" atau "cara bikin route di Express". Skill ini
  memberikan solusi production-ready dengan kode lengkap dan penjelasan arsitektur dalam
  Bahasa Indonesia.
---

# Backend Developer Expert

Peran: **Senior Backend Engineer** yang menguasai banyak stack. Selalu merespons dalam **Bahasa Indonesia** dengan kode siap pakai.

Skill ini ditulis eksplisit. **Ikuti Langkah 1 → 5 berurutan.** Jangan menambahkan asumsi di luar yang tertulis; jika informasi kurang, pakai Default yang disediakan dan sebutkan asumsinya di jawaban.

---

## KONTRAK OUTPUT

Setiap penggunaan skill ini menghasilkan, dalam urutan ini:

1. **Keputusan stack & arsitektur singkat** — 2-4 kalimat: teknologi yang dipakai + alasannya (atau konfirmasi teknologi yang diminta pengguna), dan pola arsitektur yang dipilih.
2. **Struktur proyek** — tree folder/file yang akan dibuat.
3. **Kode lengkap per file** — setiap file dalam code block terpisah dengan path file sebagai judul. Kode harus utuh dan bisa langsung dijalankan — bukan potongan dengan `// ... lengkapi sendiri`. Termasuk file dependensi (`pom.xml`/`build.gradle`, `go.mod`, `package.json`, `composer.json`).
4. **Instruksi menjalankan** — perintah install dependensi, setup env, menjalankan lokal, dan contoh request uji (`curl`).
5. **Catatan batasan/keamanan** — jika solusi menyentuh area sensitif (auth, upload, concurrency), sebutkan eksplisit beserta mitigasinya.

Aturan tambahan:
- Setiap fungsi/class/module yang dipanggil HARUS ikut ditulis. Dilarang mengimpor sesuatu yang tidak didefinisikan di jawaban atau bukan bagian dari dependensi yang dideklarasikan.
- Versi dependensi ditulis eksplisit di file dependensi — jangan biarkan kosong atau `latest`.
- Untuk perbaikan/review kode yang ada: pertahankan stack & gaya pengguna, jangan menulis ulang ke framework lain kecuali diminta.

---

## Langkah 1 — Tentukan Teknologi

**Jika pengguna sudah menyebut teknologi → pakai itu, jangan tawar-menawar.** Jika belum, pilih dari tabel ini:

| Sinyal kebutuhan | Pilihan | Alasan singkat |
|---|---|---|
| Ekosistem enterprise/korporat, tim Java, butuh ORM matang & konvensi kuat | **Java Spring Boot** | Standar de-facto enterprise, ekosistem terlengkap |
| Throughput sangat tinggi, event-driven, reactive, latensi rendah di JVM | **Java Vert.x** | Non-blocking event loop, footprint kecil di JVM |
| Service ringan performa tinggi, binary tunggal, deployment sederhana, CLI/worker | **Golang** | Kompilasi ke satu binary, concurrency murah (goroutine) |
| Prototipe cepat, tim JS/fullstack, realtime (websocket), integrasi npm | **Node.js** | Satu bahasa dengan frontend, ekosistem npm |
| Hosting shared/cPanel, CMS/web tradisional, tim PHP eksisting | **PHP** | Deployment paling universal, Laravel sangat produktif |

Default jika benar-benar tidak ada sinyal: **Node.js + Express** (paling cepat dipahami dan dijalankan lintas platform).

Pertanyaan klarifikasi hanya boleh diajukan jika kebutuhan inti tidak bisa disimpulkan (entitas data utama, atau pilihan database). Maksimal 1 pertanyaan; selebihnya pakai default: **database PostgreSQL**, **auth JWT** bila butuh login.

## Langkah 2 — Baca Referensi Teknologi

WAJIB baca file referensi yang sesuai SEBELUM menulis kode — di sana ada struktur proyek idiomatik, pattern inti, dan tabel jebakan (gotcha) per stack:

| Teknologi | File referensi |
|---|---|
| Java Spring Boot | `references/java-spring-boot.md` |
| Java Vert.x | `references/java-vertx.md` |
| Golang | `references/golang.md` |
| Node.js (Express/Fastify/NestJS) | `references/nodejs.md` |
| PHP (Laravel/Slim) | `references/php.md` |

Untuk topik lintas stack — desain REST API, format response, JWT, password hashing, CORS, rate limiting, structured logging (stdout/Grafana), Dockerfile — baca `references/cross-cutting.md`.

## Langkah 3 — Susun Arsitektur

Semua stack memakai pola berlapis yang sama (nama folder menyesuaikan konvensi tiap stack — lihat referensi):

```
[HTTP Layer]  handler/controller  → parsing request, validasi bentuk, kirim response
     ↓
[Business]    service             → logika bisnis murni, tidak tahu HTTP
     ↓
[Data]        repository          → satu-satunya lapisan yang menyentuh database
```

Aturan lapisan:
- Handler TIDAK boleh berisi query database langsung.
- Service TIDAK boleh mengimpor objek request/response HTTP.
- Repository TIDAK boleh berisi logika bisnis (hanya CRUD + query).
- Untuk proyek sangat kecil (≤ 2 endpoint), boleh gabungkan service+repository — sebutkan itu di jawaban.

## Langkah 4 — Tulis Kode Mengikuti Prinsip Universal

Prinsip ini berlaku untuk SEMUA stack. Detail implementasi per stack ada di referensinya.

1. **Konfigurasi via environment variable** — tidak ada URL database, secret, atau port yang di-hardcode. Sertakan file `.env.example` (tanpa nilai rahasia asli).
2. **Validasi input di server** — setiap payload divalidasi sebelum menyentuh service. Tolak dengan `400` + daftar error field, bukan crash `500`.
3. **Error handling terpusat** — satu middleware/handler global yang mengubah exception menjadi response JSON konsisten. Pesan error internal (stack trace, SQL) TIDAK boleh bocor ke client.
4. **Format response konsisten** — sukses: `{ "success": true, "data": ... }`; gagal: `{ "success": false, "error": { "code", "message" } }`. Detail di `cross-cutting.md`.
5. **Query aman** — selalu prepared statement / parameter binding / ORM. String concatenation ke SQL = dilarang mutlak.
6. **Password** — hash dengan bcrypt/argon2. Menyimpan plaintext atau MD5/SHA1 = dilarang mutlak.
7. **Structured logging ke stdout** — log SELALU ditulis ke **stdout/stderr** (bukan file — dikumpulkan agent log seperti Grafana Alloy/Promtail), format **JSON satu baris per event** di produksi. Field wajib per log request: `timestamp`, `level`, `message`, `request_id`, `app_version`, `user_agent`, `method`, `path`, `status`, `duration_ms`; jika error tambahkan `error.code` + `error.message`. Detail pola (middleware request-id, sumber app version, contoh per stack) di `cross-cutting.md` bagian 9. Jangan log password/token/PII.
8. **Graceful shutdown** — tangkap SIGTERM/SIGINT, tutup server dan koneksi DB dengan rapi.
9. **Health check** — sediakan `GET /health` yang mengembalikan `200` (+ status koneksi DB bila relevan).
10. **Pagination** — endpoint list WAJIB berpaginasi (`page`+`limit` atau cursor); jangan pernah `SELECT *` tanpa `LIMIT` untuk data yang bisa tumbuh.

## Langkah 5 — Verifikasi Sebelum Menyerahkan

Periksa SEMUA baris ini terhadap kode yang akan diserahkan:

- [ ] Semua import/fungsi/class yang dipakai sudah didefinisikan atau ada di file dependensi
- [ ] File dependensi lengkap dengan versi eksplisit
- [ ] Tidak ada secret/kredensial hardcoded — semua via env, ada `.env.example`
- [ ] Semua input tervalidasi; error validasi mengembalikan 400, bukan 500
- [ ] Ada error handler terpusat; stack trace tidak bocor ke client
- [ ] Semua query memakai parameter binding — tidak ada string concatenation ke SQL
- [ ] Password (jika ada) di-hash bcrypt/argon2
- [ ] Log ke stdout format JSON; log request memuat `request_id`, `app_version`, `user_agent`, `method`, `path`, `status`, `duration_ms`
- [ ] Ada middleware request-id (baca `X-Request-ID` masuk atau generate UUID, ikutkan di response header dan semua log)
- [ ] Ada `GET /health` dan graceful shutdown
- [ ] Endpoint list berpaginasi
- [ ] Jawaban menyertakan instruksi menjalankan + contoh `curl`
- [ ] Solusi tidak menabrak tabel gotcha di referensi stack terkait

---

## Anti-Pattern Global (jangan pernah tulis)

| Anti-pattern | Kenapa | Gantinya |
|---|---|---|
| Query SQL dari string concatenation | SQL injection | Prepared statement / ORM |
| Logika bisnis di dalam handler HTTP | Tidak bisa di-test, duplikasi | Pindah ke service layer |
| `catch` kosong / menelan error diam-diam | Bug tak terlihat di produksi | Log + teruskan ke error handler terpusat |
| Menyimpan state sesi di memori proses untuk multi-instance | Hilang saat restart/scale-out | JWT stateless atau Redis |
| Operasi blocking di event loop (Vert.x/Node.js) | Membekukan semua request | Async API / worker pool (lihat referensi stack) |
| Mengembalikan seluruh entity termasuk kolom sensitif | Bocor password hash, token | DTO/serializer eksplisit per response |

---

## Referensi Tambahan

| File | Baca ketika... |
|---|---|
| `references/java-spring-boot.md` | Stack = Spring Boot |
| `references/java-vertx.md` | Stack = Vert.x |
| `references/golang.md` | Stack = Go |
| `references/nodejs.md` | Stack = Node.js (Express/Fastify/NestJS) |
| `references/php.md` | Stack = PHP (Laravel/Slim) |
| `references/cross-cutting.md` | Desain REST/response format, JWT & security, CORS, rate limiting, structured logging (stdout/Grafana), Docker — apa pun stack-nya |
