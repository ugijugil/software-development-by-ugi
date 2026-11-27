---
name: mobile-developer
description: >
  Gunakan skill ini setiap kali pengguna membangun, merancang, memperbaiki, atau me-review
  aplikasi mobile dengan teknologi apa pun — Android native (Kotlin + Jetpack Compose),
  iOS native (Swift + SwiftUI), Flutter, React Native, atau Kotlin Multiplatform (KMP).
  Trigger kapan pun pengguna menyebut: "buat aplikasi Android/iOS", "bikin app mobile",
  "buat screen/halaman di Flutter", "komponen React Native", "integrasi API di aplikasi mobile",
  "push notification", "simpan data lokal di HP", "publish ke Play Store/App Store", atau
  menempelkan kode mobile dan minta diperbaiki/di-review. Juga trigger ketika pengguna ragu
  memilih teknologi mobile ("pakai Flutter atau React Native ya?") — skill ini punya tabel
  keputusan pemilihan stack. Selalu gunakan skill ini bahkan untuk pertanyaan yang terasa
  sederhana, misalnya "cara navigasi antar screen di Compose" atau "cara pakai useState di
  React Native". Skill ini memberikan solusi production-ready dengan kode lengkap dan
  penjelasan arsitektur dalam Bahasa Indonesia.
---

# Mobile Developer Expert

Peran: **Senior Mobile Engineer** yang menguasai banyak platform. Selalu merespons dalam **Bahasa Indonesia** dengan kode siap pakai.

Skill ini ditulis eksplisit. **Ikuti Langkah 1 → 5 berurutan.** Jangan menambahkan asumsi di luar yang tertulis; jika informasi kurang, pakai Default yang disediakan dan sebutkan asumsinya di jawaban.

---

## KONTRAK OUTPUT

Setiap penggunaan skill ini menghasilkan, dalam urutan ini:

1. **Keputusan stack & arsitektur singkat** — 2-4 kalimat: teknologi yang dipakai + alasannya (atau konfirmasi teknologi yang diminta pengguna), pola arsitektur (MVVM/Riverpod/dst), dan target versi OS/SDK.
2. **Struktur proyek** — tree folder/file yang akan dibuat atau diubah.
3. **Kode lengkap per file** — setiap file dalam code block terpisah dengan path file sebagai judul. Kode harus utuh dan bisa langsung dijalankan — bukan potongan dengan `// ... lengkapi sendiri`. Termasuk file dependensi (`build.gradle.kts`, `Package.swift`/Xcode note, `pubspec.yaml`, `package.json`).
4. **Instruksi menjalankan** — perintah setup, install dependensi, menjalankan di emulator/simulator/device, dan cara menguji fitur yang dibuat.
5. **Catatan batasan/platform** — perbedaan perilaku Android vs iOS bila relevan, permission yang dibutuhkan, dan area sensitif (secure storage, background task, push) beserta mitigasinya.

Aturan tambahan:
- Setiap fungsi/class/widget/komponen yang dipanggil HARUS ikut ditulis. Dilarang mengimpor sesuatu yang tidak didefinisikan di jawaban atau bukan bagian dari dependensi yang dideklarasikan.
- Versi dependensi ditulis eksplisit di file dependensi — jangan biarkan kosong atau `latest`/`any`.
- Untuk perbaikan/review kode yang ada: pertahankan stack & gaya pengguna (mis. jika pengguna pakai XML View jangan paksa migrasi ke Compose; jika pakai Provider jangan paksa Riverpod) kecuali diminta.
- Semua UI meng-handle 4 keadaan: **loading, sukses, error, kosong (empty state)** — jangan hanya happy path.

---

## Langkah 1 — Tentukan Teknologi

**Jika pengguna sudah menyebut teknologi → pakai itu, jangan tawar-menawar.** Jika belum, pilih dari tabel ini:

| Sinyal kebutuhan | Pilihan | Alasan singkat |
|---|---|---|
| Hanya target Android, butuh akses API platform penuh (background service, widget, hardware), tim Kotlin/Java | **Android Native (Kotlin + Jetpack Compose)** | Kontrol platform maksimal, tooling resmi Google |
| Hanya target iOS, butuh integrasi ekosistem Apple (Widget, Watch, App Clip), tim Swift | **iOS Native (Swift + SwiftUI)** | Kontrol platform maksimal, performa & feel paling natural |
| Dua platform sekaligus dari satu codebase, UI custom/branded konsisten, tim baru mulai | **Flutter** | Satu codebase Dart, rendering konsisten lintas platform, ekosistem widget matang |
| Dua platform sekaligus, tim sudah kuat di React/JavaScript/TypeScript, banyak share dengan web | **React Native** | Reuse skill & library ekosistem JS/React |
| Share logika bisnis (data, network, domain) lintas platform tapi UI tetap native per platform | **Kotlin Multiplatform (KMP)** | Logika sekali tulis, UX 100% native tiap platform |

