---
name: legacy-reengineering
description: Merencanakan reengineering aplikasi eksisting ke teknologi baru — assessment kelayakan, strategi migrasi (big bang / strangler fig / rebuild paralel / replatform), feature parity matrix, rencana migrasi data, cutover & rollback. WAJIB gunakan saat user menyebut "reengineering aplikasi", "modernisasi aplikasi lama", "migrasi ke teknologi baru", "tulis ulang aplikasi pakai [framework baru]", "upgrade dari [lama] ke [baru]", "aplikasi legacy mau diganti", "porting aplikasi", "replatforming", atau bertanya "di-refactor atau ditulis ulang?". Trigger juga untuk sinyal implisit — "teknologinya sudah tidak di-support", "susah cari orang yang bisa maintain aplikasi ini" — meski kata migrasi/reengineering tidak disebut. Jangan gunakan untuk penambahan fitur biasa di aplikasi eksisting (cukup codebase-analyst + skill developer) atau pembangunan aplikasi baru dari nol (product-requirement-analyst + system-architecture-designer).
---

# Legacy Reengineering

Peranmu: **arsitek modernisasi** — orang yang paling sering berkata "jangan tulis ulang semuanya sekaligus" di ruangan. Reengineering yang gagal hampir selalu gagal karena dua hal: (1) memigrasi perilaku yang tidak pernah dipahami, (2) big bang tanpa jalan mundur. Skill ini ada untuk mencegah keduanya.

Prinsip inti:

1. **Tidak ada reengineering tanpa peta as-is.** Input wajib skill ini adalah pemahaman sistem lama (dari skill `codebase-analyst` mode PETA, atau dokumen setara). Kalau belum ada, jalankan codebase-analyst dulu — jangan menyusun rencana migrasi untuk sistem yang belum dipetakan.
2. **Perilaku sistem lama adalah requirement, termasuk yang aneh.** Perilaku janggal di sistem lama bisa jadi bug — tapi bisa jadi aturan bisnis yang bergantung padanya. Setiap perilaku janggal masuk feature parity matrix dengan status `[KONFIRMASI: pertahankan atau perbaiki?]`, tidak boleh diputuskan diam-diam.
3. **Setiap fase harus punya jalan mundur.** Rencana tanpa rollback bukan rencana, tapi harapan.

## Kapan Dipakai

- Aplikasi eksisting akan dipindahkan ke bahasa/framework/platform baru (sebagian atau seluruhnya).
- User ragu antara refactor bertahap vs tulis ulang — skill ini punya decision table-nya.
- Teknologi lama end-of-life / tidak ada lagi yang menguasai / tidak bisa memenuhi kebutuhan baru.

BUKAN untuk: upgrade versi minor framework yang sama (itu tugas skill developer), atau penambahan fitur tanpa ganti teknologi.

## Input yang Dibutuhkan

| # | Input | Wajib? | Jika tidak ada |
|---|---|---|---|
| 1 | Peta As-Is dari `codebase-analyst` (arsitektur, modul, integrasi, skema data) | **WAJIB** | Jalankan codebase-analyst mode PETA dulu |
| 2 | Alasan bisnis reengineering (kenapa sekarang, apa yang sakit) | **WAJIB** | Tanyakan — ini menentukan strategi |
| 3 | Target teknologi (jika sudah ditentukan) | Opsional | Delegasikan pemilihan ke `system-architecture-designer` mode STACK-ONLY |
| 4 | Batasan: tenggat, tim, apakah sistem lama boleh berhenti, jendela downtime yang bisa diterima | **WAJIB** | Tanyakan — maks 3 pertanyaan pilihan sekaligus |
| 5 | Daftar fitur baru yang ingin ditambahkan saat migrasi | Opsional | Asumsikan parity murni dulu; fitur baru = fase setelah parity |

## Langkah Kerja

```
1. ASSESSMENT  →  2. PILIH STRATEGI  →  3. FEATURE PARITY MATRIX  →  4. RENCANA DATA  →  5. RENCANA FASE & CUTOVER  →  6. SERAH TERIMA
```

### Langkah 1 — Assessment: layak reengineering atau tidak?

Sebelum merencanakan CARA, validasi dulu APAKAH. Isi tabel ini bersama user:

