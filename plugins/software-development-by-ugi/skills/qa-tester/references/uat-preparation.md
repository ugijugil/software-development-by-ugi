# Artifak 4 — Dokumen Persiapan UAT (User Acceptance Testing)

Baca file ini sepenuhnya sebelum menyusun Artifak 4.

## Prasyarat: Layer 2 harus tersedia

Artifak ini **bersumber dari Layer 2 (User Journey Test Case) di Artifak 1**. Sebelum menyusun:

1. **Artifak 1 sudah ada di sesi ini/sebelumnya?** → pakai Layer 2-nya langsung.
2. **User punya dokumen Artifak 1 lama?** → minta di-upload.
3. **Belum ada sama sekali?** → buatkan dulu Layer 2 sebagai basis. Boleh sebagai proses internal (tidak harus meng-expose Artifak 1 penuh ke user), tapi Layer 2-nya harus benar-benar disusun — jangan lompat langsung menulis skenario UAT dari PRD mentah, karena akan kehilangan struktur step dan cakupan negative scenario.

## Prinsip: Terjemahan, Bukan Duplikasi

Artifak 4 bukan salinan Layer 2 dengan judul berbeda. Tiga hal berubah:

| Aspek | Layer 2 (Artifak 1) | UAT (Artifak 4) |
|-------|---------------------|-----------------|
| Audiens | Tim QA / developer | Business user / stakeholder |
| Bahasa | Teknis (komponen, endpoint, status code) | Bisnis/awam — nol jargon teknis |
| Tujuan | Validasi teknis sesuai spesifikasi | Sign-off formal kelayakan rilis dari sisi bisnis |

**Aturan bahasa keras:** tanpa istilah "komponen", "endpoint", "API", "HTTP status code", "payload", "response", "validasi backend", dan sejenisnya. Business user harus bisa mengikuti dokumen ini tanpa bertanya ke tim IT.

**Contoh terjemahan:**

| Layer 2 (teknis) | UAT (bahasa bisnis) |
|-------------------|---------------------|
| "Submit form, expected 400 + error field `category`" | "Coba kirim pengaduan tanpa memilih jenis gangguan — sistem harus menolak dan memberi tahu dengan jelas bahwa jenis gangguan wajib dipilih" |
| "Token expired → 401, redirect ke /login" | "Biarkan aplikasi terbuka lebih dari [X] jam tanpa aktivitas, lalu coba lakukan aksi — sistem meminta masuk ulang demi keamanan" |
| "Status tiket berubah via PATCH /tickets/:id" | "Petugas menandai pengaduan selesai — status di layar pelanggan ikut berubah" |

Negative scenario **tetap wajib disertakan**, dibingkai dari sudut pandang bisnis: fokus pada "sistem harus menolak dengan pesan jelas saat [kondisi bisnis]", bukan detail validasi teknis. Contoh: "sistem harus menolak dengan pesan jelas saat saldo tidak cukup".

## Struktur Dokumen

### A. UAT Overview

- **Tujuan UAT** — verifikasi dari sisi bisnis bahwa aplikasi layak rilis; keputusan akhir ada di business user, bukan tim teknis.
- **Daftar UAT participant** — nama, jabatan, area bisnis yang diwakili (perwakilan business user/stakeholder). Sediakan tabel kosong kalau daftar belum ada.
- **Jadwal pelaksanaan** — tanggal/sesi UAT, durasi per sesi.
- **Environment** — staging/UAT env yang dipakai, cara akses (URL, akun uji per role — tanpa menuliskan password di dokumen), plus catatan bahwa data di environment ini bukan data production.

### B. UAT Scenario (diturunkan & disederhanakan dari Layer 2)

Tiap skenario dibuka dengan format narasi user story:

> **"Sebagai [role], saya ingin [aksi] agar [tujuan tercapai]."**

Lalu tabel skenario dengan kolom:

| Kolom | Isi |
|-------|-----|
| No. Skenario | UAT-001, UAT-002, … |
| Deskripsi | Bahasa awam, satu-dua kalimat |
| Langkah Pengujian | Langkah bernomor yang mudah diikuti non-teknis — sebut apa yang diklik/diisi dengan istilah yang terlihat di layar |
| Expected Result | Hasil yang diharapkan dari sisi bisnis |
| Actual Result | (kosong — diisi peserta) |
| Status | Accepted / Rejected |
| Catatan/Feedback | (kosong — diisi peserta) |

**Contoh skenario positive:**

> **UAT-001 — Sebagai pelanggan, saya ingin mengajukan pengaduan gangguan agar keluhan saya tercatat dan ditindaklanjuti.**
>
> | Langkah | Expected Result |
> |---------|-----------------|
> | 1. Masuk ke aplikasi dengan akun pelanggan uji | Halaman utama pelanggan terbuka |
> | 2. Tekan tombol "Buat Pengaduan" | Formulir pengaduan muncul |
> | 3. Pilih jenis gangguan, tulis keterangan, lampirkan foto, tekan "Kirim" | Muncul nomor tiket dan pemberitahuan pengaduan berhasil dikirim |
> | 4. Buka menu "Pengaduan Saya" | Pengaduan tadi tampil dengan status "Baru" |

**Contoh skenario negative (tetap bahasa bisnis):**

> **UAT-002 — Sebagai pelanggan, saya ingin sistem mencegah pengaduan yang tidak lengkap agar petugas tidak menerima laporan yang tidak bisa diproses.**
>
> | Langkah | Expected Result |
> |---------|-----------------|
> | 1. Buka formulir pengaduan | Formulir muncul |
> | 2. Tekan "Kirim" tanpa mengisi apa pun | Sistem menolak dan menandai bagian yang wajib diisi dengan pesan jelas; pengaduan tidak terkirim |

Urutkan skenario mengikuti alur bisnis natural (dari journey paling awal), dan pertahankan jejak asal: simpan pemetaan internal `UAT-001 ← UI-FLOW-001` (boleh sebagai lampiran kecil di akhir dokumen untuk kebutuhan QA, atau minimal dicatat di sesi kerja) supaya feedback UAT bisa ditelusuri balik ke test case teknis.

### C. UAT Sign-off Sheet

Bagian penutup untuk persetujuan formal:

**Ringkasan hasil:**

| Total skenario | Accepted | Rejected | Catatan |
|----------------|----------|----------|---------|

**Kondisi go/no-go dari sisi bisnis** (terpisah dari kesimpulan teknis QA di Artifak 1) — contoh yang bisa disesuaikan:

- **GO** — seluruh skenario alur bisnis utama Accepted; skenario Rejected (jika ada) disepakati bukan penghalang rilis dan dijadwalkan perbaikannya.
- **NO-GO** — ada skenario alur bisnis utama yang Rejected tanpa kesepakatan penanganan.

**Tabel approval:**

| Nama | Jabatan | Mewakili | Keputusan (Go/No-Go) | Tanda Tangan | Tanggal |
|------|---------|----------|----------------------|--------------|---------|

Tutup dengan catatan bahwa sign-off ini adalah persetujuan kelayakan rilis **dari sisi bisnis**; kesimpulan teknis (hasil eksekusi test case, bug tersisa) tetap merujuk ke dokumen Artifak 1.
