# Template Struktur PRD

Ini kontrak struktur dokumen. Kolom "Mode" menunjukkan kapan bab dipakai:
**L** = PRD Lengkap, **R** = PRD Ringkas, **BA** = Mode BA (requirement saja).

| # | Bab | L | R | BA | Catatan |
|---|---|---|---|---|---|
| 1 | Executive Summary | ✓ | ✓ | – | Maks. 1 halaman |
| 2 | Latar Belakang & Problem Statement | ✓ | ✓ | ✓ | |
| 3 | Visi & Tujuan Produk (Goals + Success Metrics) | ✓ | ✓ (metrics maks. 3) | – | |
| 4 | Target User & Persona | ✓ | ✓ (boleh daftar aktor saja) | ✓ (daftar aktor) | |
| 5 | Proses Bisnis (As-Is vs To-Be) | ✓ | ✓ | ✓ | + diagram |
| 6 | Functional Requirements (per epic/modul, MoSCoW) | ✓ | ✓ | ✓ | Wajib tabel |
| 7 | Non-Functional Requirements | ✓ | ✓ (yang relevan saja) | ✓ | |
| 8 | Acceptance Criteria | ✓ | ✓ | ✓ | Wajib untuk semua Must |
| 9 | User Flow / User Journey Utama | ✓ | ✓ | opsional | + diagram jika multi-aktor |
| 10 | Roadmap & Fase Implementasi | ✓ (MVP → fase lanjutan) | ✓ (1 fase saja) | – | |
| 11 | Asumsi, Batasan & Risiko | ✓ | ✓ | ✓ | Tidak boleh dihilangkan |
| 12 | Dependency & Integrasi Sistem Lain | ✓ | jika ada | jika ada | |
| 13 | Lampiran | opsional | opsional | opsional | Glossary, detail tambahan |

---

## Panduan isi per bab

### 1. Executive Summary
Satu halaman maksimal: apa aplikasinya, masalah apa yang diselesaikan, siapa penggunanya, apa hasil yang diharapkan. Ditulis TERAKHIR setelah bab lain selesai, supaya benar-benar merangkum. Pembaca target: eksekutif yang hanya baca halaman ini.

### 2. Latar Belakang & Problem Statement
- Kondisi saat ini dan rasa sakitnya (pain points) — konkret, bukan generik. "Proses approval SPPD memakan 3–5 hari karena manual via email" lebih baik daripada "proses saat ini tidak efisien".
- Dampak bisnis jika dibiarkan (waktu, biaya, risiko, kepatuhan).
- Kenapa sekarang (urgensi/momentum), jika relevan.

### 3. Visi & Tujuan Produk
- **Visi**: 1–2 kalimat aspiratif tapi spesifik.
- **Goals**: 3–5 tujuan, masing-masing terukur.
- **Success Metrics / KPI**: tabel `Metrik | Baseline saat ini | Target | Cara ukur`. Jika baseline tidak diketahui, tulis "belum terukur — **[Perlu validasi stakeholder]**".

### 4. Target User & Persona
Format persona (PRD Lengkap):

> **Nama peran** (mis. Pegawai Lapangan)
> - Konteks: siapa mereka, di mana bekerja
> - Kebutuhan utama: apa yang mereka ingin capai
> - Frustrasi saat ini: apa yang menghambat
> - Frekuensi pakai: harian / mingguan / insidental

Untuk PRD Ringkas / Mode BA, cukup tabel `Aktor | Peran dalam sistem | Kebutuhan utama`.

### 5. Proses Bisnis (As-Is vs To-Be)
- Narasi singkat as-is (2–4 kalimat) + diagram alur as-is.
- Narasi singkat to-be + diagram alur to-be.
- Tabel perbandingan poin perubahan kunci: `Aspek | As-Is | To-Be | Manfaat`.
- Diagram: delegasikan ke skill `diagram-builder` jika tersedia; jika tidak, Mermaid flowchart. Untuk alur multi-aktor, gunakan swimlane/subgraph per aktor.

### 6. Functional Requirements
Kelompokkan per **epic/modul**. Per epic, tabel:

| ID | Fitur | Deskripsi singkat | Aktor | Prioritas (MoSCoW) |
|---|---|---|---|---|
| FR-AUTH-01 | Login SSO | Autentikasi via SSO korporat existing | Semua | Must |

Konvensi ID: `FR-<KODE_MODUL>-<NOMOR>`. Kode modul 3–5 huruf kapital. ID harus stabil — jangan diubah saat revisi, fitur baru dapat nomor lanjutan.

