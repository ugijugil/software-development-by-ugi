# Docker & docker-compose — Pola & Template

Standar containerization skill ini. Berlaku untuk local dev, dan untuk staging/prod berbasis VM (jalur deployment paling umum di on-premise).

## Prinsip Dockerfile

1. **Multi-stage build selalu** — stage build terpisah dari runtime image. Hasil: image kecil, tanpa toolchain compiler di prod.
2. **Non-root user** di runtime stage — kebutuhan dasar keamanan, sering jadi temuan audit di lingkungan enterprise.
3. **Pin versi base image** (`golang:1.22-alpine`, bukan `golang:latest`) — build harus reproducible.
4. **`.dockerignore` wajib** — minimal: `.git`, `node_modules`/`vendor`, file env lokal, folder build output.
5. **HEALTHCHECK** didefinisikan — dipakai compose & orchestrator untuk tahu container benar-benar sehat, bukan sekadar hidup.

## Template per bahasa

**Golang** (relevan untuk stack re-engineering PLN Daily):

```dockerfile
FROM golang:1.22-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /app ./cmd/server

FROM alpine:3.20
RUN adduser -D -u 10001 appuser && apk add --no-cache ca-certificates tzdata wget
USER appuser
COPY --from=build /app /app
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:8080/healthz || exit 1
ENTRYPOINT ["/app"]
```

**Node.js**: stage build (`npm ci && npm run build`) → runtime `node:20-alpine` dengan hanya `dist/` + production deps (`npm ci --omit=dev`).

**PHP (legacy/monolith)**: base `php:8.x-fpm-alpine` + Nginx sebagai container terpisah di compose (jangan gabung dalam satu image); `composer install --no-dev` di stage build.

Untuk microservice: satu Dockerfile per service, struktur sama, hanya path entrypoint yang beda — jangan satu image raksasa berisi semua service.

## docker-compose — dua peran

**Local dev** (`docker-compose.yml`): app + dependency (DB, RabbitMQ, Redis) dengan port ter-expose dan volume mount untuk hot-reload bila stack mendukung.

**Staging/prod di VM** (`docker-compose.prod.yml`): image dari registry (bukan build lokal), env dari file `.env` di server, restart policy, resource limit.

```yaml
# docker-compose.prod.yml (pola)
services:
  app:
    image: ${REGISTRY}/app-name:${IMAGE_TAG}   # tag di-inject pipeline — kunci rollback
    env_file: .env
    restart: unless-stopped
    ports: ["8080:8080"]
    depends_on:
      db:
        condition: service_healthy
    deploy:
      resources:
        limits: { memory: 512M }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  db:
    image: postgres:16-alpine
    env_file: .env
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER"]
      interval: 10s
      retries: 5

volumes:
  pgdata:
```

Poin penting yang sering terlewat:
- **`IMAGE_TAG` sebagai variable** — deploy = ganti tag + `up -d`; rollback = tag lama + `up -d`. Ini alasan `latest` dilarang sebagai satu-satunya tag.
- **Logging rotation** (`max-size`/`max-file`) — tanpa ini disk VM penuh oleh log dalam hitungan minggu, penyebab insiden paling membosankan sedunia.
- **Volume bernama untuk data DB** — data selamat saat container di-recreate.
- Secret production di file `.env` di server dengan permission 600, **tidak pernah di-commit** — untuk kebutuhan lebih ketat, pertimbangkan Docker secrets atau vault internal.

## Deploy & rollback di VM (isi runbook)

```bash
# Deploy versi baru
cd /opt/app-name
export IMAGE_TAG=<sha-atau-versi-baru>
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
docker image prune -f

# Rollback
export IMAGE_TAG=<tag-versi-sebelumnya>   # catat tag terakhir yang sehat setiap deploy!
docker compose -f docker-compose.prod.yml up -d

# Cek kesehatan
docker compose ps
docker compose logs --tail=100 app
```

Runbook wajib menyertakan: di mana melihat daftar tag yang tersedia (registry UI / `docker images`), dan kebiasaan mencatat tag sehat terakhir (file `LAST_GOOD_TAG` sederhana di server sudah cukup).
