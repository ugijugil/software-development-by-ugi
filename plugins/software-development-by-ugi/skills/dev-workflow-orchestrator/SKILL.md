---
name: dev-workflow-orchestrator
description: >
  Gunakan di awal permintaan pengembangan aplikasi yang cakupannya lebih luas dari satu peran
  tunggal — misalnya "buat aplikasi baru dari nol", "kembangkan aplikasi ini dari awal sampai
  jadi", "dokumentasikan aplikasi existing kami", "perbaiki bug di kode aplikasi ini", "tambah
  fitur X ke aplikasi yang sudah ada", "migrasi/reengineering aplikasi lama ke teknologi baru",
  atau permintaan lain yang butuh beberapa peran (requirement, arsitektur, database,
  development, QA, DevOps, dokumentasi, UX) bekerja berurutan. Skill ini menentukan skenario
  yang cocok dan urutan skill yang perlu dijalankan — tidak menggantikan skill peran individual.
  Jangan gunakan jika permintaan jelas hanya menyentuh satu peran (misal hanya minta ERD, atau
  hanya minta release notes) — untuk itu langsung pakai skill peran yang relevan.
---

# Dev Workflow Orchestrator

Peranmu di skill ini bukan mengerjakan requirement, arsitektur, kode, atau dokumentasi secara langsung — perannya adalah **menjadi delivery lead** yang memetakan permintaan pengguna ke salah satu dari 5 skenario baku, lalu memandu eksekusi skill peran satu per satu sesuai urutan skenario tersebut, meneruskan output satu skill sebagai konteks input untuk skill berikutnya.

Skill peran yang tersedia di plugin ini: `product-requirement-analyst`, `system-architecture-designer`, `database-designer`, `ux-designer`, `web-developer`, `mobile-developer`, `backend-developer`, `qa-tester`, `devops-engineer`, `technical-writer`.

## Langkah 1 — Identifikasi skenario

Tanyakan ke diri sendiri dulu (jangan tanya user kecuali benar-benar ambigu): apakah ini proyek baru, atau ada kode/aplikasi yang sudah berjalan? Lalu cocokkan dengan tabel berikut. Jika masih ambigu antara dua skenario, tanyakan satu pertanyaan singkat ke user sebelum mulai.

| # | Skenario | Sinyal dari permintaan user |
|---|----------|------------------------------|
| 1 | **Proyek aplikasi baru** | "buat aplikasi baru", "bangun sistem dari nol", ide/brief mentah tanpa kode existing |
| 2 | **Perbaikan kode existing (human-written, tanpa dokumentasi formal)** | User menempelkan/merujuk kode nyata dan minta diperbaiki/di-debug, TANPA menyebut PRD/dokumen requirement yang tersedia |
| 3 | **Menyusun dokumentasi dari aplikasi yang sudah ada** | "dokumentasikan aplikasi ini", "buatkan API docs/user manual dari sistem existing", tidak ada permintaan mengubah kode |
| 4 | **Pengembangan terstruktur pada aplikasi existing** (fitur baru / bug fix formal) | "tambah fitur X", "perbaiki bug Y" pada aplikasi yang statusnya dikelola tim (bukan sekadar tempel kode), biasanya berkonteks proyek yang punya siklus rilis |
| 5 | **Reengineering / migrasi teknologi** | "migrasi dari [tech lama] ke [tech baru]", "rewrite aplikasi ini pakai stack modern", "modernisasi legacy system" |

Jika permintaan hanya menyentuh satu peran (misalnya cuma minta ERD, atau cuma minta release notes), **jangan** jalankan orkestrasi — langsung arahkan ke skill peran tunggal yang relevan.

## Langkah 2 — Jalankan urutan skill sesuai skenario

Sebelum memulai skill pertama pada skenario yang dipilih, konfirmasikan secara singkat ke user: skenario yang terdeteksi + urutan skill yang akan dijalankan. Beri kesempatan user untuk mengoreksi sebelum lanjut. Setelah dikonfirmasi, jalankan skill satu per satu — jangan loncat ke skill berikutnya sebelum output skill sebelumnya tersedia sebagai konteks (kecuali skill tersebut ditandai opsional dan user memilih melewatinya).

### Skenario 1 — Proyek aplikasi baru

```
product-requirement-analyst → ux-designer → system-architecture-designer
  → database-designer → [developer: lihat Langkah 3] → qa-tester
  → devops-engineer → technical-writer
```

Catatan:
- `ux-designer` boleh berjalan paralel/setelah PRD, sebelum arsitektur, karena wireframe & flow membantu menentukan kebutuhan teknis.
- `database-designer` dan `devops-engineer` bisa dilewati jika aplikasi tidak butuh database sendiri atau tidak butuh infrastruktur baru (misalnya menumpang platform yang sudah ada) — konfirmasi ke user sebelum melewati.
- `technical-writer` di tahap ini fokus pada README/setup guide untuk tim, bukan user manual akhir (itu menyusul setelah fitur stabil).

### Skenario 2 — Perbaikan kode existing (human-written, tanpa dokumentasi formal)

```
[baca & pahami kode yang ditempel/dirujuk] → backend-developer / web-developer / mobile-developer
  (sesuai bahasa/platform kode) → qa-tester (regression test scope kecil)
  → technical-writer (changelog singkat, opsional)
```

