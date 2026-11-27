# Referensi: System Architecture, Data Architecture & Technical Design (Bab 4–6)

## Bab 4 — System Architecture

### Decision table: gaya arsitektur

Keputusan paling mahal di dokumen ini. Jangan default ke microservices.

| Kondisi | Pilihan | Alasan |
|---|---|---|
| Tim ≤ 5 dev, domain belum stabil, time-to-market prioritas | **Monolith (terstruktur)** | Deployment & debugging paling sederhana; pecah nanti setelah domain jelas |
| Tim 5–15 dev, domain mulai jelas, ingin opsi pecah di masa depan | **Modular monolith** | Batas modul tegas di kode (satu deployable); jalur evolusi termurah menuju microservices |
| Tim multi-squad, kebutuhan scaling berbeda per domain (misal modul absensi bebannya 100x modul master data), rilis independen dibutuhkan | **Microservices** | Scaling & deployment per service; harganya: kompleksitas operasional (observability, distributed tracing, koordinasi API) |
| Re-engineering monolith existing yang bermasalah | **Strangler pattern** — pecah bertahap per domain | Big-bang rewrite berisiko tinggi; migrasi bertahap mempertahankan sistem berjalan |

Jika microservices dipilih, tentukan **pembagian service berdasarkan domain bisnis** (bukan layer teknis). Tulis daftar service + tanggung jawab satu kalimat + siapa pemilik datanya. Aturan penting: satu service = satu pemilik data; service lain akses lewat API, bukan query langsung ke DB tetangga.

### Visual — delegasikan ke diagram-builder

SELALU gunakan skill `diagram-builder` untuk:
- **Component diagram** — service/modul + arah dependensi + protokol (REST/gRPC/queue)
- **Deployment diagram** — node infra (LB, app server/pod, DB, cache, queue), zona jaringan (DMZ/internal), replikasi
- **Sequence diagram** — hanya untuk 2–3 alur paling kritis/kompleks (misal alur approval multi-level), bukan semua alur

Jangan menggambar diagram ASCII/manual di dokumen teks. Jika diagram-builder tidak tersedia, fallback ke Mermaid yang dirender jadi gambar, dan beri catatan.

### Integrasi antar sistem

Untuk tiap sistem eksternal, tulis tabel:

| Sistem | Arah | Protokol | Data | Pola kegagalan |
|---|---|---|---|---|
| SSO korporat | Inbound auth | OIDC/SAML | Identitas pegawai | Jika SSO down → login gagal total (accepted) atau cache token (tentukan) |
| HRIS existing | Pull harian | REST + API key | Master pegawai | Retry + alert; data stale maks 24 jam |

Kolom "pola kegagalan" sering dilupakan — justru ini yang membedakan desain matang: apa yang terjadi saat sistem tetangga mati.

## Bab 5 — Data Architecture (level ringkasan saja)

Batas tanggung jawab: bab ini berhenti di **entitas utama + relasi + karakteristik data**. ERD lengkap, tipe kolom, indexing → delegasikan ke skill `database-designer`, dan tulis rujukan eksplisit di dokumen.

Isi bab:
1. **Daftar entitas utama** (10–20 entitas inti, bukan semua tabel) + deskripsi satu kalimat + pemilik (service/modul mana).
2. **Relasi kunci** dalam narasi atau diagram entitas high-level (via diagram-builder).
3. **Karakteristik data** yang mempengaruhi arsitektur: volume (baris/tahun), pola akses (write-heavy? read-heavy? reporting?), retensi & arsip, data sensitif yang butuh enkripsi.
4. **Strategi reporting** jika ada beban laporan berat: read replica / materialized view — konsisten dengan keputusan Bab 2.

## Bab 6 — Technical Design per Modul

Untuk tiap modul/fitur utama dari PRD (gunakan pengelompokan yang sama dengan PRD agar mudah ditelusuri):

```
6.x Modul <Nama>
    - Tanggung jawab & batasan modul (apa yang BUKAN urusan modul ini)
    - Requirement yang dipenuhi: FR-xx, FR-yy (rujuk ID dari Bab 3)
    - Alur utama (narasi singkat; sequence diagram hanya jika kompleks)
    - API contract overview
    - Keputusan desain spesifik modul + alasannya
```

### API contract overview — level desain, bukan spesifikasi penuh

Cukup tabel endpoint utama. Spesifikasi lengkap (schema request/response penuh, error codes) adalah pekerjaan tim dev saat implementasi:

| Method | Endpoint | Fungsi | Auth |
|---|---|---|---|
| POST | /api/v1/attendance/clock-in | Catat clock-in + validasi geofence | Bearer (pegawai) |
| GET | /api/v1/attendance/team | Rekap kehadiran tim | Bearer (atasan) |

Jika modul > ~15 endpoint, cukup tulis kelompok endpoint + contoh, jangan enumerasi semua.

### Security design

Minimal jawab empat hal:
1. **Autentikasi** — mekanisme (SSO/OIDC, JWT), masa berlaku token, refresh strategy.
2. **Autorisasi** — model (RBAC paling umum; ABAC jika aturan kompleks seperti approval berbasis level jabatan), di mana dicek (gateway/middleware/service).
3. **Data sensitif** — inventaris singkat (gaji, NIK, data kesehatan), perlakuan: enkripsi at-rest, masking di log, pembatasan akses.
4. **Audit trail** — aksi apa yang dicatat (approval, perubahan master data), retensi log.

Untuk mode LEAN (aplikasi internal kecil), cukup poin 1–2 dalam beberapa kalimat — jangan menulis threat modeling penuh untuk tools internal sederhana.
