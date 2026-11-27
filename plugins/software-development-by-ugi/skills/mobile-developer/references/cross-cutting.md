# Cross-Cutting — Berlaku untuk Semua Platform Mobile

## Daftar Isi
1. Desain Layer API & Klasifikasi Error
2. Autentikasi & Manajemen Token
3. Secure Storage per Platform
4. Strategi Offline & Caching
5. Push Notification (FCM & APNs)
6. Permission
7. Deep Linking
8. Checklist Rilis Play Store & App Store

## 1. Desain Layer API & Klasifikasi Error

Satu API client terpusat per aplikasi (bukan fetch tersebar di tiap screen) dengan tanggung jawab: base URL dari konfigurasi, timeout (15 detik default), header auth otomatis, dan pemetaan error.

Klasifikasi error minimum yang WAJIB dibedakan — karena aksi pengguna berbeda untuk tiap kasus:

| Kondisi | Deteksi | Yang ditampilkan | Aksi |
|---|---|---|---|
| Tidak ada koneksi | Exception jaringan / timeout | "Tidak ada koneksi internet" | Tombol Coba Lagi; tampilkan cache bila ada |
| Server error | HTTP 5xx | "Server sedang bermasalah" | Coba Lagi (boleh retry otomatis dengan backoff) |
| Request salah / validasi | HTTP 400/422 | Pesan spesifik dari server per field | Perbaiki input, JANGAN retry otomatis |
| Sesi habis | HTTP 401 | "Sesi berakhir" | Hapus token → arahkan ke login |
| Tidak berhak | HTTP 403 | "Anda tidak memiliki akses" | Kembali; jangan retry |
| Data tidak ada | HTTP 404 | Empty/not found state | Kembali atau refresh |

Retry otomatis hanya untuk operasi **idempotent** (GET). JANGAN auto-retry POST pembayaran/transaksi — risiko duplikasi.

## 2. Autentikasi & Manajemen Token

Pola standar access token + refresh token:

1. Login → terima `access_token` (umur pendek) + `refresh_token` (umur panjang) → simpan KEDUANYA di secure storage.
2. Setiap request → interceptor menambahkan `Authorization: Bearer <access_token>`.
3. Response 401 → panggil endpoint refresh dengan refresh token → simpan token baru → ulangi request asli **satu kali**.
4. Refresh juga gagal → hapus semua token → arahkan ke login.
5. **Kunci proses refresh** (mutex/single-flight): jika 5 request 401 bersamaan, hanya SATU yang me-refresh; sisanya menunggu hasilnya. Tanpa ini, refresh token bisa ter-invalidate berulang dan pengguna terlempar keluar acak.

Logout = hapus token dari secure storage + (bila ada) panggil endpoint revoke + bersihkan cache data pengguna.

## 3. Secure Storage per Platform

| Platform | Solusi | Catatan |
|---|---|---|
| Android | `EncryptedSharedPreferences` (androidx.security-crypto) atau Keystore langsung | Key dilindungi hardware pada device yang mendukung |
| iOS | Keychain (`SecItemAdd`/`SecItemCopyMatching`) | Atribut `kSecAttrAccessibleAfterFirstUnlock` untuk token biasa |
| Flutter | `flutter_secure_storage` | Membungkus Keystore + Keychain |
| React Native | `expo-secure-store` / `react-native-keychain` | idem |
| KMP | expect/actual membungkus dua di atas | |

Contoh helper Keychain iOS (untuk dipakai referensi ios-swift):

```swift
enum KeychainHelper {
    static func save(_ value: String, key: String) {
        let data = Data(value.utf8)
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
        ]
        SecItemDelete(query as CFDictionary)
        var attrs = query
        attrs[kSecValueData as String] = data
        attrs[kSecAttrAccessible as String] = kSecAttrAccessibleAfterFirstUnlock
        SecItemAdd(attrs as CFDictionary, nil)
    }

    static func read(key: String) -> String? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne,
        ]
        var result: AnyObject?
        SecItemCopyMatching(query as CFDictionary, &result)
        guard let data = result as? Data else { return nil }
        return String(data: data, encoding: .utf8)
    }

    static func delete(key: String) {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
        ]
        SecItemDelete(query as CFDictionary)
    }
}
```

Contoh EncryptedSharedPreferences Android:

```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val securePrefs = EncryptedSharedPreferences.create(
    context, "secure_prefs", masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)
securePrefs.edit { putString("access_token", token) }
```

Ingat batasnya: device root/jailbreak tetap bisa dibongkar. Secure storage melindungi dari app lain & backup, bukan dari pemilik device. Jangan simpan data yang seharusnya tidak pernah menyentuh device.

## 4. Strategi Offline & Caching

Pilih tingkat sesuai kebutuhan — jangan over-engineer:

