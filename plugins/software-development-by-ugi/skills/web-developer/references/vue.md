# Vue.js — Konvensi & Pola Standar

Berlaku untuk Vue 3 SPA (Vite). Untuk kebutuhan SSR/SEO dengan tim Vue, arah alaminya Nuxt — prinsip rendering-nya paralel dengan `nextjs.md`.

## Composition API vs Options API

**Default untuk project baru: Composition API dengan `<script setup>`** — komposisi logika lebih baik, TypeScript lebih mulus, dan searah dengan arah ekosistem Vue.

Options API dipakai hanya untuk melanjutkan project existing yang memakainya — konsistensi codebase menang. Jangan campur dua gaya dalam satu komponen, dan hindari mencampur antar komponen dalam satu fitur.

## Ekosistem default

| Kebutuhan | Pilihan default | Catatan |
|---|---|---|
| Routing | Vue Router 4 | route guard untuk proteksi auth |
| State global | Pinia | Vuex hanya di project legacy |
| Server state | TanStack Query (@tanstack/vue-query) | atau composable fetch sendiri untuk app kecil |
| Form | VeeValidate + Zod/Yup | |
| Styling | Tailwind CSS | scoped style untuk kasus spesifik komponen |

Pemisahan yang sama dengan React berlaku: data API dikelola query layer (caching, refetch), Pinia untuk UI state murni. Jangan menampung response API mentah di Pinia store tanpa alasan.

## Folder structure (feature-based)

```
src/
├── components/       # UI reusable lintas fitur
├── features/
│   └── <fitur>/
│       ├── components/
│       ├── composables/   # useAttendanceList.ts
│       ├── api.ts
│       └── types.ts
├── composables/      # composables generik
├── stores/           # Pinia stores (per domain, bukan satu store raksasa)
├── router/           # route definitions + guards
├── lib/              # api client, utils
└── views/            # komponen halaman yang dipetakan route
```

## Pola komponen production-ready

```vue
<script setup lang="ts">
import { useAttendanceList } from '../composables/useAttendanceList';

const { data, isPending, isError, error, refetch } = useAttendanceList();
</script>

<template>
  <ListSkeleton v-if="isPending" :rows="5" />
  <ErrorState v-else-if="isError" :message="error?.message" @retry="refetch" />
  <EmptyState v-else-if="!data?.length" title="Belum ada data absensi" />
  <ul v-else class="grid gap-3 sm:grid-cols-2 lg:grid-cols-3">
    <AttendanceCard v-for="item in data" :key="item.id" :item="item" />
  </ul>
</template>
```

Tiga state (loading/error/empty) dan grid responsive hadir sejak draf pertama.

## Vue Router — jawaban idiomatik untuk pertanyaan umum

- Route definitions sebagai array object di `router/index.ts`, lazy load per halaman: `component: () => import('@/views/DashboardView.vue')`.
- Guard auth global:

```ts
router.beforeEach((to) => {
  const auth = useAuthStore();
  if (to.meta.requiresAuth && !auth.isAuthenticated) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }
});
```

- Nested routes + `<RouterView>` bertingkat untuk layout area (mis. dashboard dengan sidebar).

## API layer & autentikasi

- Satu API client di `lib/api.ts` (axios instance), base URL dari `import.meta.env.VITE_API_URL`, interceptor untuk token & 401.
- Pola token sama dengan React: access token di memory/Pinia (non-persisted), refresh token httpOnly cookie. Hindari localStorage untuk token sensitif.

## Responsive di Vue + Tailwind

- Aturan sama dengan SKILL.md: utility mobile-first (`flex-col lg:flex-row`), drawer mobile + navbar desktop, strategi tabel dari `responsive-patterns.md`.
- Untuk logika yang benar-benar butuh tahu breakpoint di JS (jarang — utamakan CSS), gunakan `useMediaQuery` dari VueUse, jangan tulis listener resize manual.