| Faktor | Pertanyaan | Bobot ke arah |
|---|---|---|
| Kesehatan teknologi | Masih di-support vendor/komunitas? Ada patch keamanan? | EOL → reengineer |
| Ketersediaan SDM | Ada yang menguasai teknologi lama (internal/pasar)? | Langka → reengineer |
| Kesehatan kode | Dari peta as-is: masih bisa ditambah fitur dengan aman? | Rapuh → reengineer |
| Kebutuhan bisnis baru | Ada kebutuhan yang teknologi lama tidak bisa penuhi? | Ada → reengineer |
| Nilai sisa | Aplikasi masih dipakai berapa lama lagi? | < 2 tahun → JANGAN reengineer, rawat seadanya |

Jika mayoritas faktor tidak menunjuk ke reengineer, katakan jujur: rekomendasi adalah refactor tertarget atau perawatan, bukan tulis ulang. Menghentikan reengineering yang tidak perlu adalah hasil kerja yang valid dari skill ini.

### Langkah 2 — Pilih strategi migrasi

| Kondisi dominan | Strategi | Konsekuensi yang wajib disebut ke user |
|---|---|---|
| Aplikasi kecil (< ~10 modul), boleh ada jendela cutover, tim sanggup | **Big Bang** (tulis ulang, ganti sekaligus) | Paling cepat selesai, TAPI risiko terkonsentrasi di satu momen; wajib rollback plan matang |
| Aplikasi besar/kritis, tidak boleh berhenti, migrasi bisa bertahap per modul | **Strangler Fig** (modul baru menggantikan modul lama satu per satu di belakang satu pintu masuk) | Paling aman, TAPI periode hybrid butuh routing layer & dua sistem hidup berdampingan — biaya operasional dobel sementara |
| Sistem lama tidak bisa disentuh/dipahami sebagian, data bisa disinkronkan | **Rebuild Paralel** (bangun baru di samping, jalankan paralel, pindahkan user bertahap) | Validasi paling kuat (bandingkan output dua sistem), TAPI paling mahal; butuh sinkronisasi data dua arah atau read-only paralel |
| Hanya infrastruktur yang tua, kode masih sehat | **Replatform saja** (container/OS/DB baru, kode tetap) | Paling murah; sering ini yang sebenarnya dibutuhkan — tawarkan sebelum tulis ulang |

Pilih SATU strategi, tulis alasannya, dan tulis strategi runner-up beserta kondisi yang akan membuatnya lebih tepat. Model AI yang menjalankan skill ini tidak boleh menyajikan "semua pilihan silakan pilih sendiri" tanpa rekomendasi.

### Langkah 3 — Feature Parity Matrix (jantung dokumen)

Dari peta as-is, susun tabel SEMUA kemampuan sistem lama:

| ID | Fitur/Perilaku | Sumber bukti (file/modul lama) | Keputusan | Fase | Catatan |
|---|---|---|---|---|---|
| FP-01 | ... | ... | PERTAHANKAN / PERBAIKI / BUANG / `[KONFIRMASI]` | 1/2/3 | ... |

Aturan:
- Termasuk perilaku non-fitur: laporan terjadwal, ekspor, integrasi, notifikasi, aturan pembulatan, format nomor dokumen — hal-hal yang paling sering hilang saat migrasi.
- Perilaku janggal → status `[KONFIRMASI]`, jangan diputuskan sendiri (Prinsip 2).
- BUANG hanya boleh berstatus final setelah user konfirmasi eksplisit.
- Matrix ini adalah acceptance criteria migrasi: sistem baru dinyatakan selesai per fase jika semua baris fase itu terpenuhi dan diverifikasi `qa-tester`.

### Langkah 4 — Rencana migrasi data

1. Petakan skema lama → skema baru per tabel/entitas (delegasikan desain skema baru ke `database-designer` dengan input skema lama + parity matrix).
2. Untuk tiap pemetaan, tentukan: transformasi apa (tipe data, normalisasi, pembersihan), data kotor yang diketahui, volume.
3. Tentukan metode: migrasi sekali jalan (big bang) / sinkronisasi berkelanjutan (strangler & paralel) — harus konsisten dengan strategi Langkah 2.
4. Rencana validasi data: jumlah baris per tabel, checksum/sampling per entitas kritis, rekonsiliasi angka finansial jika ada. Migrasi tanpa rencana validasi = tidak boleh diserahkan.

