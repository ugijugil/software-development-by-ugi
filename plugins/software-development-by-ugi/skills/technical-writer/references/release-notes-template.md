# Template: Release Notes / Changelog

Audiens: **stakeholder & end user.** Gaya bahasa: ringkas, berorientasi **manfaat** — bukan detail implementasi. Pembaca ingin tahu "apa yang berubah untuk saya", bukan "apa yang dikerjakan tim".

Aturan inti:

- Satu entri = satu kalimat (maksimal dua). Jika butuh paragraf, itu materi user manual, bukan release notes.
- Tulis dari sudut pandang pengguna/manfaat: "Persetujuan SPPD kini bisa dilakukan dari notifikasi" — bukan "Refactor approval service untuk mendukung deep-link notification".
- Kelompokkan per kategori dengan urutan tetap: **Fitur Baru → Penyempurnaan → Perbaikan Bug**. Kategori kosong tidak perlu ditampilkan.
- Bug fix tidak perlu menjelaskan akar masalah teknis — cukup gejala yang dulu dialami pengguna dan bahwa kini sudah beres.

## Struktur per Rilis

```markdown
# Release Notes — [Nama Aplikasi]

## Versi 2.4.0 — 15 Juli 2026

### 🆕 Fitur Baru
- Persetujuan SPPD kini bisa dilakukan langsung dari notifikasi,
  tanpa perlu membuka aplikasi terlebih dahulu.
- Tersedia riwayat perjalanan dinas 12 bulan terakhir di menu
  **SPPD → Riwayat**.

### ✨ Penyempurnaan
- Waktu muat halaman daftar pengajuan kini lebih cepat, terutama
  untuk unit dengan jumlah pegawai besar.

### 🐛 Perbaikan Bug
- Memperbaiki masalah tanggal kembali yang tidak tersimpan saat
  pengajuan diedit sebelum disetujui.
- Memperbaiki notifikasi ganda yang diterima sebagian atasan.

### ⚠️ Perlu Diperhatikan (opsional)
- [Perubahan yang butuh tindakan pengguna: login ulang, update
  aplikasi minimal versi X, fitur lama yang dihapus]
```

Rilis terbaru selalu di atas. Sertakan tanggal rilis. Emoji pada heading kategori opsional — ikuti konvensi organisasi user; kalau ragu, tanpa emoji untuk dokumen formal BUMN/korporat.

## Menerjemahkan sumber teknis → entri release notes

Sumber biasanya berupa daftar task/bug report (misal hasil `qa-tester`) yang berbahasa teknis. Tugas skill ini menerjemahkannya:

| Sumber (teknis) | Entri release notes (benar) |
|---|---|
| "Fix race condition di approval worker yang menyebabkan duplicate push notification" | "Memperbaiki notifikasi ganda yang diterima sebagian atasan." |
| "Implementasi endpoint GET /sppd/history dengan pagination" | "Tersedia riwayat perjalanan dinas di menu **SPPD → Riwayat**." |
| "Migrasi query list pengajuan ke materialized view" | "Waktu muat halaman daftar pengajuan kini lebih cepat." |
| "Upgrade dependency X 1.2 → 1.4" | (Tidak masuk release notes — tidak ada dampak yang dirasakan pengguna. Kecuali stakeholder minta changelog teknis terpisah.) |

Perubahan internal tanpa dampak pengguna (refactor, upgrade dependency, perbaikan CI) **tidak dimasukkan** — kecuali user secara eksplisit minta changelog teknis untuk developer, yang formatnya boleh memakai istilah teknis dan merujuk nomor task.

## Untuk rilis rutin (sprint-based)

Jika aplikasi rilis rutin, sarankan release notes jadi bagian proses tiap sprint — bukan dibuat sekali di akhir proyek. Praktisnya:

1. Buat satu file `CHANGELOG.md` kumulatif (rilis terbaru di atas) yang di-update tiap rilis.
2. Setiap entri baru bisa diturunkan langsung dari daftar task selesai + bug fix sprint itu.
3. Versi ringkas (3–5 bullet terpenting) bisa dipetik dari changelog untuk email/pengumuman ke pengguna.

## Output

Default Markdown (`CHANGELOG.md` atau `RELEASE-NOTES.md`). Docx ringkas HANYA jika user eksplisit minta (misal untuk dilampirkan ke email/memo stakeholder).
