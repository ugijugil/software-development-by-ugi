# Artifak 1 — Dokumen Pengujian Fungsional (UI + API)

Baca file ini sepenuhnya sebelum menyusun Artifak 1.

## Daftar Isi
1. [Format file & konfirmasi awal](#1-format-file--konfirmasi-awal)
2. [Bagian A: Test Plan](#2-bagian-a-test-plan)
3. [Bagian B: Test Case Hybrid Dua Layer](#3-bagian-b-test-case-hybrid-dua-layer)
4. [Bagian B (lanjutan): API Test Case](#4-api-test-case-section-terpisah-dari-ui)
5. [Bagian C: Kolom Hasil Eksekusi & Bug Summary](#5-bagian-c-kolom-hasil-eksekusi--bug-summary)
6. [Bagian D: Generate Task Baru dari Bug](#6-bagian-d-generate-task-baru-dari-bug)
7. [Traceability & Gap Analysis](#7-traceability--gap-analysis)
8. [Konvensi Test ID & Prioritas](#8-konvensi-test-id--prioritas)

---

## 1. Format file & konfirmasi awal

- **md** (default): satu file markdown, satu section per bagian (Test Plan, UI Layer 1, UI Layer 2, API, Bug Summary, Gap Analysis) dengan heading `##` dan tabel markdown. Hemat token, mudah direvisi & di-diff.
- **xlsx**: HANYA jika user eksplisit minta — nyaman untuk mengelola eksekusi test (satu sheet per section).
- **docx**: HANYA jika user eksplisit minta karena standar dokumen tim; ingatkan bahwa pengisian hasil eksekusi manual lebih repot di Word.
- Jangan menawarkan format Office secara proaktif — langsung buat .md kecuali user memintanya.

## 2. Bagian A: Test Plan

Letakkan di bagian awal dokumen (section pertama untuk md, sheet pertama jika xlsx diminta). Isi:

### Ruang lingkup pengujian
Daftar fitur/modul yang di-cover, dan yang **eksplisit tidak di-cover** (out of scope). Ambil dari struktur fitur di PRD.

### Device/Browser Matrix (khusus UI web)
Selaras dengan prinsip responsive-first di skill `web-developer` — tiga breakpoint minimal:

| Kategori | Breakpoint | Contoh device/browser |
|----------|-----------|----------------------|
| Mobile | < 768px | Chrome Android, Safari iOS |
| Tablet | 768–1024px | iPad Safari, Chrome tablet |
| Desktop | > 1024px | Chrome, Firefox, Edge terbaru |

Sesuaikan daftar browser/device dengan target user di PRD (misal aplikasi internal kantor bisa fokus Chrome desktop + mobile).

### Entry & Exit Criteria

- **Entry criteria** — kondisi sebelum pengujian dimulai. Contoh: build sudah ter-deploy di environment testing, test data tersedia, akun test per role tersedia, dokumen requirement final.
- **Exit criteria** — kondisi pengujian dinyatakan selesai. Contoh: 100% test case prioritas High dieksekusi, tidak ada bug Critical/High yang open, pass rate ≥ 95%, semua acceptance criteria ter-cover.

## 3. Bagian B: Test Case Hybrid Dua Layer

Kedua layer WAJIB ada kecuali fitur tergolong CRUD sederhana tanpa flow multi-halaman (lihat decision table di SKILL.md).

### Layer 1 — Component-Level Test Case (UI)

Uji tiap komponen UI secara terisolasi. Tiap komponen minimal punya positive case DAN negative case.

**Kolom wajib:**

| Kolom | Isi |
|-------|-----|
| Test ID | `UI-COMP-001`, `UI-COMP-002`, … |
| Komponen | Nama komponen/halaman (misal: Form Login, Tabel Daftar Pengaduan) |
| Skenario | Ringkasan satu kalimat, awali `[Positive]` atau `[Negative]` |
| Precondition | Kondisi awal yang harus terpenuhi |
| Langkah Test | Langkah bernomor, imperatif, satu aksi per langkah |
| Data Test | Data konkret yang dipakai (username, nilai input, dsb.) |
| Expected Result | Hasil yang diharapkan, spesifik dan terverifikasi |
| Device/Breakpoint | Mobile / Tablet / Desktop / Semua |
| Ref. Requirement | ID acceptance criteria di PRD (misal `AC-05`) |
| Prioritas | High / Medium / Low |
| Status | (kosong — diisi saat eksekusi) |

**Contoh Layer 1:**

| Test ID | Komponen | Skenario | Precondition | Langkah Test | Data Test | Expected Result | Device | Ref | Prioritas |
|---------|----------|----------|--------------|--------------|-----------|-----------------|--------|-----|-----------|
| UI-COMP-001 | Form Login | [Positive] Login dengan kredensial valid | User terdaftar & aktif | 1. Buka halaman login 2. Isi email & password valid 3. Klik "Masuk" | email: user@icon.co.id, pwd: valid | Redirect ke dashboard, nama user tampil di header | Semua | AC-01 | High |
| UI-COMP-002 | Form Login | [Negative] Login dengan password salah | User terdaftar & aktif | 1. Buka halaman login 2. Isi email valid, password salah 3. Klik "Masuk" | pwd: salah123 | Pesan error "Email atau password salah", tetap di halaman login, field password dikosongkan | Semua | AC-01 | High |
| UI-COMP-003 | Form Login | [Negative] Submit dengan field kosong | – | 1. Buka halaman login 2. Klik "Masuk" tanpa isi apa pun | – | Validasi inline muncul di kedua field, request tidak terkirim | Semua | AC-01 | Medium |

**Cakupan negative case UI yang perlu dipikirkan per komponen:** field kosong/wajib, format input invalid, batas panjang karakter, karakter spesial/injection sederhana, state tanpa data (empty state), state error jaringan, akses tanpa otorisasi role.

### Layer 2 — User Journey / Scenario Test Case

Uji flow bisnis end-to-end yang merangkai beberapa komponen/halaman. Sumber: user journey di PRD.

> **PENTING:** Layer 2 adalah sumber utama Artifak 4 (UAT). Susun cukup detail dan cakup positive & negative scenario, karena akan diterjemahkan ulang ke bahasa bisnis di Artifak 4. Journey yang dangkal di sini = UAT yang dangkal nanti.

**Kolom wajib:**

| Kolom | Isi |
|-------|-----|
| Test ID | `UI-FLOW-001`, … |
| Nama Journey | Nama flow bisnis (misal: Pengajuan Pengaduan sampai Selesai) |
| Skenario | `[Positive]` / `[Negative]` + ringkasan |
| Step per Halaman | Multi-baris/multi-tahap dalam satu test case — tiap tahap sebut halaman + aksi |
| Expected Result per Step | Hasil per tahap, bukan hanya hasil akhir |
| Ref. Requirement | ID user journey/AC di PRD |
| Prioritas | High / Medium / Low |
| Status | (kosong) |

**Contoh Layer 2 (satu test case multi-step):**

| Test ID | UI-FLOW-001 |
|---------|-------------|
| Nama Journey | Pengajuan pengaduan pelanggan sampai selesai |
| Skenario | [Positive] Pelanggan mengajukan pengaduan, petugas memproses, pelanggan menerima notifikasi selesai |
| Step 1 | **Halaman Dashboard Pelanggan** — klik "Buat Pengaduan" → Expected: form pengaduan terbuka |
| Step 2 | **Form Pengaduan** — isi kategori, deskripsi, lampiran foto; klik "Kirim" → Expected: konfirmasi terkirim + nomor tiket muncul |
| Step 3 | **Dashboard Petugas** (login sebagai petugas) — tiket baru muncul di antrian → Expected: status "Baru", data sesuai input pelanggan |
| Step 4 | **Detail Tiket** — petugas ubah status ke "Diproses" lalu "Selesai" dengan catatan → Expected: status berubah, riwayat tercatat |
| Step 5 | **Notifikasi Pelanggan** — pelanggan buka aplikasi → Expected: notifikasi tiket selesai, detail catatan petugas terbaca |

Pasangkan dengan minimal satu negative journey, misal: `UI-FLOW-002 [Negative] Pengajuan gagal karena lampiran melebihi batas ukuran — sistem menolak di Step 2 dengan pesan jelas, tiket tidak terbentuk`.

## 4. API Test Case (section terpisah dari UI)

Dalam dokumen yang sama, buat section/sheet terpisah untuk API. Sumber utama: API contract di technical design.

**Kolom wajib:**

| Kolom | Isi |
|-------|-----|
| Test ID | `API-COMP-001`, … |
| Endpoint | Path lengkap (misal `/api/v1/tickets`) |
| Method | GET / POST / PUT / PATCH / DELETE |
| Skenario | `[Positive]` / `[Negative]` + ringkasan |
| Request Payload | Contoh payload konkret (JSON) |
| Auth | Jenis auth + kondisi token (valid/expired/tanpa token) |
| Expected Status Code | 200 / 201 / 400 / 401 / 403 / 429 / dst. |
| Expected Response Body | Struktur/field kunci yang harus ada |
| Ref. Requirement | ID AC/spesifikasi di technical design |
| Prioritas | High / Medium / Low |
| Status | (kosong) |

**Negative case API yang WAJIB disertakan per endpoint** (jangan hanya happy path):

1. **Payload invalid** — field wajib hilang, tipe data salah, nilai di luar rentang → expected 400 + pesan error terstruktur
2. **Token expired/invalid** → expected 401
3. **Unauthorized access** — token valid tapi role tidak berhak → expected 403
4. **Rate limit** — request melebihi batas → expected 429 (kalau ada rate limiting di technical design)

**Contoh:**

| Test ID | Endpoint | Method | Skenario | Payload | Auth | Status | Response |
|---------|----------|--------|----------|---------|------|--------|----------|
| API-COMP-001 | /api/v1/tickets | POST | [Positive] Buat tiket valid | `{"category":"gangguan","description":"..."}` | Bearer valid (role: pelanggan) | 201 | Berisi `ticket_id`, `status:"baru"` |
| API-COMP-002 | /api/v1/tickets | POST | [Negative] Tanpa field category | `{"description":"..."}` | Bearer valid | 400 | `errors[]` menyebut field `category` |
| API-COMP-003 | /api/v1/tickets | POST | [Negative] Token expired | payload valid | Bearer expired | 401 | Pesan token tidak valid |

## 5. Bagian C: Kolom Hasil Eksekusi & Bug Summary

Menyatu di dokumen yang sama — bukan file terpisah.

**Kolom eksekusi per test case** (template kosong, siap diisi user saat eksekusi manual):

| Kolom | Isi saat eksekusi |
|-------|-------------------|
| Actual Result | Apa yang benar-benar terjadi |
| Status | Pass / Fail |
| Bug ID | `BUG-001`, … (hanya jika Fail) |
| Severity | Critical / High / Medium / Low |
| Screenshot/Log | Referensi bukti (nama file/link) |

**Section "Bug Summary"** di akhir dokumen: rangkuman semua test case berstatus Fail, dikelompokkan per severity. Di md, buat section `## Bug Summary` dengan tabel markdown. Jika user minta xlsx, buat sheet Bug Summary; kalau memungkinkan pakai formula/filter yang menarik baris Fail otomatis dari sheet test case — kalau tidak praktis, sediakan tabel kosong dengan instruksi pengisian.

Struktur Bug Summary:

| Bug ID | Test ID Asal | Severity | Komponen | Ringkasan | Status Bug |
|--------|--------------|----------|----------|-----------|------------|

Definisi severity (cantumkan di dokumen supaya konsisten):
- **Critical** — sistem crash, data hilang/korup, flow bisnis utama total tidak jalan
- **High** — fitur utama gagal, ada workaround tapi menyulitkan
- **Medium** — fitur sekunder bermasalah, workaround mudah
- **Low** — kosmetik, typo, ketidaknyamanan minor

## 6. Bagian D: Generate Task Baru dari Bug

Setelah user mengisi kolom hasil eksekusi, ATAU langsung memberi tahu temuan bug secara lisan, skill mengubah Bug Summary menjadi daftar task siap kirim ke tim development. Format mengikuti pola task di `system-architecture-designer` supaya konsisten:

```
Task ID     : TASK-BUG-001
Judul       : [Fix] Pesan error tidak muncul saat password salah di form login
Deskripsi   : Test case UI-COMP-002 gagal — saat password salah, sistem
              redirect ke halaman kosong alih-alih menampilkan pesan error.
Langkah Reproduce:
  1. Buka halaman login
  2. Isi email valid, password salah
  3. Klik "Masuk"
  Hasil aktual: halaman kosong (blank)
  Hasil diharapkan: pesan "Email atau password salah" di halaman login
Prioritas   : High (mengikuti severity bug)
Komponen    : Form Login (frontend)
Skill tujuan: web-developer
Ref         : BUG-001, UI-COMP-002, AC-01
```

**Routing skill tujuan berdasarkan komponen:**

| Komponen bermasalah | Skill tujuan |
|---------------------|--------------|
| UI web / halaman / komponen frontend | `web-developer` |
| Aplikasi mobile (Android/iOS/Flutter/RN) | `mobile-developer` |
| Endpoint API / service / database / auth server-side | `backend-developer` |
| Tidak jelas / lintas layer | Tanyakan ke user atau tandai "perlu triase" |

## 7. Traceability & Gap Analysis

- Setiap test case (Layer 1, Layer 2, API) wajib punya kolom **Ref. Requirement** yang menunjuk ID acceptance criteria/fitur di PRD atau spesifikasi di technical design.
- Di akhir dokumen, buat section **Gap Analysis**: daftar semua acceptance criteria dari PRD, tandai mana yang sudah ter-cover (sebut Test ID-nya) dan mana yang **belum ter-cover sama sekali** — yang belum ter-cover ditandai eksplisit sebagai gap, jangan disembunyikan.

| AC ID | Deskripsi AC | Ter-cover oleh | Status |
|-------|--------------|----------------|--------|
| AC-01 | User bisa login dengan email terdaftar | UI-COMP-001..003, API-COMP-010 | ✔ Covered |
| AC-07 | Sistem kirim email notifikasi H-1 jatuh tempo | – | ✖ **GAP — belum ada test case** |

- Kalau input hanya deskripsi fitur singkat (tanpa PRD formal), tetap buat kolom Ref berisi nomor requirement buatan sendiri (misal `REQ-01` dari poin deskripsi user), dan beri catatan di Test Plan: *"Test case disusun dari deskripsi informal — traceability belum tervalidasi ke requirement formal."*

## 8. Konvensi Test ID & Prioritas

**Prefix Test ID:**
- `UI-COMP-xxx` — UI component-level (Layer 1)
- `UI-FLOW-xxx` — UI user journey (Layer 2)
- `API-COMP-xxx` — API component-level

**Penentuan prioritas:**
- **High** — flow bisnis utama, keamanan/auth, transaksi, data kritis
- **Medium** — fitur pendukung yang sering dipakai
- **Low** — kosmetik, fitur jarang dipakai, edge case sangat langka

Urutan penyusunan: prioritaskan High dulu supaya kalau waktu eksekusi terbatas, user bisa berhenti di batas prioritas yang jelas.
