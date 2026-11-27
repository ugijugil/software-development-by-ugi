# Referensi Lintas Stack: API Design, Security, Deployment

Berlaku untuk semua teknologi. Baca bagian yang relevan dengan tugas.

## Daftar Isi
1. Desain REST API
2. Format Response Standar
3. Autentikasi JWT
4. Password Hashing
5. CORS
6. Rate Limiting
7. Dockerfile per Stack
8. docker-compose untuk Development
9. Structured Logging ke stdout (Grafana-ready)

---

## 1. Desain REST API

**Penamaan resource:** kata benda jamak, kebab-case, tanpa kata kerja.

| Operasi | Method + Path | Status sukses |
|---|---|---|
| List (berpaginasi) | `GET /api/v1/products?page=1&limit=20` | 200 |
| Detail | `GET /api/v1/products/{id}` | 200 (404 jika tidak ada) |
| Buat | `POST /api/v1/products` | 201 + body entity baru |
| Update penuh | `PUT /api/v1/products/{id}` | 200 |
| Update sebagian | `PATCH /api/v1/products/{id}` | 200 |
| Hapus | `DELETE /api/v1/products/{id}` | 204 tanpa body (atau 200 + pesan) |
| Nested resource | `GET /api/v1/products/{id}/reviews` | 200 |
| Aksi non-CRUD | `POST /api/v1/orders/{id}/cancel` | 200 |

Aturan:
- Selalu prefix `/api/v1` — versioning sejak hari pertama, murah sekarang, mahal nanti.
- Filter/sort via query string: `?status=active&sort=-created_at`.
- `PUT` idempoten (kirim ulang = hasil sama); `POST` tidak.

**Status code — pakai yang tepat:**

| Kode | Kapan |
|---|---|
| 400 | Payload tidak valid (format/field salah) |
| 401 | Tidak ada / salah token — belum terautentikasi |
| 403 | Token valid tapi tidak berhak — belum terotorisasi |
| 404 | Resource tidak ditemukan |
| 409 | Konflik (mis. email sudah terdaftar) |
| 422 | Format valid tapi gagal aturan bisnis (opsional; 400 juga diterima) |
| 429 | Kena rate limit |
| 500 | Error tak terduga — JANGAN pernah sengaja mengembalikan ini untuk error yang bisa diantisipasi |

## 2. Format Response Standar

Sukses:
```json
{ "success": true, "data": { "id": 1, "nama": "Produk A" } }
```

Sukses dengan pagination:
```json
{
  "success": true,
  "data": [ ... ],
  "meta": { "page": 1, "limit": 20, "total": 153, "total_pages": 8 }
}
```

