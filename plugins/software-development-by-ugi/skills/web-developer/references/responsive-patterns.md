# Responsive Patterns — Pola Detail per Kasus

Pelengkap bagian Responsive-First di SKILL.md. Baca file ini saat implementasi menyentuh kasus di bawah — ini kasus-kasus di mana "sekadar Tailwind prefix" tidak cukup dan butuh keputusan pola.

## 1. Tabel / data lebar di layar kecil

Tabel backoffice (umum di aplikasi internal) adalah titik gagal responsive paling sering. Pilih strategi berdasarkan cara data dipakai:

| Situasi | Strategi | Implementasi |
|---|---|---|
| Data dibaca sekilas di mobile (daftar absensi, status approval) | **Card view di mobile, tabel di desktop** | Dua render: `<div class="md:hidden">` daftar card, `<table class="hidden md:table">`. Card menampilkan 3–4 field terpenting + detail via expand/link. |
| Semua kolom memang harus terlihat (laporan, audit) | **Scroll horizontal dengan indikator** | Wrapper `overflow-x-auto`, kolom pertama sticky (`sticky left-0 bg-white`), beri isyarat visual bisa discroll (shadow/gradient tepi). |
| Banyak kolom tapi hanya sebagian penting di mobile | **Kolom prioritized** | Sembunyikan kolom sekunder: `hidden lg:table-cell`. Pastikan aksi (tombol edit/detail) tetap terlihat di semua ukuran. |

Jangan default ke `overflow-x-auto` polos tanpa memikirkan mana dari tiga pola di atas yang cocok — itu jalan pintas yang sering menghasilkan UX buruk di handphone.

## 2. Navigasi

- **Pola baku**: hamburger + drawer/sheet di mobile (`md:hidden` untuk tombol), navbar/sidebar penuh di desktop (`hidden md:flex` / `hidden lg:block`).
- Drawer mobile: overlay yang bisa ditutup dengan tap di luar & tombol close; kunci scroll body saat terbuka; tutup otomatis saat route berubah.
- Sidebar dashboard: `lg:` ke atas sidebar tetap; di bawahnya jadi drawer. Untuk backoffice yang jarang diakses mobile, minimal pastikan drawer berfungsi — jangan biarkan navigasi hilang total di layar kecil.
- Tap target di menu mobile: tinggi item minimal 44px (`min-h-11` / `py-3`).

## 3. Form

- Field satu kolom di mobile, boleh multi-kolom di desktop: `grid gap-4 md:grid-cols-2`.
- Label di atas field (bukan di samping) sebagai default — bertahan di semua ukuran layar.
- Input `font-size` minimal 16px di mobile (`text-base`) — di bawah itu iOS Safari auto-zoom saat fokus.
- Tombol submit full-width di mobile (`w-full sm:w-auto`), area aksi sticky bottom untuk form panjang bila perlu.

## 4. Grid konten & card

- Pola dasar: `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4` — jumlah kolom naik bertahap.
- Alternatif tanpa breakpoint eksplisit (bagus untuk card seragam): `grid-cols-[repeat(auto-fill,minmax(280px,1fr))]`.
- Jangan set tinggi card fixed dalam px — biarkan konten menentukan, samakan dengan `h-full` di dalam grid bila perlu kesejajaran.

## 5. Tipografi & spacing

- Scale bertahap, bukan fixed: heading `text-xl md:text-2xl lg:text-3xl`; container `px-4 md:px-6 lg:px-8`.
- Lebar baca konten teks panjang: batasi `max-w-prose` / `max-w-3xl` di desktop — full-width paragraf di monitor lebar melelahkan dibaca.
- Untuk scale yang sangat halus, `clamp()` boleh dipakai (`text-[clamp(1.25rem,2.5vw,2rem)]`) — tapi jangan berlebihan; scale Tailwind bertahap biasanya cukup.

## 6. Gambar & media

- Selalu: `max-w-full h-auto` (atau `w-full object-cover` dengan aspect ratio: `aspect-video`, `aspect-square`).
- `loading="lazy"` untuk gambar di bawah lipatan; JANGAN lazy load gambar hero/LCP.
- Next.js: `next/image` dengan `sizes` yang mencerminkan layout tiap breakpoint (lihat `nextjs.md`).

## 7. Modal & dialog

- Desktop: dialog di tengah dengan max-width (`max-w-lg`). Mobile: full-screen atau bottom sheet (`inset-x-0 bottom-0 rounded-t-2xl`) — dialog kecil melayang di layar 375px menyulitkan interaksi.
- Konten modal panjang: area konten scrollable, header & tombol aksi tetap terlihat.

## 8. Cara memverifikasi (self-check 375px)

Saat menjalankan self-check wajib dari SKILL.md, periksa secara mental (atau nyata bila environment memungkinkan render):

1. Ada elemen dengan width fixed > 340px? → hampir pasti overflow di 375px.
2. Ada teks/angka panjang tanpa `truncate` / `break-words` di container sempit?
3. Dua elemen `flex` sebaris yang totalnya tidak muat? → butuh `flex-wrap` atau `flex-col` di mobile.
4. Tabel tanpa salah satu dari tiga strategi di bagian 1?
5. Elemen interaktif lebih kecil dari 44×44px?

Kalau salah satu "ya" — perbaiki sebelum menyerahkan kode, dan sebutkan di ringkasan output bagaimana tampilan berubah di tiap breakpoint agar user mudah memverifikasi dengan resize browser.