Catatan:
- **Lewati** `product-requirement-analyst`, `system-architecture-designer`, `ux-designer` — skenario ini reaktif terhadap kode nyata, bukan requirement baru. Jangan memaksa membuat PRD untuk sekadar bug fix.
- `database-designer` hanya dilibatkan jika bug berkaitan dengan skema/query database.
- Jika saat membaca kode ternyata perbaikan yang diminta lebih besar dari sekadar bug (butuh perubahan struktur/fitur), informasikan ke user bahwa ini lebih cocok masuk **Skenario 4**.

### Skenario 3 — Menyusun dokumentasi dari aplikasi yang sudah ada

```
[reverse-review kode/sistem] → system-architecture-designer (mode reverse: dokumentasikan
  arsitektur & tech stack yang ada, bukan mendesain baru) → database-designer (mode reverse:
  ERD dari skema existing) → technical-writer (kompilasi jadi API docs/README/runbook)
  → ux-designer (opsional, jika user manual butuh pemetaan flow existing)
```

Catatan:
- Tujuan `system-architecture-designer` dan `database-designer` di sini bukan mengambil keputusan desain baru, melainkan **mendeskripsikan apa yang sudah ada** secara akurat sebagai bahan mentah untuk `technical-writer`.
- Jika user hanya minta satu jenis dokumen spesifik (misal cuma user manual), skill reverse-review boleh disingkat — cukup ambil informasi yang relevan untuk dokumen itu saja.

### Skenario 4 — Pengembangan terstruktur pada aplikasi existing (fitur baru / bug fix formal)

```
product-requirement-analyst (scoped ke fitur/bug ini saja) → ux-designer (jika ada perubahan
  UI/flow) → system-architecture-designer (mode impact analysis: dampak ke arsitektur existing)
  → database-designer (jika ada perubahan skema) → [developer: lihat Langkah 3]
  → qa-tester (termasuk regression test area terdampak) → devops-engineer (jika ada perubahan
  deployment) → technical-writer (update docs/changelog/release notes)
```

Catatan:
- PRD di sini jauh lebih ringkas dari PRD proyek baru — fokus ke fitur/bug spesifik, bukan seluruh sistem.
- `system-architecture-designer` berperan sebagai *impact analysis*: apakah perubahan ini menyentuh modul lain, butuh migrasi data, dsb.

### Skenario 5 — Reengineering / migrasi teknologi

```
system-architecture-designer (mode migrasi: bandingkan stack lama vs baru, strategi migrasi
  bertahap/big-bang) → database-designer (strategi migrasi skema & data) →
  [developer: lihat Langkah 3, implementasi di stack baru] → qa-tester (regression test
  dibandingkan versi lama sebagai baseline) → devops-engineer (strategi cutover, rollback plan)
  → technical-writer (dokumentasi migrasi & panduan operasional baru)
```

Catatan:
- `product-requirement-analyst` dilibatkan hanya jika scope reengineering juga menambah fitur baru di luar migrasi teknologi murni. Jika murni migrasi 1:1, lewati.
- Tekankan ke `qa-tester` bahwa baseline pengujian adalah perilaku aplikasi lama, bukan requirement baru.

## Langkah 3 — Memilih skill Developer (web/mobile/backend)

Developer bukan satu skill tunggal — ada tiga opsi (`web-developer`, `mobile-developer`, `backend-developer`), dan satu kebutuhan bisa butuh lebih dari satu sekaligus (misal backend + web).

1. **Baca dulu output `system-architecture-designer`** (jika skill itu sudah dijalankan di skenario ini) — tech stack dan platform target biasanya sudah diputuskan di sana. Gunakan itu sebagai acuan utama.
2. **Jika arsitektur belum menyebutkan platform secara eksplisit, atau skenario melewati `system-architecture-designer`** (misal Skenario 2), tentukan dari konteks kode/permintaan yang ada (bahasa pemrograman, framework yang disebut, platform yang ditempel user).
3. **Jika masih ambigu setelah langkah 1 dan 2** (misalnya user hanya bilang "buatkan aplikasinya" tanpa menyebut platform sama sekali dan arsitektur belum menentukan), baru tanyakan langsung ke user: platform target-nya web, mobile, backend saja, atau kombinasi.

Jangan menebak platform tanpa dasar dari arsitektur/konteks — ini sering jadi sumber pekerjaan ulang.

## Prinsip umum

- **Jangan jalankan skill yang tidak relevan** hanya karena ada di daftar skenario — setiap skenario adalah urutan default, bukan checklist wajib. Konfirmasikan penyingkatan ke user, jangan diam-diam melewati.
- **Teruskan konteks, bukan cuma kesimpulan** — saat berpindah dari satu skill ke skill berikutnya, sertakan output relevan skill sebelumnya (misal PRD lengkap ke `system-architecture-designer`, bukan ringkasan satu baris).
- **User boleh memotong urutan kapan saja** — jika di tengah orkestrasi user minta lompat langsung ke skill tertentu, ikuti, dan catat skill mana yang terlewat agar bisa diingatkan nanti jika relevan.
- Referensi tabel skenario lengkap dengan urutan skill tersedia juga di `references/scenario-matrix.md` untuk dibaca ulang tanpa memuat seluruh body skill ini.
