# Node.js

Target: **Node.js 20 LTS+, ES Modules** (`"type": "module"` di package.json). Pilihan framework:

| Sinyal | Framework |
|---|---|
| Default / tidak disebut / API umum | **Express 4** (paling banyak dipahami) |
| Performa jadi fokus, JSON schema validation | **Fastify** |
| Aplikasi besar terstruktur, tim suka Angular-style/TypeScript penuh | **NestJS** (ikuti CLI & konvensinya) |

Bagian di bawah memakai Express; prinsipnya sama untuk yang lain. Node.js = single-threaded event loop — aturan yang sama dengan Vert.x berlaku: **jangan blokir event loop** (hindari fungsi `*Sync` di jalur request, hindari loop CPU berat — gunakan `worker_threads` bila perlu).

## Daftar Isi
1. Setup & Struktur Proyek
2. Pattern App + Router + Handler
3. Validasi (zod)
4. Service & Repository (pg)
5. Error Handling Terpusat
6. Auth JWT
7. Konfigurasi & Graceful Shutdown
8. Testing Minimal
9. Tabel Gotcha

## 1. Setup & Struktur Proyek

Dependensi inti: `express@^4`, `pg@^8`, `zod@^3`, `dotenv@^16`; auth: `jsonwebtoken@^9`, `bcryptjs@^2`; dev: `nodemon`. Sertakan versi di package.json.

```
myapp/
├── package.json
├── .env.example
└── src/
    ├── server.js            # entry: baca config, start, graceful shutdown
    ├── app.js               # susun express app (agar bisa di-test tanpa listen)
    ├── db.js                # pool pg
    ├── routes/product.routes.js
    ├── handlers/product.handler.js
    ├── services/product.service.js
    ├── repositories/product.repository.js
    └── middleware/
        ├── error.middleware.js
        └── auth.middleware.js
```

## 2. Pattern App + Router + Handler

```javascript
// src/app.js
import express from 'express';
import productRoutes from './routes/product.routes.js';
import { errorHandler, notFoundHandler } from './middleware/error.middleware.js';

export function createApp() {
  const app = express();
  app.disable('x-powered-by');
  app.use(express.json({ limit: '1mb' }));

  app.get('/health', (req, res) => res.json({ status: 'UP' }));
  app.use('/api/v1/products', productRoutes);

  app.use(notFoundHandler);
  app.use(errorHandler); // WAJIB paling akhir
  return app;
}
```

```javascript
// src/handlers/product.handler.js
import * as service from '../services/product.service.js';
import { productSchema } from '../schemas/product.schema.js';
import { AppError } from '../middleware/error.middleware.js';

// Express 4 TIDAK menangkap async error otomatis — bungkus semua handler:
const asyncH = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

export const list = asyncH(async (req, res) => {
  const page = Math.max(parseInt(req.query.page ?? '1', 10), 1);
  const limit = Math.min(Math.max(parseInt(req.query.limit ?? '20', 10), 1), 100);
  const { items, total } = await service.findAll(page, limit);
  res.json({ success: true, data: items,
    meta: { page, limit, total, total_pages: Math.ceil(total / limit) } });
});

export const create = asyncH(async (req, res) => {
  const parsed = productSchema.safeParse(req.body);
  if (!parsed.success) {
    throw new AppError(400, 'VALIDATION_ERROR', 'Data tidak valid',
      parsed.error.issues.map(i => ({ field: i.path.join('.'), message: i.message })));
  }
  const product = await service.create(parsed.data);
  res.status(201).json({ success: true, data: product });
});
```

## 3. Validasi (zod)

```javascript
// src/schemas/product.schema.js
import { z } from 'zod';

export const productSchema = z.object({
  nama: z.string().trim().min(1, 'Nama wajib diisi').max(200),
  harga: z.number().positive('Harga harus positif'),
});
```

zod sekaligus menjadi dokumentasi bentuk data. Jangan validasi manual dengan rangkaian `if` untuk payload > 3 field.

## 4. Service & Repository (pg)

```javascript
// src/db.js
import pg from 'pg';
export const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 10 });
```

```javascript
// src/repositories/product.repository.js — parameter $1, $2, ...
import { pool } from '../db.js';

export async function findAll(limit, offset) {
  const { rows } = await pool.query(
    'SELECT id, nama, harga, created_at FROM products ORDER BY id LIMIT $1 OFFSET $2',
    [limit, offset]);
  return rows;
}

export async function count() {
  const { rows } = await pool.query('SELECT COUNT(*)::int AS total FROM products');
  return rows[0].total;
}

export async function insert({ nama, harga }) {
  const { rows } = await pool.query(
    'INSERT INTO products (nama, harga) VALUES ($1, $2) RETURNING id, nama, harga, created_at',
    [nama, harga]);
  return rows[0];
}
```

