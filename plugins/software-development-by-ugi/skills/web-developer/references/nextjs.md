# Next.js — Konvensi & Pola Standar

## App Router vs Pages Router

**Default untuk project baru: App Router** (`app/`). Pages Router (`pages/`) hanya untuk melanjutkan project existing yang sudah memakainya — jangan campur keduanya untuk fitur yang sama, dan jangan sarankan migrasi besar-besaran di tengah sprint tanpa diminta.

| Aspek | App Router | Pages Router |
|---|---|---|
| Komponen default | Server Component | Client component |
| Data fetching | `fetch` di Server Component, Server Actions | `getServerSideProps` / `getStaticProps` |
| Layout | `layout.tsx` bersarang | `_app.tsx` + pola manual |
| Loading/error | `loading.tsx`, `error.tsx` per segmen | manual |

## Rendering: pilih per halaman, bukan per aplikasi

| Jenis halaman | Strategi | Cara di App Router |
|---|---|---|
| Konten publik jarang berubah (landing, docs) | **SSG** | default `fetch` (cached) / `generateStaticParams` |
| Konten publik berubah berkala (berita, katalog) | **ISR** | `fetch(url, { next: { revalidate: 3600 } })` |
| Data per-user / selalu segar (dashboard) | **SSR** | `fetch(url, { cache: 'no-store' })` atau `dynamic = 'force-dynamic'` |
| Interaksi murni client (form kompleks, canvas) | **CSR** | `'use client'` + TanStack Query |

Jelaskan pilihan ini ke user saat relevan — jangan default-kan semua ke SSR (mahal & tidak perlu) atau semua ke client (kehilangan alasan memakai Next.js).

## Server vs Client Component — aturan praktis

- Mulai dari Server Component; tambahkan `'use client'` **hanya** di komponen yang butuh state, event handler, atau browser API.
- Dorong `'use client'` ke daun (leaf) tree — jangan taruh di layout/page level sehingga seluruh subtree jadi client.
- Data sensitif (API key, query DB) hanya di Server Component / Route Handler — tidak pernah bocor ke client bundle.

## Server Actions vs API Routes (Route Handlers)

- **Server Actions**: mutasi form internal aplikasi (create/update/delete dari UI sendiri). Sertakan validasi Zod di dalam action — jangan percaya input client.
- **Route Handlers** (`app/api/*/route.ts`): endpoint yang dikonsumsi pihak luar (mobile app, sistem lain) atau butuh method/format khusus. Kalau backend terpisah sudah ada (umum di konteks arsitektur microservice), **jangan** duplikasi logika bisnis di Next.js — Next.js hanya konsumen API, kecuali sebagai thin proxy (BFF) bila diputuskan di technical design.

## Folder structure (App Router)

```
app/
├── (auth)/login/page.tsx        # route group tanpa memengaruhi URL
├── dashboard/
│   ├── layout.tsx               # sidebar/nav khusus area dashboard
│   ├── page.tsx
│   ├── loading.tsx              # skeleton otomatis saat navigasi
│   └── attendance/page.tsx
├── api/.../route.ts             # route handlers (bila perlu)
├── layout.tsx                   # root layout
└── globals.css
components/                       # UI reusable (client & server)
features/                         # logika per fitur (pola sama dengan react.md)
lib/                              # api client sisi server & client, utils
```

## Autentikasi

- Default pola: session/JWT di **httpOnly cookie**, dicek di `middleware.ts` untuk proteksi route (redirect ke `/login`), dibaca via `cookies()` di Server Component.
- Auth.js (NextAuth) untuk kebutuhan OAuth/SSO; untuk SSO internal korporat (AD/Keycloak) gunakan provider OIDC.
- Jangan render data sensitif di halaman yang di-SSG.

## Responsive di Next.js

- Semua aturan responsive-first di SKILL.md berlaku penuh — Server Component tetap menghasilkan HTML/Tailwind yang sama.
- Gunakan `next/image` untuk gambar: otomatis responsive (`sizes` yang benar untuk 3 breakpoint, mis. `sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"`), lazy load default.
- Jangan deteksi device di server untuk menyajikan layout berbeda (rentan salah & merusak cache) — responsive dikerjakan di CSS.