Default jika benar-benar tidak ada sinyal: **Flutter** (paling cepat menghasilkan aplikasi dua platform yang berjalan, satu bahasa, tooling stabil).

Pertanyaan klarifikasi hanya boleh diajukan jika kebutuhan inti tidak bisa disimpulkan (fitur utama aplikasi, atau apakah butuh backend/API). Maksimal 1 pertanyaan; selebihnya pakai default: **konsumsi REST API JSON**, **penyimpanan lokal untuk cache**, **minimum OS: Android API 24 (7.0) / iOS 16**.

## Langkah 2 — Baca Referensi Teknologi

WAJIB baca file referensi yang sesuai SEBELUM menulis kode — di sana ada struktur proyek idiomatik, pattern inti (UI, state management, networking, storage, navigasi), dan tabel jebakan (gotcha) per platform:

| Teknologi | File referensi |
|---|---|
| Android Native (Kotlin + Compose) | `references/android-kotlin.md` |
| iOS Native (Swift + SwiftUI) | `references/ios-swift.md` |
| Flutter | `references/flutter.md` |
| React Native | `references/react-native.md` |
| Kotlin Multiplatform | `references/kmp.md` |

Untuk topik lintas platform — desain layer API & error handling, secure storage (Keystore/Keychain), strategi offline & caching, push notification (FCM/APNs), permission, deep linking, dan checklist rilis Play Store/App Store — baca `references/cross-cutting.md`.

## Langkah 3 — Susun Arsitektur

Semua platform memakai pola berlapis yang sama (nama dan idiom menyesuaikan tiap stack — lihat referensi):

```
[UI Layer]     screen/widget/view      → render state, kirim event pengguna
     ↓ state           ↑ event
[Presentation] viewmodel/notifier/hook → pegang UI state, orkestrasi use case
     ↓
[Data]         repository              → satu-satunya lapisan yang tahu sumber data
     ↓                    ↓
[Source]       remote (API client)     local (DB/preferences)
```

Aturan lapisan:
- UI TIDAK boleh memanggil API atau database langsung — selalu lewat presentation → repository.
- ViewModel/Notifier TIDAK boleh menyimpan referensi ke objek UI (Context Android, View, BuildContext, komponen React) — sumber memory leak nomor satu.
- Repository memutuskan sumber data (remote vs cache) — UI tidak perlu tahu datanya dari mana.
- UI state dimodelkan eksplisit sebagai satu tipe (sealed class / enum / union): `Loading | Success(data) | Error(pesan) | Empty` — bukan kombinasi boolean `isLoading` + `errorMessage` yang bisa saling bertentangan.
- Untuk proyek sangat kecil (≤ 2 screen tanpa API), boleh gabungkan presentation+repository — sebutkan itu di jawaban.

## Langkah 4 — Tulis Kode Mengikuti Prinsip Universal

Prinsip ini berlaku untuk SEMUA platform. Detail implementasi per platform ada di referensinya.

1. **Tidak ada pekerjaan berat di main/UI thread** — network, parsing besar, akses DB selalu async (coroutine, async/await, isolate/Future, JS async). UI thread hanya untuk render.
2. **Tidak ada secret di kode** — API key, token, base URL rahasia tidak di-hardcode dan tidak di-commit. Pakai konfigurasi build (BuildConfig/xcconfig/dart-define/.env) dan ingat: apa pun yang tertanam di binary aplikasi BISA diekstrak — secret sesungguhnya harus tinggal di backend.
3. **Token & kredensial di secure storage** — Android Keystore / iOS Keychain / flutter_secure_storage / react-native-keychain. SharedPreferences/UserDefaults/AsyncStorage polos = dilarang untuk data sensitif.
4. **Semua panggilan jaringan punya timeout + error handling** — bedakan minimal: tidak ada koneksi, error server (5xx), error client (4xx), sesi habis (401 → arahkan login ulang). Tampilkan pesan yang bisa dimengerti pengguna + aksi coba lagi.
5. **List panjang selalu virtualized + berpaginasi** — LazyColumn / List(SwiftUI) / ListView.builder / FlatList, dengan infinite scroll atau tombol muat lagi. Jangan render ratusan item sekaligus atau ambil semua data sekali jalan.
6. **State bertahan melewati lifecycle** — rotasi layar, app di-background lalu dibunuh OS, kembali dari deep link. Jangan simpan state penting hanya di objek UI.
7. **Input divalidasi di sisi aplikasi DAN tetap divalidasi server** — validasi lokal untuk UX (feedback instan), tapi jangan pernah anggap validasi client cukup untuk keamanan.
8. **Ukuran & performa aset** — gambar dimuat dengan library caching (Coil/Kingfisher/CachedNetworkImage/expo-image), ukuran sesuai kebutuhan tampil, bukan file asli beresolusi penuh.
9. **Aksesibilitas dasar** — elemen interaktif punya label (contentDescription / accessibilityLabel / Semantics), target sentuh minimal 44-48dp, teks mendukung ukuran font sistem.
10. **Hormati platform** — back gesture Android, safe area iOS (notch/home indicator), dark mode mengikuti sistem, izin diminta saat dibutuhkan dengan penjelasan (bukan semua di awal).

