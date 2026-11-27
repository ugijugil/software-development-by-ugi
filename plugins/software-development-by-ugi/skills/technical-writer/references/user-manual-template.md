# Template: User Manual / Panduan Pengguna

Audiens: **end user aplikasi — bukan developer.** Gaya bahasa: awam total. Asumsikan pembaca tidak tahu (dan tidak perlu tahu) istilah teknis apa pun. Ukuran keberhasilan dokumen ini: pengguna paling gaptek di organisasi bisa menyelesaikan tugasnya hanya dengan mengikuti langkah-langkah tertulis.

Aturan bahasa yang tidak boleh dilanggar:

- **Nol jargon teknis.** Tidak ada "endpoint", "login credential", "submit form", "sinkronisasi database". Ganti: "masuk ke aplikasi", "isi formulir lalu tekan Ajukan", "data tersimpan otomatis".
- **Kalimat pendek, satu instruksi per langkah.** Jangan gabungkan tiga aksi dalam satu kalimat.
- **Sebut elemen layar persis seperti yang dilihat pengguna** — nama tombol/menu ditulis **tebal** sesuai label di aplikasi ("ketuk tombol **Ajukan SPPD**", bukan "lakukan pengajuan").
- Sapaan konsisten: **"Anda"** untuk konteks korporat.

## Struktur Dokumen

```
# Panduan Pengguna — [Nama Aplikasi]
Versi dokumen & tanggal

## 1. Tentang Aplikasi Ini
   - 2–3 kalimat: aplikasi ini untuk apa, siapa yang memakainya
## 2. Memulai
   - Cara mengakses (unduh aplikasi / buka alamat web)
   - Cara masuk (login) — termasuk lupa kata sandi
   - Pengenalan layar utama (deskripsi menu-menu utama)
## 3. [Fitur A] — satu bab per fitur/tugas utama
## 4. [Fitur B]
   ...
## N. Pertanyaan yang Sering Diajukan (FAQ)
## N+1. Butuh Bantuan?
   - Kontak helpdesk/admin
```

Urutkan bab fitur mengikuti **urutan pemakaian nyata** (dari user journey di PRD/wireframe), bukan urutan menu teknis.

## Format per Fitur

````markdown
## 3. Mengajukan Perjalanan Dinas (SPPD)

Gunakan fitur ini saat Anda akan melakukan perjalanan dinas dan
membutuhkan persetujuan atasan.

**Langkah-langkah:**

1. Dari layar utama, ketuk menu **SPPD**.

   [Screenshot: layar utama dengan menu SPPD ditandai]

2. Ketuk tombol **Ajukan SPPD** di pojok kanan bawah.
3. Isi formulir:
   - **Tujuan** — kota atau kantor yang akan dikunjungi
   - **Tanggal Berangkat** dan **Tanggal Kembali**
   - **Transportasi** — pilih dari daftar yang tersedia
4. Ketuk **Kirim**.
5. Aplikasi menampilkan pesan "Pengajuan berhasil dikirim".
   Pengajuan Anda kini menunggu persetujuan atasan.

**Yang terjadi selanjutnya:** Atasan Anda akan menerima
pemberitahuan. Anda bisa memantau statusnya di menu
**SPPD → Riwayat Pengajuan**.

> ⚠️ **Perhatian:** Tanggal berangkat tidak boleh tanggal yang
> sudah lewat. Jika tombol **Kirim** tidak bisa ditekan, periksa
> kembali apakah semua kolom sudah terisi.
````

Elemen wajib per fitur: kalimat pembuka "kapan fitur ini dipakai", langkah bernomor, apa yang dilihat pengguna setelah berhasil, dan (jika relevan) apa yang terjadi selanjutnya + peringatan untuk kesalahan umum.

## Screenshot Placeholder

Jangan mengarang tampilan yang tidak diketahui. Gunakan placeholder deskriptif yang memudahkan tim menyisipkan gambar asli nanti:

```
[Screenshot: halaman Pengajuan SPPD — formulir dengan kolom
Tujuan, Tanggal Berangkat, Tanggal Kembali, Transportasi;
tombol Kirim di bagian bawah]
```

Deskripsi placeholder harus cukup spesifik sehingga orang yang mengambil screenshot tahu persis layar mana yang dimaksud.

## FAQ

Sumber pertanyaan FAQ: kesalahan umum dari hasil QA, pertanyaan yang muncul di user journey PRD, dan langkah yang punya prasyarat tersembunyi. Format tanya-jawab singkat:

```
**T: Kenapa pengajuan saya belum disetujui?**
J: Persetujuan dilakukan oleh atasan Anda. Jika lebih dari 2 hari
kerja belum ada perubahan status, hubungi atasan Anda langsung
atau helpdesk di [kontak].
```

## Contoh Before/After — kalibrasi gaya

**Before (terlalu teknis — salah untuk user manual):**
> Setelah user melakukan submit form pengajuan, sistem akan melakukan validasi input dan mengirim request ke approval service. Jika response sukses, status record berubah menjadi MENUNGGU_PERSETUJUAN dan notifikasi di-trigger ke approver.

**After (benar):**
> Setelah Anda menekan tombol **Kirim**, aplikasi memeriksa kelengkapan isian Anda. Jika sudah lengkap, pengajuan terkirim dan atasan Anda menerima pemberitahuan untuk menyetujuinya. Status pengajuan Anda akan tampil sebagai "Menunggu Persetujuan".

Perbedaannya: sudut pandang "Anda" (bukan "sistem"), tanpa istilah teknis, dan menyebut apa yang benar-benar dilihat pengguna di layar.

## Output

Default **Markdown (.md)**: heading rapi, daftar isi berbasis heading untuk manual > 3 fitur, callout peringatan pakai formatting (bukan emoji berlebihan). Konversi ke .docx via skill docx HANYA jika user eksplisit minta (untuk dibagikan/dicetak ke audiens non-teknis).