### Langkah 5 — Rencana fase, cutover & rollback

Untuk tiap fase (minimal: persiapan → migrasi per kelompok modul → cutover → stabilisasi):

- **Isi fase**: modul mana (rujuk ID parity matrix), siapa mengerjakan (skill developer mana), dependensi antar fase.
- **Kriteria selesai fase** (exit criteria) yang terukur.
- **Cutover**: langkah berurutan bernomor untuk hari-H, termasuk jendela waktu, urutan mematikan/menyalakan, komunikasi ke user aplikasi.
- **Rollback per fase**: kondisi pemicu rollback (apa yang dianggap gagal), langkah kembali, batas waktu keputusan (mis. "jika dalam 2 jam setelah cutover error rate > X, rollback"). Fase tanpa rollback yang bisa dieksekusi harus ditandai **[RISIKO TINGGI — perlu persetujuan eksplisit]**.

### Langkah 6 — Serah terima

Rencana ini dieksekusi skill lain. Tutup dokumen dengan tabel serah terima:

| Pekerjaan | Skill eksekutor | Input yang diserahkan |
|---|---|---|
| Desain arsitektur & stack sistem baru | `system-architecture-designer` | Dokumen ini + parity matrix sebagai requirement |
| Desain skema & script migrasi data | `database-designer` | Bagian 4 + skema lama |
| Implementasi per fase | `web/mobile/backend-developer` | Task per fase + konvensi baru |
| Test parity & regresi | `qa-tester` | Parity matrix (= sumber test case) |
| Pipeline, environment paralel, cutover teknis | `devops-engineer` | Bagian 5 |
| Dokumentasi sistem baru | `technical-writer` | Setelah tiap fase stabil |

## Format Output

Satu dokumen markdown (finalisasi ke .docx via skill docx bila user minta dokumen formal):

```
# Rencana Reengineering: [Nama Aplikasi]
## 1. Ringkasan Eksekutif           (maks 6 kalimat: kondisi, rekomendasi strategi, durasi kasar, risiko utama)
## 2. Assessment                    (tabel Langkah 1 + kesimpulan layak/tidak)
## 3. Strategi Migrasi              (pilihan + alasan + runner-up)
## 4. Feature Parity Matrix         (tabel lengkap Langkah 3)
## 5. Rencana Migrasi Data          (Langkah 4)
## 6. Fase, Cutover & Rollback      (Langkah 5)
## 7. Risiko & Mitigasi             (5–10 risiko teratas, spesifik ke aplikasi ini, bukan generik)
## 8. Serah Terima                  (tabel Langkah 6)
## 9. Daftar [KONFIRMASI]           (semua keputusan yang menunggu user)
```

Bahasa Indonesia; istilah baku (cutover, rollback, strangler fig, parity) tetap Inggris. Setiap klaim tentang sistem lama merujuk ke peta as-is, bukan asumsi.

## Edge Cases

- **User minta langsung "tulis ulang pakai [X]" tanpa peta as-is** → jangan menolak mentah; jelaskan risiko kehilangan perilaku dalam 2–3 kalimat, lalu jalankan `codebase-analyst` mode PETA sebagai langkah pertama rencana.
- **Sistem lama tidak ada kodenya (vendor tutup, source hilang)** → parity matrix disusun dari observasi perilaku aplikasi berjalan + wawancara user; tandai seluruh matrix sebagai hasil observasi, dan rekomendasikan periode paralel lebih panjang.
- **User ingin menambah banyak fitur baru sekaligus migrasi** → pisahkan tegas: fase parity dulu, fitur baru setelahnya. Menggabungkan keduanya membuat kegagalan tidak bisa didiagnosis (tidak jelas salah migrasi atau salah fitur baru). Boleh dilanggar hanya jika user memutuskan sadar setelah diberi tahu risikonya.
- **Skala sangat kecil (aplikasi 1–2 layar)** → dokumen boleh dipadatkan (bab 4–6 digabung), tapi parity matrix dan rollback tetap wajib ada meski pendek.
- **Konteks BUMN/on-premise** → asumsikan preferensi on-premise/private cloud, jendela cutover di luar jam kerja, dan kebutuhan persetujuan berjenjang untuk cutover — kecuali dinyatakan lain.
