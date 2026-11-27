# Prinsip Heuristik UX — Referensi Tetap

Referensi ini dipakai untuk dua hal:
1. **Saat merancang** (tahap IA, flow, wireframe) — sebagai rambu supaya rancangan tidak melanggar prinsip dasar
2. **Saat usability check** (tahap 6) — sebagai kerangka evaluasi terstruktur

## Nielsen's 10 Usability Heuristics

### 1. Visibility of System Status
Sistem harus selalu memberi tahu user apa yang sedang terjadi, lewat feedback yang tepat waktu.

Terapkan di wireframe: loading state, progress indicator untuk flow multi-step (misal "Langkah 2 dari 4"), konfirmasi setelah aksi (toast/snackbar setelah submit), status upload/proses.

Tanda pelanggaran: user submit form dan tidak ada feedback apa pun; proses lama tanpa indikator.

### 2. Match Between System and the Real World
Gunakan bahasa dan konsep yang familiar bagi user, bukan istilah internal sistem.

Terapkan: label tombol/menu pakai istilah yang user pahami ("Bayar Tagihan", bukan "Eksekusi Transaksi"); urutan informasi mengikuti alur mental user, bukan struktur database.

Tanda pelanggaran: error message berisi kode teknis ("Error 500: null pointer"), istilah internal perusahaan bocor ke UI.

### 3. User Control and Freedom
User butuh "pintu darurat" — undo, batal, kembali — tanpa harus melalui proses panjang.

Terapkan di flow: setiap step multi-step flow harus punya jalur kembali; aksi destruktif (hapus, batalkan pesanan) butuh konfirmasi DAN kalau memungkinkan bisa di-undo; tombol batal selalu tersedia di form panjang.

Tanda pelanggaran: user terjebak di flow tanpa bisa kembali; hapus permanen tanpa konfirmasi.

### 4. Consistency and Standards
Ikuti konvensi platform dan konsisten di dalam produk sendiri.

Terapkan: posisi elemen konsisten antar layar (CTA utama selalu di posisi sama); istilah sama untuk konsep sama di seluruh app; ikuti konvensi platform (back gesture di Android, swipe back di iOS, breadcrumb di web).

Tanda pelanggaran: tombol "Simpan" kadang di kanan atas, kadang di bawah; satu konsep disebut "Order" di layar A dan "Pesanan" di layar B.

### 5. Error Prevention
Lebih baik mencegah error daripada menampilkan pesan error yang bagus.

Terapkan di wireframe & flow: validasi inline saat user mengetik (bukan hanya saat submit); disable tombol submit sampai field wajib terisi; format input dibantu (date picker, bukan ketik manual); konfirmasi sebelum aksi berisiko.

Tanda pelanggaran: user baru tahu formatnya salah setelah submit seluruh form panjang.

### 6. Recognition Rather Than Recall
Minimalkan beban ingatan user — buat opsi, aksi, dan informasi terlihat.

Terapkan: tampilkan riwayat/pilihan terakhir; autocomplete; jangan minta user mengingat info dari layar sebelumnya (bawa konteksnya, misal tampilkan ringkasan pesanan di layar pembayaran).

Tanda pelanggaran: user harus hafal kode/ID dari layar sebelumnya untuk diinput di layar berikutnya.

### 7. Flexibility and Efficiency of Use
Sediakan shortcut untuk user berpengalaman tanpa membingungkan pemula.

Terapkan: quick action untuk aksi frekuensi tinggi (misal "Beli lagi" dari riwayat), default value cerdas, pencarian selain navigasi menu.

Catatan: untuk fitur internal enterprise, heuristik ini sering jadi pembeda produktivitas — perhatikan aksi yang dilakukan berulang oleh user harian.

### 8. Aesthetic and Minimalist Design
Setiap elemen ekstra bersaing dengan elemen yang relevan. (Dalam konteks skill ini: minimalis secara *struktur*, bukan urusan visual styling.)

Terapkan di wireframe: satu layar satu tujuan utama; CTA utama hanya satu per layar; informasi sekunder bisa di-collapse/dipindah ke layar detail.

Tanda pelanggaran: layar dengan 3+ CTA setara; form yang menanyakan data yang tidak dipakai.

### 9. Help Users Recognize, Diagnose, and Recover from Errors
Pesan error harus dalam bahasa manusia, menjelaskan masalahnya, dan menawarkan solusi.

Terapkan di flow (error state): setiap error state di user flow harus punya (a) pesan yang jelas, (b) penyebab dalam bahasa awam, (c) aksi pemulihan (coba lagi / kembali / hubungi bantuan).

Format pesan error yang baik: `[Apa yang terjadi] + [Kenapa/konteks singkat] + [Apa yang bisa dilakukan]`
Contoh: "Pembayaran belum berhasil. Koneksi ke bank terputus. Coba lagi atau pilih metode pembayaran lain."

### 10. Help and Documentation
Idealnya sistem bisa dipakai tanpa dokumentasi, tapi bantuan harus mudah ditemukan saat dibutuhkan.

Terapkan: tooltip/helper text di field yang ambigu; empty state yang mengedukasi ("Belum ada tagihan. Tagihan bulan ini terbit tanggal 1."); link bantuan kontekstual di titik yang sering membingungkan.

## Checklist Usability Review Cepat

Saat melakukan tahap 6 (usability check), jalankan checklist ini terhadap rancangan:

| # | Pertanyaan | Heuristik |
|---|---|---|
| 1 | Apakah setiap aksi user mendapat feedback? | H1 |
| 2 | Apakah semua label dipahami user awam (bukan istilah internal)? | H2 |
| 3 | Apakah user bisa kembali/batal di setiap step? | H3 |
| 4 | Apakah posisi & istilah elemen konsisten antar layar? | H4 |
| 5 | Apakah error dicegah sebelum terjadi (validasi inline, picker)? | H5 |
| 6 | Apakah user tidak perlu mengingat info antar layar? | H6 |
| 7 | Apakah ada shortcut untuk aksi berulang? | H7 |
| 8 | Apakah tiap layar punya satu tujuan & satu CTA utama? | H8 |
| 9 | Apakah setiap error state punya pesan jelas + jalur pemulihan? | H9 |
| 10 | Apakah empty state & helper text tersedia di titik membingungkan? | H10 |

Format output usability check:

```
## Usability Check — [Nama Fitur]

### Temuan
| Layar/Flow | Heuristik | Temuan | Severity | Rekomendasi |
|---|---|---|---|---|
| Form Pembayaran | H5 | Validasi hanya saat submit | Medium | Tambah validasi inline per field |

Severity: High (memblokir user mencapai tujuan) / Medium (menghambat, ada workaround) / Low (kosmetik struktural)

### Ringkasan
[2-3 kalimat: rancangan secara umum, area terkuat, area yang paling perlu perbaikan]
```

Jangan paksakan temuan di semua 10 heuristik — laporkan hanya yang relevan. Kalau rancangan sudah baik di suatu aspek, boleh disebut singkat sebagai kekuatan.