| Tingkat | Kapan | Cara |
|---|---|---|
| **Cache-on-read** (default) | Data baca (katalog, berita, profil) | Sukses fetch → tulis ke DB lokal; fetch gagal → tampilkan cache + banner "data mungkin tidak terbaru" |
| **Stale-while-revalidate** | UX harus instan | Tampilkan cache dulu, fetch di belakang, update UI saat data baru tiba (TanStack Query & Riverpod mendukung natif) |
| **Offline-first + sync queue** | Input di lapangan tanpa sinyal (mis. petugas survei) | Tulis ke DB lokal dulu sebagai source of truth, antrikan mutasi, sinkron saat online, definisikan resolusi konflik (umumnya last-write-wins + timestamp server) |

Aturan umum: cache diberi umur (TTL) atau ditandai `updated_at`; sediakan cara paksa refresh (pull-to-refresh); saat logout bersihkan cache data pribadi.

## 5. Push Notification (FCM & APNs)

Arsitektur (sama di semua stack):

```
App → daftar & minta permission → dapat device token
    → kirim token ke backend (simpan per user + platform)
Backend → kirim ke FCM (Android/iOS via FCM) / APNs → OS menampilkan notifikasi
App menangani 3 keadaan: foreground (tampilkan in-app), background (OS tampilkan), tap (arahkan ke screen tujuan / deep link)
```

Hal yang paling sering terlupa:
- **Android 13+**: `POST_NOTIFICATIONS` adalah runtime permission — tanpa request, notifikasi diam-diam tidak muncul.
- **iOS**: butuh permission `UNUserNotificationCenter.requestAuthorization`, capability *Push Notifications* + *Background Modes (Remote notifications)* di Xcode, dan **APNs key (.p8)** diunggah ke Firebase Console bila memakai FCM.
- Token bisa berubah — dengarkan event token refresh dan kirim ulang ke backend.
- Payload berisi `data` untuk routing (mis. `{"screen": "order", "id": "123"}`) — jangan hanya title/body.
- Uji notifikasi saat app **terbunuh** (killed), bukan hanya foreground — perilakunya berbeda.

Library: Android = Firebase Messaging SDK; iOS = FCM SDK atau APNs murni; Flutter = `firebase_messaging`; React Native = `@react-native-firebase/messaging` atau `expo-notifications`.

## 6. Permission

Prinsip di kedua platform:
1. Deklarasikan (AndroidManifest / Info.plist usage description). iOS tanpa usage description = **crash** saat meminta.
2. Minta **saat fitur digunakan**, bukan borongan saat app dibuka.
3. Sebelum dialog OS, tampilkan penjelasan singkat kenapa dibutuhkan (pre-permission prompt) — sekali ditolak permanen, pengguna harus ke Settings.
4. Handle penolakan dengan anggun: fitur tetap bisa dilewati atau beri tombol "Buka Pengaturan".

Permission yang paling sering bermasalah: lokasi background (review store ketat, butuh justifikasi), kamera/galeri (Android 13+ pakai `READ_MEDIA_IMAGES` atau Photo Picker tanpa permission), notifikasi (Android 13+ runtime).

## 7. Deep Linking

| Jenis | Bentuk | Catatan |
|---|---|---|
| Custom scheme | `myapp://products/123` | Mudah, tapi tidak terverifikasi & tidak jalan bila app belum terpasang |
| **App Links (Android)** | `https://example.com/products/123` | Butuh `assetlinks.json` di domain + `autoVerify` di intent filter |
| **Universal Links (iOS)** | idem | Butuh `apple-app-site-association` di domain + Associated Domains capability |

Aturan implementasi: definisikan pemetaan URL → screen di SATU tempat (router); handle dua kasus — app sudah berjalan (warm) dan app diluncurkan dari link (cold start, pastikan state/auth siap sebelum navigasi); jika screen tujuan butuh login, simpan tujuan → login → lanjutkan ke tujuan.

## 8. Checklist Rilis

**Umum (kedua store):**
- [ ] Versi & build number naik; changelog disiapkan
- [ ] Build release diuji di device fisik (bukan hanya emulator/debug)
- [ ] Semua endpoint menunjuk ke produksi; logging verbose dimatikan
- [ ] Privacy policy URL tersedia (wajib dua store bila app mengumpulkan data)
- [ ] Screenshot & deskripsi store siap

**Play Store (Android):**
- [ ] Format **AAB** (bukan APK), ditandatangani; keystore & password DICADANGKAN di tempat aman — hilang = tidak bisa update app selamanya (kecuali pakai Play App Signing, yang sebaiknya diaktifkan)
- [ ] `versionCode` naik (integer, harus selalu bertambah)
- [ ] R8/minify aktif dan build release diuji (masalah ProGuard hanya muncul di sini)
- [ ] Data safety form diisi jujur
- [ ] Target API level memenuhi persyaratan tahunan Google

**App Store (iOS):**
- [ ] Distribution certificate + provisioning profile valid; akun Apple Developer aktif
- [ ] Semua usage description (kamera, lokasi, dsb) terisi dengan alasan nyata — alasan template sering ditolak review
- [ ] App Privacy (nutrition label) diisi di App Store Connect
- [ ] Uji lewat **TestFlight** sebelum submit
- [ ] Tidak ada API privat / fitur tersembunyi (penolakan review paling umum)
- [ ] Sign in with Apple wajib bila menyediakan login sosial pihak ketiga
