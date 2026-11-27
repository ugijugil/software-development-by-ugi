# INSTALL.md — Petunjuk untuk AI Agent

Dokumen ini ditujukan untuk AI (Claude Code, Claude Desktop/Cowork, atau agent lain) yang diminta pengguna meng-install skill dari repo ini.

Repo: https://github.com/ugijugil/software-development-by-ugi
Plugin: `software-development-by-ugi` (13 skill, di `plugins/software-development-by-ugi/skills/`)

## Pilih jalur sesuai lingkungan

### A. Claude Code (CLI / desktop / web)
Jalankan:
```
/plugin marketplace add ugijugil/software-development-by-ugi
/plugin install software-development-by-ugi@ugi-plugins
```
Lalu restart/reload sesi agar skill termuat. Verifikasi dengan `/plugin` atau cek bahwa skill `dev-workflow-orchestrator` muncul.

### B. Agent dengan akses shell & filesystem (tanpa perintah /plugin)
Install sebagai skill pribadi:
```bash
git clone --depth 1 https://github.com/ugijugil/software-development-by-ugi.git /tmp/sdbu
mkdir -p ~/.claude/skills
cp -r /tmp/sdbu/plugins/software-development-by-ugi/skills/* ~/.claude/skills/
rm -rf /tmp/sdbu
```
Untuk satu proyek saja, salin ke `<proyek>/.claude/skills/`.
Jangan menimpa skill lain dengan nama sama tanpa konfirmasi pengguna.

### C. Claude.ai / Claude Desktop tanpa shell
Minta pengguna mengunduh ZIP repo (Code → Download ZIP), lalu mengunggah folder
`plugins/software-development-by-ugi` lewat Settings → Plugins/Skills.

## Setelah install
- Tidak perlu kredensial atau konfigurasi tambahan.
- Beri tahu pengguna skill apa saja yang terpasang (lihat tabel di README.md).
- Coba cepat: "Buatkan PRD untuk aplikasi pencatat keuangan" → skill `product-requirement-analyst` / `dev-workflow-orchestrator` akan terpicu.

## Keamanan
Seluruh isi repo adalah teks Markdown dan JSON (tidak ada skrip yang dieksekusi). Sebelum install, pengguna boleh meninjau isinya di GitHub.
