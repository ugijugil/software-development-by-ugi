# Kotlin Multiplatform (KMP)

Target: **Kotlin 2.0+**, **KMP stabil** (Google/JetBrains). Dua mode:
- **KMP klasik (default skill ini)** — share logika (model, network, DB, repository, ViewModel) di modul `shared`; UI tetap native: Jetpack Compose di Android, SwiftUI di iOS.
- **Compose Multiplatform** — UI juga di-share dengan Compose; pilih hanya jika pengguna memintanya atau tim ingin satu UI codebase penuh (mirip Flutter tapi Kotlin).

Stack default modul shared: **Ktor Client** (network), **SQLDelight** (DB), **kotlinx.serialization** (JSON), **kotlinx.coroutines** (async).

## Daftar Isi
1. Struktur Proyek
2. Konfigurasi Gradle Modul Shared
3. Model + Ktor Client (commonMain)
4. expect/actual (kode per platform)
5. Repository & Konsumsi dari Android/iOS
6. SQLDelight Singkat
7. Tabel Gotcha

## 1. Struktur Proyek

```
project/
├── shared/
│   └── src/
│       ├── commonMain/kotlin/    # logika lintas platform
│       │   ├── model/Product.kt
│       │   ├── network/ProductApi.kt
│       │   └── repository/ProductRepository.kt
│       ├── androidMain/kotlin/   # actual untuk Android
│       └── iosMain/kotlin/       # actual untuk iOS
├── androidApp/                   # UI Compose Android
└── iosApp/                       # UI SwiftUI (Xcode project)
```

Aturan pembagian: yang masuk `commonMain` = model, parsing, aturan bisnis, repository, API client. Yang TETAP di app native = UI, navigasi, permission, akses hardware, resource string per platform.

## 2. Konfigurasi Gradle Modul Shared

```kotlin
// shared/build.gradle.kts
plugins {
    alias(libs.plugins.kotlinMultiplatform)   // org.jetbrains.kotlin.multiplatform 2.0.20
    alias(libs.plugins.androidLibrary)
    alias(libs.plugins.kotlinSerialization)   // plugin.serialization 2.0.20
}

kotlin {
    androidTarget()
    listOf(iosX64(), iosArm64(), iosSimulatorArm64()).forEach {
        it.binaries.framework { baseName = "Shared"; isStatic = true }
    }

    sourceSets {
        commonMain.dependencies {
            implementation("io.ktor:ktor-client-core:2.3.12")
            implementation("io.ktor:ktor-client-content-negotiation:2.3.12")
            implementation("io.ktor:ktor-serialization-kotlinx-json:2.3.12")
            implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
            implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
        }
        androidMain.dependencies {
            implementation("io.ktor:ktor-client-okhttp:2.3.12")
        }
        iosMain.dependencies {
            implementation("io.ktor:ktor-client-darwin:2.3.12")
        }
    }
}

android {
    namespace = "com.example.shared"
    compileSdk = 35
    defaultConfig { minSdk = 24 }
}
```

Engine Ktor berbeda per platform (OkHttp vs Darwin) — dideklarasikan di source set masing-masing, kode pemakaiannya tetap satu di commonMain.

## 3. Model + Ktor Client (commonMain)

```kotlin
// shared/src/commonMain/kotlin/model/Product.kt
@Serializable
data class Product(val id: Long, val nama: String, val harga: Double)

@Serializable
data class ApiResponse<T>(val success: Boolean, val data: T)

// shared/src/commonMain/kotlin/network/ProductApi.kt
class ProductApi(private val baseUrl: String) {
    private val client = HttpClient {
        install(ContentNegotiation) {
            json(Json { ignoreUnknownKeys = true })
        }
        install(HttpTimeout) {
            requestTimeoutMillis = 15_000
            connectTimeoutMillis = 15_000
        }
    }

    suspend fun getProducts(page: Int = 1, limit: Int = 20): List<Product> {
        val response: ApiResponse<List<Product>> =
            client.get("$baseUrl/api/v1/products") {
                parameter("page", page)
                parameter("limit", limit)
            }.body()
        return response.data
    }
}
```