Gagal:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [ { "field": "email", "message": "Format email salah" } ]
  }
}
```

Aturan:
- `code` = string stabil untuk logika client (`VALIDATION_ERROR`, `NOT_FOUND`, `UNAUTHORIZED`, `CONFLICT`, `INTERNAL_ERROR`); `message` = untuk manusia.
- `details` hanya untuk error validasi.
- Response 500 memakai `message` generik ("Terjadi kesalahan internal") — detail asli hanya ke log.

## 3. Autentikasi JWT

Alur standar:
1. `POST /api/v1/auth/login` → verifikasi kredensial → keluarkan **access token** (umur pendek, 15-60 menit) dan **refresh token** (umur panjang, 7-30 hari).
2. Client kirim `Authorization: Bearer <access_token>` di tiap request.
3. Middleware auth memverifikasi signature + expiry, lalu menaruh identitas user di context request.
4. `POST /api/v1/auth/refresh` menukar refresh token dengan access token baru.

Isi payload (claims) minimum:
```json
{ "sub": "123", "role": "admin", "iat": 1700000000, "exp": 1700003600 }
```

Aturan keamanan:
- Secret JWT dari env, minimal 32 karakter acak. HS256 cukup untuk service tunggal; RS256 jika token diverifikasi banyak service.
- JANGAN menaruh data sensitif di payload — JWT hanya di-encode base64, bukan dienkripsi.
- Refresh token disimpan server-side (DB/Redis) agar bisa dicabut saat logout.
- Verifikasi WAJIB memakai fungsi verify dari library (yang mengecek signature + exp), bukan sekadar decode.

## 4. Password Hashing

| Stack | Library | Contoh |
|---|---|---|
| Spring Boot | `spring-security-crypto` | `new BCryptPasswordEncoder().encode(raw)` / `.matches(raw, hash)` |
| Vert.x / Java | `at.favre.lib:bcrypt` | `BCrypt.withDefaults().hashToString(12, raw.toCharArray())` |
| Go | `golang.org/x/crypto/bcrypt` | `bcrypt.GenerateFromPassword([]byte(raw), 12)` |
| Node.js | `bcryptjs` (tanpa native build) | `await bcrypt.hash(raw, 12)` / `bcrypt.compare(raw, hash)` |
| PHP | bawaan | `password_hash($raw, PASSWORD_BCRYPT)` / `password_verify()` |

Cost factor 10-12. Jangan pernah membandingkan hash dengan `==` — selalu fungsi compare/verify dari library (constant-time).

## 5. CORS

- Development: izinkan origin frontend lokal (mis. `http://localhost:5173`).
- Produksi: whitelist origin eksplisit dari env — JANGAN `*` jika API memakai credentials/cookie.
- Header yang perlu diizinkan minimal: `Content-Type, Authorization`.

## 6. Rate Limiting

Minimal untuk endpoint auth (login/register) agar tahan brute force: 5-10 request/menit per IP.

| Stack | Cara tercepat |
|---|---|
| Spring Boot | `bucket4j` + filter, atau di gateway/nginx |
| Vert.x | Handler kustom dengan `LocalMap` + timestamp, atau di gateway |
| Go | `golang.org/x/time/rate` per IP di middleware |
| Node.js | `express-rate-limit` |
| PHP (Laravel) | bawaan: `Route::middleware('throttle:10,1')` |

Catatan: limiter in-memory hanya akurat untuk 1 instance; multi-instance → Redis-backed atau di gateway.

## 7. Dockerfile per Stack

Selalu multi-stage (image akhir kecil, tanpa toolchain build) dan jalankan sebagai non-root.

**Go:**
```dockerfile
FROM golang:1.22-alpine AS build
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /server ./cmd/api

FROM alpine:3.19
RUN adduser -D appuser
USER appuser
COPY --from=build /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

**Node.js:**
```dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY . .
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

**Java (Spring Boot / Vert.x, hasil build = fat jar):**
```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN ./mvnw -q -DskipTests package

FROM eclipse-temurin:21-jre
RUN useradd -m appuser
USER appuser
COPY --from=build /app/target/*.jar /app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

**PHP (Laravel, produksi sederhana):**
```dockerfile
FROM composer:2 AS deps
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --optimize-autoloader --no-scripts

FROM php:8.3-fpm-alpine
RUN docker-php-ext-install pdo_mysql pdo_pgsql
WORKDIR /var/www/html
COPY --from=deps /app/vendor ./vendor
COPY . .
RUN chown -R www-data:www-data storage bootstrap/cache
USER www-data
EXPOSE 9000
CMD ["php-fpm"]
```
(PHP-FPM butuh nginx di depannya — sertakan di docker-compose bila pengguna deploy dengan Docker.)

## 8. docker-compose untuk Development

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app_dev_password
      POSTGRES_DB: appdb
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10
volumes:
  pgdata:
```

`depends_on` + healthcheck penting — tanpa itu API start sebelum DB siap dan crash saat boot.

## 9. Structured Logging ke stdout (Grafana-ready)

Log SELALU ke **stdout/stderr**, JANGAN ke file. Di produksi log dikumpulkan agent (Grafana Alloy/Promtail → Loki, atau Fluent Bit) yang membaca output container — menulis ke file memutus pipeline itu. Format: **JSON satu baris per event** (produksi); format pretty/berwarna hanya untuk development.