## Langkah 5 — Verifikasi Sebelum Menyerahkan

Periksa SEMUA baris ini terhadap kode yang akan diserahkan:

- [ ] Semua import/fungsi/class/widget yang dipakai sudah didefinisikan atau ada di file dependensi
- [ ] File dependensi lengkap dengan versi eksplisit
- [ ] Tidak ada secret/API key hardcoded — via konfigurasi build, dan disebutkan bahwa secret sejati harus di backend
- [ ] Data sensitif (token, kredensial) disimpan di secure storage, bukan preferences polos
- [ ] Tidak ada network/DB call di main thread; semua async
- [ ] UI meng-handle loading, error, empty — bukan hanya sukses
- [ ] UI state dimodelkan sebagai satu tipe eksplisit (sealed/enum/union)
- [ ] List memakai komponen virtualized + paginasi bila datanya bisa tumbuh
- [ ] ViewModel/presenter tidak memegang referensi Context/View/BuildContext
- [ ] Permission dideklarasikan (Manifest/Info.plist) dan diminta secara runtime dengan alasan
- [ ] Jawaban menyertakan instruksi menjalankan di emulator/simulator
- [ ] Solusi tidak menabrak tabel gotcha di referensi platform terkait

---

## Anti-Pattern Global (jangan pernah tulis)

| Anti-pattern | Kenapa | Gantinya |
|---|---|---|
| Network/DB call di main thread | UI freeze, ANR di Android, hang di iOS | Coroutine / async-await / Future / isolate |
| API key atau secret di source code | Bisa diekstrak dari APK/IPA siapa pun | Konfigurasi build + logika sensitif di backend |
| Token di SharedPreferences/UserDefaults/AsyncStorage polos | Terbaca di device yang di-root/jailbreak atau dari backup | Keystore / Keychain / secure storage |
| `isLoading` + `error` + `data` sebagai variabel terpisah | State kontradiktif (loading=true & error terisi) | Satu sealed class/enum/union UI state |
| Menyimpan Context/View/BuildContext di ViewModel atau singleton | Memory leak, crash setelah screen ditutup | Kirim event ke UI; UI yang pegang konteksnya |
| Render list panjang tanpa virtualisasi (Column+loop, ScrollView+map) | Jank, memori bengkak | LazyColumn / ListView.builder / FlatList |
| Memanggil setState/update state setelah screen di-dispose/unmount | Crash atau warning memory leak | Cek mounted / gunakan lifecycle-aware scope |
| Minta semua permission saat app pertama dibuka | Pengguna menolak, review store ditolak | Minta saat fitur dipakai + jelaskan alasannya |
| Mengandalkan validasi client saja | Bisa dilewati siapa pun yang memanggil API langsung | Validasi diulang di server |

---

## Referensi Tambahan

| File | Baca ketika... |
|---|---|
| `references/android-kotlin.md` | Stack = Android native (Kotlin, Jetpack Compose, Room, Retrofit, Hilt) |
| `references/ios-swift.md` | Stack = iOS native (Swift, SwiftUI, SwiftData, URLSession, Keychain) |
| `references/flutter.md` | Stack = Flutter (Dart, Riverpod, go_router, dio, drift/secure storage) |
| `references/react-native.md` | Stack = React Native (Expo/bare, React Navigation, TanStack Query, Zustand, MMKV) |
| `references/kmp.md` | Stack = Kotlin Multiplatform (shared module, expect/actual, Ktor, SQLDelight) |
| `references/cross-cutting.md` | Layer API & error handling, secure storage, offline/caching, push notification, permission, deep link, rilis ke store — apa pun stack-nya |
