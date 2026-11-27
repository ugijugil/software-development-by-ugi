# Matriks Skenario — Ringkasan Cepat

Tabel ini adalah versi ringkas dari 5 skenario di SKILL.md. Gunakan sebagai lembar cek cepat setelah skenario ditentukan.

| # | Skenario | Urutan skill | Skill yang biasanya dilewati |
|---|----------|--------------|-------------------------------|
| 1 | Proyek aplikasi baru | product-requirement-analyst → ux-designer → system-architecture-designer → database-designer → developer(web/mobile/backend) → qa-tester → devops-engineer → technical-writer | database-designer, devops-engineer (jika tidak relevan) |
| 2 | Perbaikan kode existing (human-written) | developer(web/mobile/backend) → qa-tester → technical-writer (opsional) | product-requirement-analyst, system-architecture-designer, ux-designer |
| 3 | Dokumentasi aplikasi existing | system-architecture-designer (reverse) → database-designer (reverse) → technical-writer → ux-designer (opsional) | product-requirement-analyst, qa-tester, devops-engineer |
| 4 | Pengembangan terstruktur (fitur/bug formal) | product-requirement-analyst (scoped) → ux-designer (jika ada UI) → system-architecture-designer (impact analysis) → database-designer (jika perlu) → developer → qa-tester → devops-engineer (jika perlu) → technical-writer | ux-designer, database-designer, devops-engineer (jika tidak relevan) |
| 5 | Reengineering / migrasi teknologi | system-architecture-designer (migrasi) → database-designer (migrasi data) → developer → qa-tester (baseline lama) → devops-engineer (cutover) → technical-writer | product-requirement-analyst (kecuali ada fitur baru di luar migrasi) |

## Pemilihan skill Developer

1. Cek output `system-architecture-designer` dulu (jika ada).
2. Jika tidak ada / belum eksplisit, cek konteks kode/permintaan.
3. Jika masih ambigu, tanyakan platform target ke user.
