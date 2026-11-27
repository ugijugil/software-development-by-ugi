# Artifak 3 — Dokumen Script Automation Testing

Baca file ini sepenuhnya sebelum menyusun Artifak 3.

## Prinsip Dasar

1. **Framework mengikuti tech stack yang SUDAH ditentukan** oleh `system-architecture-designer` / `web-developer` / `backend-developer`. Jangan memilihkan framework baru kalau tim sudah punya standar. Kalau informasi stack tidak ada di dokumen input → **tanya user dulu**.
2. **Tidak semua test case manual perlu diotomasi.** Pilih test case Layer 1 (component-level) prioritas tinggi yang **repetitif dan regression-critical** — yang akan dijalankan berulang setiap rilis. Journey Layer 2 boleh diotomasi kalau flow-nya stabil, tapi component-level dulu prioritasnya.
3. **Skill TIDAK menjalankan script ini.** Hanya menyusun kode + instruksi; eksekusi di sisi tim/CI-CD. Nyatakan ini di README output.

## Pemilihan Framework

| Target | Framework | Kapan dipakai |
|--------|-----------|---------------|
| Web UI | Playwright | Default modern, multi-browser, auto-wait bagus |
| Web UI | Cypress | Kalau tim sudah pakai Cypress |
| API | Postman/Newman | Tim yang kerja dengan collection Postman, eksekusi CLI via Newman |
| API | Jest + Supertest | Backend Node.js — konsisten dengan stack `backend-developer` |

Ikuti apa yang dipakai tim. Kalau backend bukan Node.js dan tim tidak punya preferensi, Postman/Newman adalah pilihan paling netral untuk API — konfirmasi dulu.

## Isi Output (folder `[nama-aplikasi]-automation-scripts/`)

```
[nama-aplikasi]-automation-scripts/
├── README.md              ← instruksi menjalankan (wajib)
├── playwright.config.ts   ← config environment (contoh untuk Playwright)
├── .env.example           ← variabel environment (BASE_URL, kredensial test)
├── pages/                 ← Page Object Model (khusus web UI)
│   ├── login.page.ts
│   └── dashboard.page.ts
└── tests/
    ├── ui/
    │   └── login.spec.ts
    └── api/
        └── tickets.spec.ts
```

### 1. Pemetaan test case → script

Awali README dengan tabel pemetaan supaya traceability terjaga:

| Test ID (Artifak 1) | File script | Alasan diotomasi |
|---------------------|-------------|------------------|
| UI-COMP-001, UI-COMP-002 | tests/ui/login.spec.ts | Auth = regression-critical setiap rilis |
| API-COMP-001..003 | tests/api/tickets.spec.ts | Endpoint inti, dipanggil banyak fitur |

### 2. Page Object Model (khusus web UI)

Pisahkan selector & aksi halaman dari logika test — supaya saat UI berubah, perbaikan cukup di satu tempat.

**Contoh `pages/login.page.ts` (Playwright):**

```typescript
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Masuk' });
    this.errorMessage = page.getByTestId('login-error');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

**Contoh `tests/ui/login.spec.ts`:**

```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';

// Mengotomasi: UI-COMP-001, UI-COMP-002 (ref Artifak 1)
test.describe('Form Login', () => {
  test('UI-COMP-001: login kredensial valid → dashboard', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.TEST_EMAIL!, process.env.TEST_PASSWORD!);
    await expect(page).toHaveURL(/\/dashboard/);
    await expect(page.getByTestId('user-name')).toBeVisible();
  });

  test('UI-COMP-002: password salah → pesan error, tetap di login', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.TEST_EMAIL!, 'password-salah');
    await expect(loginPage.errorMessage).toContainText('Email atau password salah');
    await expect(page).toHaveURL(/\/login/);
  });
});
```

Konvensi: nama test menyebut Test ID dari Artifak 1, selector prioritas `getByRole`/`getByLabel`/`getByTestId` (hindari selector CSS rapuh), kredensial lewat environment variable — jangan hardcode.

### 3. Contoh API test (Jest + Supertest)

```typescript
import request from 'supertest';

const BASE_URL = process.env.BASE_URL!;

// Mengotomasi: API-COMP-001..003 (ref Artifak 1)
describe('POST /api/v1/tickets', () => {
  it('API-COMP-001: payload valid → 201 + ticket_id', async () => {
    const res = await request(BASE_URL)
      .post('/api/v1/tickets')
      .set('Authorization', `Bearer ${process.env.TOKEN_PELANGGAN}`)
      .send({ category: 'gangguan', description: 'Internet mati sejak pagi' });
    expect(res.status).toBe(201);
    expect(res.body).toHaveProperty('ticket_id');
    expect(res.body.status).toBe('baru');
  });

  it('API-COMP-002: tanpa category → 400 + error terstruktur', async () => {
    const res = await request(BASE_URL)
      .post('/api/v1/tickets')
      .set('Authorization', `Bearer ${process.env.TOKEN_PELANGGAN}`)
      .send({ description: 'tanpa kategori' });
    expect(res.status).toBe(400);
    expect(res.body.errors).toEqual(
      expect.arrayContaining([expect.objectContaining({ field: 'category' })])
    );
  });

  it('API-COMP-003: token expired → 401', async () => {
    const res = await request(BASE_URL)
      .post('/api/v1/tickets')
      .set('Authorization', `Bearer ${process.env.TOKEN_EXPIRED}`)
      .send({ category: 'gangguan', description: 'x' });
    expect(res.status).toBe(401);
  });
});
```

**Kalau tim pakai Postman/Newman:** susun collection JSON dengan folder per endpoint, test script di tab Tests (`pm.test(...)` per assertion), environment file terpisah per env, dan instruksi eksekusi `newman run collection.json -e staging.env.json`.

### 4. Config environment

Sediakan config yang memisahkan environment (dev/staging) lewat `.env` / environment file, dengan `.env.example` berisi daftar variabel tanpa nilai sensitif:

```
BASE_URL=
TEST_EMAIL=
TEST_PASSWORD=
TOKEN_PELANGGAN=
TOKEN_EXPIRED=
```

### 5. README — instruksi menjalankan (wajib)

Isi minimal:

```markdown
# Automation Testing — [Nama Aplikasi]

## Prerequisite
- Node.js ≥ 18
- npm install
- Salin .env.example → .env, isi nilainya (minta ke lead/DevOps)

## Menjalankan
- Semua UI test   : npx playwright test tests/ui
- Semua API test  : npx jest tests/api
- Satu file       : npx playwright test tests/ui/login.spec.ts
- Headed/debug    : npx playwright test --headed --debug

## Catatan
- Script ini disusun oleh QA berbasis test case di
  [nama-aplikasi]-test-plan-fungsional.md — lihat tabel pemetaan di atas.
- Eksekusi dilakukan oleh tim/CI-CD, bukan oleh dokumen ini.
- Integrasi CI: jalankan pada setiap PR ke branch utama (contoh
  konfigurasi pipeline bisa diminta ke backend-developer/DevOps).
```

Sesuaikan command dengan framework yang benar-benar dipakai (Cypress: `npx cypress run`; Newman: `newman run ...`).