### Field wajib

| Field | Isi | Sumber |
|---|---|---|
| `timestamp` | ISO 8601 dengan timezone (`2026-07-15T10:30:00.123+07:00`) atau epoch ms | Library logging |
| `level` | `debug` / `info` / `warn` / `error` | Library logging |
| `message` | Deskripsi event, mis. `request completed` | Kode |
| `request_id` | ID unik per request (UUID v4) | Middleware (lihat bawah) |
| `app_version` | Versi aplikasi yang sedang berjalan | Env `APP_VERSION` (diinjeksi saat build/deploy) |
| `user_agent` | Header `User-Agent` request | Request header |
| `method`, `path` | HTTP method + path | Request |
| `status` | HTTP status code response | Response |
| `duration_ms` | Lama pemrosesan request (ms) | Middleware |
| `error.code`, `error.message` | HANYA saat error — sama dengan `error.code` di response body | Error handler |

Field opsional yang berguna: `user_id` (jika ter-autentikasi), `ip`, `service` (nama service, penting saat banyak service masuk satu Loki). JANGAN log: password, token/JWT, isi header `Authorization`, payload berisi PII.

### Pola middleware request-id

Satu middleware paling awal di chain:
1. Baca header `X-Request-ID` dari request masuk; jika kosong → generate UUID v4.
2. Simpan ke context request agar semua log dalam request itu memakainya.
3. Set `X-Request-ID` di response header (client bisa melaporkan ID saat komplain).
4. Sertakan `request_id` juga di body response error (`error.request_id`) agar mudah dicari di Grafana.

Dengan meneruskan `X-Request-ID` antar service, satu transaksi bisa ditelusuri lintas service di Loki: `{app="nama-app"} | json | request_id="..."`.

### app_version

Jangan hardcode. Baca dari env `APP_VERSION` (default `"dev"`), diisi CI/CD saat build:
```dockerfile
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
```
Build: `docker build --build-arg APP_VERSION=$(git describe --tags --always) .`

### Contoh output (produksi)

```json
{"timestamp":"2026-07-15T10:30:00.123+07:00","level":"info","message":"request completed","service":"order-api","app_version":"1.4.2","request_id":"7f9c2a1e-...","method":"POST","path":"/api/v1/orders","status":201,"duration_ms":42,"user_agent":"okhttp/4.12.0","user_id":"u-118"}
{"timestamp":"2026-07-15T10:30:05.400+07:00","level":"error","message":"request failed","service":"order-api","app_version":"1.4.2","request_id":"b3d1c0aa-...","method":"GET","path":"/api/v1/orders/999","status":404,"duration_ms":8,"user_agent":"PostmanRuntime/7.39","error":{"code":"NOT_FOUND","message":"Order tidak ditemukan"}}
```

### Library per stack

| Stack | Library | Catatan kunci |
|---|---|---|
| Node.js | **pino** (+ `pino-http`) | JSON default; `genReqId` untuk request-id; field global via `base: { service, app_version }`. `pino-pretty` HANYA dev |
| Golang | **log/slog** (stdlib) | `slog.NewJSONHandler(os.Stdout, ...)`; request-id via `context` + `logger.With("request_id", id)` |
| Spring Boot | Logback + **logstash-logback-encoder** | Request-id ke **MDC** di filter → otomatis masuk semua log; `LogstashEncoder` untuk JSON |
| Vert.x | SLF4J + Logback (encoder sama Spring) | Simpan request-id di `RoutingContext`; JANGAN `printStackTrace()` |
| Laravel | Monolog channel `stderr` + `JsonFormatter` | `LOG_CHANNEL=stderr` di produksi; request-id via middleware + `Log::withContext()` |

Grafana/Loki mem-parse JSON otomatis (`| json`) — konsistensi nama field lintas service lebih penting daripada pilihan library.
