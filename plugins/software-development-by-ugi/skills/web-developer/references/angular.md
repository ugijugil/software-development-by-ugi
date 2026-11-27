# Angular — Konvensi & Pola Standar

Berlaku untuk Angular modern (v17+). Angular adalah pilihan tepat untuk skala enterprise dengan banyak tim — struktur opinionated-nya mengurangi perdebatan konvensi. Konsekuensinya: ikuti konvensi resmi Angular, jangan lawan framework-nya.

## Standalone components (default)

Project baru: **standalone components** — tanpa NgModule. `NgModule` hanya untuk melanjutkan project legacy.

```ts
@Component({
  selector: 'app-attendance-list',
  imports: [CommonModule, AttendanceCardComponent],
  templateUrl: './attendance-list.component.html',
})
export class AttendanceListComponent { ... }
```

Routing dengan `provideRouter(routes)` di `app.config.ts`, lazy load per fitur: `loadChildren: () => import('./features/attendance/attendance.routes')`.

## Signals vs RxJS — kapan pakai yang mana

| Kebutuhan | Pakai |
|---|---|
| State komponen & derived state sinkron | **Signals** (`signal`, `computed`, `effect` seperlunya) |
| Stream event asinkron (HTTP, websocket, debounce input, kombinasi stream) | **RxJS** |
| Jembatan keduanya | `toSignal()` / `toObservable()` |

Pola umum yang sehat: HTTP lewat RxJS di service → dikonversi `toSignal()` di komponen untuk dirender. Jangan subscribe manual di komponen tanpa unsubscribe — kalau terpaksa subscribe, gunakan `takeUntilDestroyed()`.

## Dependency Injection

- Service data per domain: `@Injectable({ providedIn: 'root' })`, komponen meng-inject via `inject(AttendanceService)` (functional injection, gaya modern).
- Komponen tidak memanggil `HttpClient` langsung — selalu lewat service. Ini yang membuat komponen bisa dites dan API layer mudah diganti.

## Folder structure

```
src/app/
├── core/               # singleton: interceptors, guards, api config
│   ├── interceptors/   # auth.interceptor.ts (functional interceptor)
│   └── guards/         # auth.guard.ts (CanActivateFn)
├── shared/             # komponen/pipe/directive reusable lintas fitur
├── features/
│   └── attendance/
│       ├── attendance.routes.ts
│       ├── components/
│       ├── services/
│       └── models/
├── app.config.ts
└── app.routes.ts
```

## Pola komponen production-ready

Tiga state via signals:

```ts
readonly state = toSignal(
  this.attendanceService.getList().pipe(
    map((data) => ({ status: 'success' as const, data })),
    startWith({ status: 'loading' as const }),
    catchError((err) => of({ status: 'error' as const, message: err.message })),
  ),
);
```

Template merender `@switch (state().status)` → skeleton / error dengan tombol retry / empty state / list. Gunakan control flow baru (`@if`, `@for` dengan `track`) untuk project v17+.

## Autentikasi

- Functional interceptor untuk attach token & handle 401 (refresh lalu retry, atau redirect login).
- `CanActivateFn` guard di route yang butuh auth, simpan `returnUrl` untuk redirect balik.
- Token: pola sama dengan framework lain — hindari localStorage untuk token sensitif; httpOnly cookie bila backend mendukung.

## Form

- Default: **Reactive Forms** (typed forms) — validasi eksplisit, mudah dites. Template-driven hanya untuk form sangat sederhana.
- Tampilkan error validasi per field setelah `touched`, bukan sejak render pertama.

## Responsive di Angular

- Tailwind berjalan normal di Angular — aturan responsive-first SKILL.md berlaku penuh.
- Jika project memakai Angular Material: gunakan komponen yang memang adaptif (sidenav dengan mode `over` di mobile / `side` di desktop) + Tailwind/media query untuk layout halaman.
- Untuk logika breakpoint di TS (jarang — utamakan CSS): `BreakpointObserver` dari CDK, jangan listener resize manual.