Aturan MoSCoW:
- **Must** — tanpa ini produk gagal memenuhi tujuan intinya.
- **Should** — penting, tapi ada workaround sementara.
- **Could** — nice to have, dikerjakan jika kapasitas tersedia.
- **Won't (for now)** — eksplisit di-scope-out untuk fase ini. Tulis alasannya satu kalimat, ini mencegah scope creep dan pertanyaan berulang.

Jangan biarkan semua fitur berstatus Must — jika user menganggap semuanya Must, ajak diskusi singkat: "kalau hanya boleh rilis 5 fitur di bulan pertama, mana yang dipilih?"

### 7. Non-Functional Requirements
Cakup yang relevan saja, tapi selalu pertimbangkan:
- **Performa**: response time target, jumlah user concurrent puncak.
- **Ketersediaan**: jam operasional kritis, target uptime jika relevan.
- **Keamanan**: autentikasi/otorisasi, data sensitif apa yang disimpan, audit trail.
- **Skalabilitas**: proyeksi pertumbuhan user/data.
- **Kepatuhan/Compliance**: untuk lingkungan BUMN/regulated — regulasi internal, UU PDP (perlindungan data pribadi), kebijakan keamanan informasi korporat, kebutuhan audit. Jika tidak yakin regulasi mana yang berlaku, tulis kebutuhan generik + **[Perlu validasi stakeholder]**.
- **Kompatibilitas**: browser/OS/device yang wajib didukung, integrasi dengan sistem existing.

Format: tabel `ID (NFR-XX) | Kategori | Requirement | Target terukur`.

### 8. Acceptance Criteria
Format **Given-When-Then** per fitur, minimal untuk semua fitur Must:

> **FR-AUTH-01 — Login SSO**
> - Given pegawai memiliki akun SSO aktif, When ia login dengan kredensial valid, Then ia diarahkan ke dashboard sesuai perannya dalam ≤ 3 detik.
> - Given kredensial tidak valid, When ia mencoba login, Then sistem menampilkan pesan error tanpa membocorkan apakah username terdaftar.

Kriteria harus **bisa diverifikasi** (testable). Hindari kata "user-friendly", "cepat", "mudah" tanpa ukuran.

### 9. User Flow / User Journey Utama
Pilih 2–4 alur terpenting (bukan semua). Per alur: judul, aktor, langkah bernomor, lalu diagram. Alur error/edge yang penting (mis. approval ditolak) disebut sebagai cabang, tidak perlu diagram terpisah kecuali kompleks.

### 10. Roadmap & Fase Implementasi
- **PRD Lengkap**: tabel fase — `Fase | Cakupan (epic/fitur) | Kriteria selesai | Estimasi durasi kasar`. Fase 1 = MVP: himpunan Must minimum yang sudah memberi nilai nyata ke user.
- **PRD Ringkas**: satu fase saja, cukup daftar cakupan + kriteria selesai.
- Estimasi: ukuran kasar (S/M/L atau rentang minggu), BUKAN angka man-days/biaya presisi.

### 11. Asumsi, Batasan & Risiko
Tiga tabel terpisah:
- Asumsi: `Asumsi | Dampak jika salah | Status validasi`
- Batasan: `Batasan | Sumber (budget/waktu/teknologi/kebijakan)`
- Risiko: `Risiko | Kemungkinan (T/S/R) | Dampak (T/S/R) | Mitigasi`

Semua asumsi yang dibuat sendiri selama penyusunan WAJIB masuk tabel asumsi dengan status "**Perlu validasi stakeholder**".

### 12. Dependency & Integrasi Sistem Lain
Tabel: `Sistem/Layanan | Jenis keterkaitan (data masuk/keluar/auth/dll) | Pemilik sistem | Status kesiapan`. Termasuk dependency non-teknis (mis. kebijakan yang harus terbit dulu).

### 13. Lampiran
Glossary istilah, detail data model kasar, referensi dokumen sumber (notulen rapat, dsb.) jika ada.

---

## Konvensi format dokumen Word

- Heading 1 = judul bab bernomor ("1. Executive Summary"), Heading 2 = sub-bab.
- Halaman pertama: judul dokumen, nama produk, versi dokumen (mulai v0.1 untuk draft), tanggal, penyusun, status (Draft / Untuk Review / Final).
- Tabel riwayat revisi di awal dokumen: `Versi | Tanggal | Perubahan | Oleh`.
- Sisipkan Table of Contents setelah halaman judul.
- Penanda asumsi di badan teks: teks bold **[Perlu validasi stakeholder]** — konsisten satu frasa ini saja supaya mudah dicari (Ctrl+F) oleh reviewer.
