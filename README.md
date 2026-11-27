# Ugi Plugins

Marketplace plugin Claude berisi **Software Development by Ugi** — 13 skill yang mencakup seluruh siklus pengembangan aplikasi (requirement → UX → arsitektur → database → coding web/mobile/backend → QA → DevOps → dokumentasi), plus analisis codebase eksisting dan reengineering.

Skill berbahasa Indonesia dan bisa dipakai mandiri per peran, atau diorkestrasi oleh `dev-workflow-orchestrator`.

## Isi (13 skill)

| Skill | Fungsi |
|---|---|
| `dev-workflow-orchestrator` | Menentukan skenario & urutan skill untuk kebutuhan lintas peran |
| `product-requirement-analyst` | Menyusun PRD |
| `ux-designer` | Information architecture, user flow, wireframe, event tracking |
| `system-architecture-designer` | Tech stack, SRS, technical design, sprint plan |
| `database-designer` | ERD, DDL, indexing (PostgreSQL, MySQL, SQL Server, MongoDB, BigQuery) |
| `codebase-analyst` | Peta arsitektur, root cause bug, impact analysis kode eksisting |
| `legacy-reengineering` | Strategi migrasi & modernisasi aplikasi lama |
| `web-developer` | React, Next.js, Vue, Angular |
| `mobile-developer` | Android, iOS, Flutter, React Native, KMP |
| `backend-developer` | Spring Boot, Vert.x, Go, Node.js, PHP |
| `qa-tester` | Test plan, test case, automation, UAT |
| `devops-engineer` | CI/CD, Docker, Kubernetes, monitoring |
| `technical-writer` | API docs, user manual, release notes, README/runbook |

## Cara install

### Cara 1 — Minta AI kamu yang install (paling mudah)

Salin prompt ini ke Claude (atau AI agent lain):

> Tolong install skill dari repo https://github.com/ugijugil/software-development-by-ugi. Ikuti petunjuk di file INSTALL.md pada repo tersebut.

Petunjuk lengkap untuk AI ada di [INSTALL.md](INSTALL.md).

### Cara 2 — Claude Code (manual)

```
/plugin marketplace add ugijugil/software-development-by-ugi
/plugin install software-development-by-ugi@ugi-plugins
```

### Cara 3 — Claude.ai / Claude Desktop (Cowork)

Unduh repo sebagai ZIP, lalu upload folder `plugins/software-development-by-ugi` sebagai plugin (atau upload tiap folder di `plugins/software-development-by-ugi/skills/<nama-skill>` sebagai skill).

## Struktur repo

```
.claude-plugin/marketplace.json          # definisi marketplace
plugins/software-development-by-ugi/
  .claude-plugin/plugin.json
  README.md
  skills/<nama-skill>/SKILL.md (+ references/)
INSTALL.md                               # petunjuk install untuk AI
```

## Catatan

Skill bersifat knowledge-based: tidak butuh kredensial, MCP server, atau environment variable. Beberapa contoh di template (misalnya nama kantor/namespace) hanyalah ilustrasi.
