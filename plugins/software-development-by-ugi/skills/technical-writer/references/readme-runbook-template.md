# Template: README & Runbook Operasional

Audiens: **developer baru yang onboarding** (README) dan **tim ops** (runbook). Gaya bahasa: teknis-praktis, kalimat imperatif, setiap instruksi harus langsung bisa dieksekusi. Ukuran keberhasilan: developer baru bisa menjalankan project di mesinnya sendiri tanpa bertanya ke siapa pun; tim ops bisa menangani insiden umum jam 2 pagi hanya dengan runbook.

Aturan inti:

- **Perintah harus copy-paste-able.** Tulis perintah lengkap dalam code block, bukan deskripsi ("jalankan `docker compose up -d`", bukan "nyalakan container-nya").
- **Setiap langkah setup diikuti cara memverifikasi keberhasilannya** ("lalu buka `http://localhost:8080/healthz` — harus mengembalikan `{"status":"ok"}`").
- Prasyarat ditulis eksplisit dengan versi ("Go ≥ 1.22, Docker ≥ 24"), jangan diasumsikan.
- Nilai rahasia tidak pernah ditulis di dokumen — rujuk ke lokasi penyimpanannya ("minta akses vault ke tim infra", "salin dari `.env.example`").

## Struktur README

```markdown
# [Nama Service/Project]

[1–2 kalimat: service ini apa dan perannya dalam sistem.]

## Arsitektur Singkat
   - Diagram sederhana / deskripsi: service ini bicara dengan apa
     saja (DB, message broker, service lain)
   - Rujukan ke dokumen arsitektur lengkap jika ada

## Prasyarat
   - Bahasa/runtime + versi, tools (Docker, make), akses yang
     dibutuhkan (repo, registry, VPN)

## Menjalankan Secara Lokal
   1. Clone & masuk direktori
   2. Salin konfigurasi: `cp .env.example .env` (+ variabel apa
      saja yang wajib diisi dan dari mana nilainya)
   3. Jalankan dependency: `docker compose up -d`
   4. Jalankan service + cara verifikasi (health check)

## Menjalankan Test
   - Perintah unit test / integration test

## Struktur Direktori (ringkas)
   - Hanya folder yang perlu diketahui pendatang baru

## Deployment
   - Ringkasan alur deploy (branch → CI → environment)
   - Rujuk deployment plan / runbook untuk detail

## Kontak
   - Tim pemilik service + channel komunikasi
```

README bukan tempat menyalin seluruh technical design — cukup ringkasan + rujukan. Kalau README lebih panjang dari ~150 baris, pindahkan detail ke `docs/` dan tautkan.

## Struktur Runbook

Runbook berorientasi **situasi**, bukan fitur. Satu entri = satu skenario operasional dengan pola tetap: **Gejala → Diagnosis → Tindakan → Verifikasi → Eskalasi**.

````markdown
# Runbook — [Nama Service]

## Informasi Umum
   - Environment & URL (prod/staging), lokasi dashboard monitoring,
     lokasi log, kontak eskalasi (tim + jam operasional)

## Prosedur Rutin
### Deploy versi baru
   [langkah + perintah + cara verifikasi + cara rollback]
### Restart service
### Backup & restore database

## Penanganan Insiden

### Service tidak merespons / health check gagal

**Gejala:** Alert "healthz timeout" atau pengguna melaporkan
aplikasi tidak bisa diakses.

**Diagnosis:**
1. Cek status pod/container:
   ```bash
   kubectl get pods -n pln-daily
   ```
2. Cek log 100 baris terakhir:
   ```bash
   kubectl logs deploy/auth-service -n pln-daily --tail=100
   ```

**Tindakan:**
- Jika pod `CrashLoopBackOff` karena koneksi DB → cek status
  PostgreSQL & PGBouncer (lihat bagian "Database tidak bisa
  diakses" di bawah).
- Jika memory limit terlampaui → restart deployment:
  ```bash
  kubectl rollout restart deploy/auth-service -n pln-daily
  ```

**Verifikasi:** `curl https://.../healthz` mengembalikan
`{"status":"ok"}` dan alert berhenti dalam 5 menit.

**Eskalasi:** Jika belum pulih dalam 15 menit → hubungi
[tim/orang] via [channel].
````

Skenario minimum yang layak ada di runbook (sesuaikan dengan deployment plan dari `devops-engineer`): service down, database tidak bisa diakses, antrean message broker menumpuk, disk/storage penuh, rollback deploy yang gagal, dan sertifikat/kredensial kedaluwarsa.

## Contoh Before/After — kalibrasi gaya

**Before (deskriptif, tidak eksekutabel — salah untuk runbook):**
> Apabila terjadi kendala pada layanan, tim operasional diharapkan melakukan pengecekan terhadap kondisi sistem dan melakukan langkah pemulihan yang diperlukan sesuai prosedur yang berlaku.

**After (benar):**
> **Gejala:** Alert "healthz timeout" dari monitoring.
> **Diagnosis:** Jalankan `kubectl get pods -n pln-daily` — cari pod berstatus selain `Running`.
> **Tindakan:** Restart deployment: `kubectl rollout restart deploy/auth-service -n pln-daily`.
> **Verifikasi:** Health check kembali `{"status":"ok"}` dalam 5 menit; jika tidak, eskalasi ke tim infra via [channel].

Perbedaannya: yang benar memberi perintah persis, kriteria verifikasi terukur, dan batas waktu eskalasi — bisa dieksekusi orang yang baru pertama kali memegang sistem ini.

## Output

Markdown — `README.md` di root repo, runbook di `docs/runbook.md` atau wiki ops sesuai konvensi tim. Docx hanya jika user eksplisit minta (misal organisasi mensyaratkan dokumen formal).