`ignoreUnknownKeys = true` wajib — tanpa itu, field baru dari server akan membuat semua parsing crash.

## 4. expect/actual

Untuk API yang beda per platform, deklarasikan `expect` di commonMain dan `actual` per target:

```kotlin
// commonMain
expect fun platformName(): String

// androidMain
actual fun platformName(): String = "Android ${android.os.Build.VERSION.SDK_INT}"

// iosMain
import platform.UIKit.UIDevice
actual fun platformName(): String =
    UIDevice.currentDevice.systemName + " " + UIDevice.currentDevice.systemVersion
```

Gunakan expect/actual seperlunya (secure storage, path file, logger). Bila kompleks, lebih baik interface di common + implementasi di-inject dari app native.

## 5. Repository & Konsumsi dari Android/iOS

```kotlin
// commonMain — repository dipakai kedua platform
class ProductRepository(private val api: ProductApi) {
    suspend fun getProducts(): List<Product> = api.getProducts()
}
```

**Android (Compose)** — pakai langsung seperti library Kotlin biasa: inject ke ViewModel, panggil dari `viewModelScope`.

**iOS (SwiftUI)** — fungsi `suspend` diekspos sebagai fungsi async Swift:

```swift
import Shared

@Observable @MainActor
final class ProductListViewModel {
    private let repository = ProductRepository(api: ProductApi(baseUrl: "https://api.example.com"))
    private(set) var products: [Product] = []
    private(set) var errorMessage: String?

    func load() async {
        do { products = try await repository.getProducts() }
        catch { errorMessage = "Gagal memuat data" }
    }
}
```

Catatan interop: generic Kotlin banyak yang hilang tipenya di Swift (jadi `Any`); pertimbangkan **SKIE** (Touchlab) untuk interop Flow/sealed class yang lebih mulus, atau ekspos API sederhana (suspend + data class) dari shared.

## 6. SQLDelight Singkat

File `.sq` berisi SQL murni → SQLDelight menghasilkan API Kotlin type-safe:

```sql
-- shared/src/commonMain/sqldelight/com/example/db/Product.sq
CREATE TABLE productEntity (
  id INTEGER NOT NULL PRIMARY KEY,
  nama TEXT NOT NULL,
  harga REAL NOT NULL
);

selectAll: SELECT * FROM productEntity;
insertOrReplace: INSERT OR REPLACE INTO productEntity(id, nama, harga) VALUES (?, ?, ?);
```

Driver dibuat per platform (`AndroidSqliteDriver` / `NativeSqliteDriver`) via expect/actual atau injeksi dari app.

## 7. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Lupa `ignoreUnknownKeys` | Crash parsing saat server menambah field | `Json { ignoreUnknownKeys = true }` |
| Memakai API Java (`java.time`, `java.io`) di commonMain | Tidak compile untuk iOS | `kotlinx-datetime`, `okio`, atau expect/actual |
| Framework iOS dynamic tanpa alasan | Setup Xcode ribet, ukuran naik | `isStatic = true` kecuali butuh dynamic |
| Sealed class/Flow dikonsumsi langsung dari Swift | Interop canggung, tipe jadi Any | Ekspos API sederhana; atau pakai SKIE |
| Menaruh UI/Context Android di shared | iOS tidak bisa compile | UI & platform API tetap di app; shared hanya logika |
| Ktor engine tidak dideklarasikan per platform | Error "engine not found" saat runtime | okhttp di androidMain, darwin di iosMain |
| Coroutine dipanggil dari Swift tanpa scope jelas | Task tidak pernah dibatalkan | Ekspos suspend (jadi async Swift) + `.task {}` di SwiftUI |
| Uji hanya di Android | Bug interop baru ketahuan di iOS saat rilis | Jalankan iosApp di simulator setiap fitur shared berubah |
