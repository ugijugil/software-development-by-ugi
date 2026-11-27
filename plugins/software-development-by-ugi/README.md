# Software Development by Ugi

Plugin ini membungkus seluruh siklus pengembangan aplikasi — dari penggalian requirement sampai dokumentasi pasca-rilis, termasuk analisis kode eksisting dan reengineering ke teknologi baru — menjadi satu paket skill yang bisa dipakai independen per peran, atau diorkestrasi otomatis sesuai jenis kebutuhan (proyek baru, bug fix, dokumentasi, pengembangan fitur, atau reengineering).

## Overview

Setiap peran dalam tim pengembangan software direpresentasikan sebagai satu skill mandiri: dari requirement analyst sampai DevOps engineer, ditambah dua peran analisis untuk aplikasi eksisting — codebase analyst dan legacy reengineering planner. Skill `dev-workflow-orchestrator` bertindak sebagai delivery lead yang mendeteksi jenis kebutuhan pengguna dan menentukan urutan skill mana yang perlu dijalankan, sehingga pengguna tidak perlu tahu istilah teknis SDLC untuk mendapatkan hasil yang runtut.

## Components (13 skills)

| Skill | Peran |
|---|---|
| `dev-workflow-orchestrator` | Delivery lead — mendeteksi skenario kebutuhan & mengurutkan skill lain |
| `product-requirement-analyst` | Business Analyst + PM — menyusun PRD |
| `ux-designer` | UX Designer — information architecture, user flow, wireframe, event tracking |
| `system-architecture-designer` | System Analyst + Software Architect — tech stack, SRS, technical design, sprint plan |
| `database-designer` | Data modeling, ERD, DDL, indexing strategy |
| `codebase-analyst` | Software archaeologist — memetakan arsitektur as-is, root cause bug, impact analysis, bahan ekstraksi dokumentasi dari kode eksisting |
| `legacy-reengineering` | Arsitek modernisasi — assessment kelayakan, strategi migrasi, feature parity matrix, rencana migrasi data, cutover & rollback |
| `web-developer` | Frontend/web engineer — React, Next.js, Vue, Angular |
| `mobile-developer` | Mobile engineer — Android native, iOS native, Flutter, React Native, KMP |
| `backend-developer` | Backend engineer — Java Spring Boot/Vert.x, Golang, Node.js, PHP |
| `qa-tester` | Test plan, test case, automation script, dokumen UAT |
| `devops-engineer` | CI/CD, containerization, deployment, monitoring |
| `technical-writer` | API docs, user manual, release notes, README/runbook |

## Setup

Tidak ada environment variable atau kredensial yang dibutuhkan — seluruh skill bersifat knowledge-based (tidak bergantung pada MCP server atau integrasi eksternal). Cukup install plugin ini dan skill akan otomatis ter-trigger sesuai konteks percakapan.

## Usage

- **Kebutuhan lintas-peran** (proyek baru, bug fix, dokumentasi aplikasi existing, pengembangan fitur, atau reengineering): cukup jelaskan kebutuhan secara natural, `dev-workflow-orchestrator` akan mendeteksi skenario yang cocok, mengonfirmasi urutan skill ke Anda, lalu menjalankannya satu per satu.
- **Kebutuhan satu peran saja** (misal hanya butuh ERD, atau hanya butuh release notes): sebut kebutuhan itu langsung, skill peran yang relevan akan ter-trigger tanpa melalui orkestrasi.
- **Kerja pada kode eksisting** (bug fix, tambah fitur, dokumentasi as-built, atau reengineering): `codebase-analyst` selalu jadi langkah analisis pertama sebelum skill developer/technical-writer/legacy-reengineering bekerja — beberapa skill lain (`qa-tester`, `technical-writer`, `system-architecture-designer`) sudah punya jalur serah-terima eksplisit untuk menerima outputnya.

Lihat frontmatter tiap `SKILL.md` untuk daftar lengkap frasa pemicu masing-masing skill.

## Catatan Versi

- **0.2.0** — Menambahkan `codebase-analyst` dan `legacy-reengineering`. Skill router alternatif `sdlc-playbook` sengaja belum dimasukkan ke plugin ini untuk saat ini karena perannya tumpang tindih dengan `dev-workflow-orchestrator`; `dev-workflow-orchestrator` tetap menjadi router tunggal di versi ini.

## Customization

Plugin ini tidak menyertakan MCP server atau referensi tool pihak ketiga tertentu, sehingga tidak memerlukan file `CONNECTORS.md` — seluruh skill sudah tool-agnostic dan siap dipakai lintas organisasi tanpa penyesuaian tambahan.
