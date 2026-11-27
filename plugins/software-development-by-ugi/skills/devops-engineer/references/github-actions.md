# GitHub Actions — Pola & Template

Konvensi skill ini untuk pipeline berbasis GitHub Actions. Baca sebelum menulis workflow.

## Struktur file

```
.github/
└── workflows/
    ├── ci.yml          # per push & PR: build + test + scan (tanpa deploy)
    ├── deploy-staging.yml  # push ke branch main/develop → deploy staging otomatis
    └── deploy-prod.yml     # tag v* → deploy prod (dengan manual approval via environment)
```

Pisahkan CI dari CD ke file berbeda — lebih mudah dibaca, permission bisa dibedakan, dan kegagalan deploy tidak mengaburkan hasil test.

## Pola trigger standar

| Event | Untuk apa |
|---|---|
| `pull_request` ke main/develop | Test wajib lolos sebelum merge (jadikan required check di branch protection) |
| `push` ke develop | Deploy otomatis ke dev/staging |
| `push` tag `v*` | Deploy prod — gate manual approval |
| `workflow_dispatch` | Trigger manual (hotfix, redeploy) — selalu sediakan sebagai jalan keluar |

## Template CI dasar (build + test + scan)

Sesuaikan langkah build/test dengan tech stack dari technical design. Contoh untuk Golang (pola sama untuk Node/PHP — ganti setup & perintah):

```yaml
name: CI
on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [develop]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - name: Build
        run: go build ./...
      - name: Test
        run: go test ./... -race -coverprofile=coverage.out
      # Integrasi automation script qa-tester di sini bila ada:
      # - name: E2E / API test
      #   run: <perintah dari qa-tester>

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Scan dependency & image
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          severity: HIGH,CRITICAL
          exit-code: '1'   # blocking untuk temuan HIGH/CRITICAL
```

## Template build & push image

Tag image dengan SHA + tag semver, **jangan hanya `latest`** — ini prasyarat rollback:

```yaml
      - name: Build & push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ vars.REGISTRY }}/app-name:${{ github.sha }}
            ${{ vars.REGISTRY }}/app-name:${{ github.ref_name }}
```

Untuk registry internal (Harbor/Nexus di lingkungan on-premise), login pakai `docker/login-action` dengan secret `REGISTRY_USER`/`REGISTRY_PASSWORD`, dan pastikan runner bisa menjangkau registry (self-hosted runner biasanya wajib — lihat bagian bawah).

## Environment & manual approval untuk prod

Gunakan GitHub **Environments** (Settings → Environments): buat `staging` dan `production`, aktifkan *required reviewers* di `production`. Di job deploy:

```yaml
jobs:
  deploy-prod:
    runs-on: ubuntu-latest
    environment: production   # pipeline pause menunggu approval reviewer
    steps: ...
```

Secret per environment disimpan di environment tersebut, bukan repo-level — mencegah workflow dev memakai kredensial prod.

## Deploy ke VM (pola paling umum untuk on-premise)

SSH ke server, pull image tag baru, restart compose:

```yaml
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            cd /opt/app-name
            export IMAGE_TAG=${{ github.sha }}
            docker compose pull && docker compose up -d
            docker image prune -f
```

Rollback = jalankan script yang sama dengan `IMAGE_TAG` versi sebelumnya (catat di runbook).

## Self-hosted runner (wajib dipertimbangkan untuk on-premise/BUMN)

Kalau server target tidak bisa diakses dari internet (firewall internal), runner GitHub-hosted tidak bisa SSH masuk. Solusi: pasang **self-hosted runner** di jaringan internal (`runs-on: self-hosted`). Catat di kontrak output: butuh satu VM/container untuk runner, dengan akses ke registry & server target.

## Kontrak yang wajib dilistkan di output

- Daftar secret yang harus diisi user di Settings → Secrets (nama + kegunaan)
- Daftar variable (`vars.*`) seperti REGISTRY
- Branch protection yang disarankan (required check dari job CI)
- Kebutuhan self-hosted runner bila targetnya jaringan internal