Transaksi:
```javascript
const client = await pool.connect();
try {
  await client.query('BEGIN');
  // ...beberapa query dengan client.query...
  await client.query('COMMIT');
} catch (e) {
  await client.query('ROLLBACK');
  throw e;
} finally {
  client.release(); // WAJIB — tanpa ini pool habis
}
```

## 5. Error Handling Terpusat

```javascript
// src/middleware/error.middleware.js
export class AppError extends Error {
  constructor(status, code, message, details) {
    super(message);
    this.status = status; this.code = code; this.details = details;
  }
}

export function notFoundHandler(req, res) {
  res.status(404).json({ success: false,
    error: { code: 'NOT_FOUND', message: 'Endpoint tidak ditemukan' } });
}

export function errorHandler(err, req, res, next) { // 4 argumen = error middleware
  if (err instanceof AppError) {
    return res.status(err.status).json({ success: false,
      error: { code: err.code, message: err.message, ...(err.details && { details: err.details }) } });
  }
  console.error(err); // detail hanya ke log
  res.status(500).json({ success: false,
    error: { code: 'INTERNAL_ERROR', message: 'Terjadi kesalahan internal' } });
}
```

Service melempar `AppError` untuk kondisi bisnis (404, 409): `throw new AppError(404, 'NOT_FOUND', 'Produk tidak ditemukan')`.

## 6. Auth JWT

```javascript
// src/middleware/auth.middleware.js
import jwt from 'jsonwebtoken';
import { AppError } from './error.middleware.js';

export function requireAuth(req, res, next) {
  const header = req.headers.authorization ?? '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return next(new AppError(401, 'UNAUTHORIZED', 'Token tidak ada'));
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET); // verify, BUKAN decode
    next();
  } catch {
    next(new AppError(401, 'UNAUTHORIZED', 'Token tidak valid atau kedaluwarsa'));
  }
}
```

Login: `jwt.sign({ sub: user.id, role: user.role }, process.env.JWT_SECRET, { expiresIn: '1h' })`. Password: `bcryptjs` (lihat `cross-cutting.md`).

## 7. Konfigurasi & Graceful Shutdown

```javascript
// src/server.js
import 'dotenv/config';
import { createApp } from './app.js';
import { pool } from './db.js';

const port = process.env.PORT ?? 3000;
const server = createApp().listen(port, () => console.log(`API di :${port}`));

for (const sig of ['SIGINT', 'SIGTERM']) {
  process.on(sig, () => {
    server.close(async () => { await pool.end(); process.exit(0); });
  });
}
```

`.env.example` selalu disertakan: `PORT=`, `DATABASE_URL=`, `JWT_SECRET=`.

## 8. Testing Minimal

Node 20 punya test runner bawaan (`node --test`) — cukup tanpa jest untuk proyek kecil. Untuk HTTP, tambah `supertest`:

```javascript
import test from 'node:test';
import assert from 'node:assert';
import request from 'supertest';
import { createApp } from '../src/app.js';

test('POST /products tanpa nama → 400', async () => {
  const res = await request(createApp())
    .post('/api/v1/products').send({ nama: '', harga: 100 });
  assert.equal(res.status, 400);
  assert.equal(res.body.error.code, 'VALIDATION_ERROR');
});
```

## 9. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Async error tanpa wrapper di Express 4 | Request menggantung / proses crash `UnhandledPromiseRejection` | Bungkus handler dengan `asyncH` (atau Express 5 / `express-async-errors`) |
| Error middleware bukan 4 argumen | Handler error dilewati Express | Tanda tangan wajib `(err, req, res, next)` |
| `jwt.decode()` dipakai untuk auth | Token palsu diterima | Selalu `jwt.verify()` |
| Fungsi `*Sync` di jalur request | Event loop macet, semua request lambat | Versi async (`fs.promises`, dsb.) |
| `client.release()` lupa setelah transaksi | Pool habis, request menggantung | `finally { client.release() }` |
| Query dengan template literal `` `...${x}` `` | SQL injection | Parameter `$1` + array values |
| Secret di kode / .env ikut di-commit | Kebocoran kredensial | `.env` masuk `.gitignore`, sertakan `.env.example` |
| CommonJS/ESM campur | `require is not defined` / `Cannot use import` | Konsisten ESM (`"type": "module"`) |
