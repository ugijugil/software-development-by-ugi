# Referensi: Software Requirement Specification / SRS (Bab 3)

Tujuan bab ini: menurunkan requirement PRD ke bentuk yang **bisa diverifikasi tim dev & QA**. Setiap requirement harus punya ID agar bisa dirujuk di technical design (Bab 6) dan task breakdown (Bab 7).

## Struktur Bab SRS

```
3.1 Functional Requirements
3.2 Non-Functional Requirements
3.3 Constraint Teknis
```

## 3.1 Functional Requirements (FR)

Turunkan dari fitur di PRD. Satu fitur PRD bisa pecah jadi beberapa FR. Format tabel:

| ID | Requirement | Sumber (PRD) | Prioritas | Kriteria Verifikasi |
|---|---|---|---|---|
| FR-01 | Sistem dapat mencatat clock-in pegawai dengan validasi geofence radius kantor | PRD §2.1 | Must | Clock-in di luar radius ditolak dengan pesan jelas |
| FR-02 | Atasan dapat menyetujui/menolak pengajuan cuti dari aplikasi mobile | PRD §2.3 | Must | Status berubah & notifikasi terkirim ke pemohon |

Aturan penulisan:
- Kalimat aktif, satu kemampuan per baris ("Sistem dapat..." / "Aktor X dapat...").
- Prioritas pakai MoSCoW (Must/Should/Could/Won't) — selaras dengan prioritas PRD jika ada.
- **Kriteria verifikasi wajib ada** — kalau tidak bisa diverifikasi, requirement-nya belum jelas; kembalikan sebagai pertanyaan ke user.
- Jangan menyalin ulang seluruh narasi PRD — SRS adalah bentuk terstruktur, bukan duplikat.

## 3.2 Non-Functional Requirements (NFR)

Ini bagian yang paling sering kosong di dokumen buruk. Gunakan checklist kategori berikut — isi yang relevan, tandai eksplisit yang tidak berlaku:

| Kategori | Pertanyaan pemandu | Contoh NFR terukur |
|---|---|---|
| **Performa** | Response time target? Throughput puncak? | NFR-01: p95 response time API < 500 ms pada beban 200 req/detik |
| **Skalabilitas** | Pertumbuhan user 1–3 tahun? Beban musiman (misal clock-in serentak jam 07.30)? | NFR-02: sistem menangani lonjakan 5x beban normal pada jam sibuk tanpa degradasi |
| **Availability** | Toleransi downtime? Jam operasional kritis? | NFR-03: uptime 99,5%/bulan; maintenance window di luar jam kerja |
| **Keamanan** | Autentikasi? Data sensitif apa? Standar internal? | NFR-04: autentikasi via SSO korporat; data gaji dienkripsi at-rest (AES-256) |
| **Compliance** | Regulasi/kebijakan yang mengikat (UU PDP, kebijakan TI BUMN)? | NFR-05: data pribadi pegawai mengikuti ketentuan UU PDP; audit log 12 bulan |
| **Maintainability** | Siapa yang memelihara? Standar kode? | NFR-06: coverage unit test minimal untuk service kritikal; dokumentasi API otomatis |
| **Usability/Compat** | Device/browser minimum? Kondisi jaringan lapangan? | NFR-07: mobile app berfungsi pada Android 8+ dan kondisi jaringan 3G |

Aturan: **NFR harus terukur.** "Sistem harus cepat" bukan requirement. Jika angka tidak tersedia dari PRD, ajukan angka wajar sebagai asumsi eksplisit dan tandai untuk dikonfirmasi.

## 3.3 Constraint Teknis

Batasan yang bukan pilihan, melainkan keadaan yang harus diterima:

- Infrastruktur: on-premise / private cloud / public cloud yang diizinkan
- Sistem existing yang wajib diintegrasikan (SSO/AD, HRIS, API korporat) beserta protokolnya
- Standar organisasi: DBMS wajib, bahasa yang disetujui, kebijakan keamanan jaringan (misal semua traffic lewat F5/proxy korporat)
- Batasan lisensi/biaya
- Batasan tim: komposisi skill yang tersedia

Constraint mempengaruhi Bab 2 dan 4 — tulis sebelum atau bersamaan dengan keputusan arsitektur, dan rujuk balik ("pilihan X di Bab 2 dibatasi oleh Constraint C-02").
