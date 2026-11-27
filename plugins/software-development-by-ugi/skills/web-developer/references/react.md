# React — Konvensi & Pola Standar

Berlaku untuk React SPA (Vite). Untuk Next.js, baca `nextjs.md` — jangan campur konvensinya.

## Ekosistem default

| Kebutuhan | Pilihan default | Alternatif (pakai jika project existing sudah memakainya) |
|---|---|---|
| Build tool | Vite | CRA (legacy — sarankan migrasi bila memungkinkan) |
| Routing | React Router (v6+, route object / `createBrowserRouter`) | TanStack Router |
| Server state (data dari API) | TanStack Query | SWR, RTK Query |
| Client state (UI state global) | Zustand | Redux Toolkit (untuk tim besar/konvensi ketat), Context (state kecil & jarang berubah) |
| Form | React Hook Form + Zod | Formik (legacy) |
| Styling | Tailwind CSS | CSS Modules, styled-components |

Prinsip pemisahan state yang penting dijelaskan ke user bila relevan: **server state ≠ client state**. Data dari API dikelola TanStack Query (caching, refetch, invalidation) — jangan disalin manual ke Zustand/Redux. Zustand hanya untuk UI state murni (sidebar terbuka, filter aktif, theme).

## Folder structure (feature-based)

```
src/
├── app/            # setup: router, providers, query client
├── components/     # komponen UI reusable lintas fitur (Button, Modal, DataTable)
├── features/
│   └── <fitur>/    # mis. attendance/
│       ├── components/   # komponen spesifik fitur
│       ├── hooks/        # useAttendanceList, useClockIn
│       ├── api.ts        # fungsi fetch fitur ini (dipakai hooks)
│       └── types.ts
├── lib/            # api client (axios/fetch wrapper), utils, konstanta
├── hooks/          # hooks generik lintas fitur
└── pages/          # komposisi halaman dari komponen fitur (jika pakai routing per halaman)
```

Aturan praktis: komponen dipakai ≥2 fitur → naik ke `components/`; hanya 1 fitur → tetap di folder fiturnya.

## Pola komponen production-ready

Setiap komponen yang menampilkan data dari API menangani tiga state:

```tsx
function AttendanceList() {
  const { data, isPending, isError, error } = useAttendanceList();

  if (isPending) return <ListSkeleton rows={5} />;
  if (isError) return <ErrorState message={error.message} onRetry={refetch} />;
  if (!data.length) return <EmptyState title="Belum ada data absensi" />;

  return (
    <ul className="grid gap-3 sm:grid-cols-2 lg:grid-cols-3">
      {data.map((item) => <AttendanceCard key={item.id} item={item} />)}
    </ul>
  );
}
```

Perhatikan: grid di atas sudah responsive sejak baris pertama (`sm:` / `lg:`) — bukan ditambahkan belakangan.

## API layer & autentikasi

- Satu API client terpusat di `lib/api.ts` (axios instance atau fetch wrapper) — base URL dari env (`import.meta.env.VITE_API_URL`), interceptor untuk attach token & handle 401 (refresh atau redirect login).
- Token: access token di memory (state/closure), refresh token di httpOnly cookie bila backend mendukung. **Jangan simpan token sensitif di localStorage** — sebutkan alasannya (XSS) bila user memintanya.
- Protected route: komponen guard yang cek auth state, redirect ke `/login` dengan `state.from` untuk kembali setelah login.

## Hooks — jawaban idiomatik untuk pertanyaan umum

**useEffect**: selalu tunjukkan dependency array yang benar dan cleanup. Contoh yang benar untuk subscribe/listener:

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetchData(controller.signal);
  return () => controller.abort(); // cleanup — wajib untuk async/listener
}, [fetchData]);
```

Ingatkan (singkat, tanpa menggurui): data fetching di aplikasi nyata lebih baik lewat TanStack Query daripada useEffect manual — useEffect fetch rentan race condition dan tidak punya caching.

**Jangan** contohkan anti-pattern umum: `useEffect` tanpa dependency array untuk sesuatu yang seharusnya sekali jalan, setState di render body, index sebagai key untuk list yang bisa berubah urutan.

## Responsive di React + Tailwind

- Kelas mobile dulu, override ke atas: `flex-col lg:flex-row`, `hidden md:block`.
- Navigasi: state `isOpen` untuk drawer mobile, `md:hidden` untuk tombol hamburger, `hidden md:flex` untuk navbar penuh.
- Tabel data: lihat `responsive-patterns.md` — jangan hanya membungkus `<table>` dengan `overflow-x-auto` tanpa berpikir; pertimbangkan card view di mobile untuk data yang sering diakses dari handphone.
