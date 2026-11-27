# Referensi: Development Plan & Sprint Breakdown (Bab 7)

Tujuan bab ini: technical design berubah jadi daftar kerja yang **siap ditempel ke Jira/Trello** dan urutan sprint yang menghormati dependency antar tim. Ini bab yang paling langsung dikonsumsi tim — kualitasnya diukur dari "bisakah dev mulai kerja besok pagi dari dokumen ini".

## Langkah penyusunan

1. **Pecah per epic** — satu epic ≈ satu modul/fitur besar dari Bab 6, atau satu pekerjaan fondasi (setup infra, CI/CD, auth).
2. **Pecah epic jadi task per tim** — backend / mobile / web / infra. Hanya tim yang relevan; aplikasi web-only tidak punya kolom mobile.
3. **Petakan dependency** — tandai task yang memblokir task lain, terutama lintas tim.
4. **Susun sprint** berdasarkan dependency, bukan berdasarkan urutan bab dokumen.
5. **Estimasi** — opsional; tanyakan preferensi user (story point / man-days / tanpa estimasi) sebelum mencantumkan angka.

## Aturan urutan sprint (dependency-driven)

Pola umum yang hampir selalu berlaku:

```
Sprint 0/1: Fondasi
  - Setup repo, CI/CD, environment (dev/staging)
  - Skeleton service + skema DB awal
  - Auth (login, token, RBAC dasar)  ← hampir semua fitur bergantung sini
  - Kontrak API awal (mock/stub) agar tim mobile/web bisa mulai paralel

Sprint 2..n: Fitur inti (urut prioritas Must dari SRS)
  - Backend selesaikan API fitur X di sprint N
    → mobile/web integrasi fitur X di sprint N atau N+1
  - Jangan jadwalkan integrasi mobile SEBELUM API-nya ada;
    jika ingin paralel penuh, sediakan mock server dari kontrak API

Sprint akhir: Hardening
  - Load test terhadap NFR (rujuk NFR-xx), security review,
    UAT, dokumentasi deployment, migrasi data (jika re-engineering)
```

Prinsip: **kontrak API dulu, implementasi belakangan.** Menyepakati kontrak di awal adalah cara termurah membuat tiga tim bekerja paralel.

## Format task (Jira/Trello-style)

Setiap task ditulis dengan format berikut agar bisa langsung disalin ke tools tracking:

```
[BE-012] Implementasi endpoint approval cuti multi-level

Epic     : Manajemen Cuti
Tim      : Backend
Deskripsi: Endpoint POST /api/v1/leave/{id}/approve dengan validasi
           rantai approval sesuai level jabatan (rujuk FR-07, Bab 6.3).
Acceptance criteria:
  - Approval oleh user di luar rantai ditolak (403)
  - Status & riwayat approval tercatat di audit log
  - Notifikasi terkirim ke pemohon dan approver berikutnya
Dependency: BE-003 (RBAC), BE-008 (skema tabel cuti)
Estimasi  : 5 SP (jika user memilih pakai estimasi)
```

Konvensi ID: prefix per tim (BE-/MOB-/WEB-/INF-) + nomor urut. Acceptance criteria harus bisa diuji QA — turunkan dari kriteria verifikasi FR di Bab 3, jangan mengarang kriteria baru yang bertentangan.

## Format ringkasan sprint

Sajikan juga tabel ringkas untuk stakeholder:

| Sprint | Fokus | Backend | Mobile | Web | Milestone |
|---|---|---|---|---|---|
| 1 | Fondasi | Auth, skeleton, kontrak API | Setup project, design system | Setup project | Login end-to-end |
| 2 | Absensi | API clock-in/out, geofence | Layar clock-in + integrasi | Rekap kehadiran | Demo absensi |
| ... | | | | | |

## Estimasi effort (jika diminta)

- **Story point**: skala Fibonacci (1,2,3,5,8,13). Task > 13 SP → pecah lagi.
- **Man-days**: hanya jika user memintanya untuk keperluan proposal/anggaran; beri disclaimer bahwa angka adalah estimasi kasar level desain, bukan komitmen kontrak.
- Cantumkan asumsi estimasi (komposisi tim, tingkat senior/junior) — estimasi tanpa asumsi menyesatkan.

## Bab 8 — Risiko Teknis & Mitigasi

Tutup dokumen dengan tabel risiko. Fokus ke risiko **teknis dan delivery** (risiko bisnis adalah domain PRD):

| ID | Risiko | Dampak | Kemungkinan | Mitigasi |
|---|---|---|---|---|
| R-01 | API HRIS existing tidak stabil/terdokumentasi | Integrasi molor | Tinggi | Spike test integrasi di Sprint 1; siapkan fallback sync file |
| R-02 | Tim belum berpengalaman Golang | Velocity awal rendah | Sedang | Pairing + code review ketat 2 sprint pertama; mulai dari service non-kritis |
| R-03 | Lonjakan beban clock-in serentak jam masuk | Downtime jam sibuk | Sedang | Load test skenario puncak sebelum go-live (rujuk NFR-02); autoscaling HPA |

Ambil risiko dari keputusan nyata di bab-bab sebelumnya (stack baru → risiko learning curve; integrasi eksternal → risiko ketergantungan; migrasi data → risiko konsistensi). Jangan menulis risiko generik copy-paste yang tidak terhubung dengan proyeknya.
