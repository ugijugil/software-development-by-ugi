# Android Native — Kotlin + Jetpack Compose

Target: **Kotlin 2.0+**, **Jetpack Compose (BOM 2024.09+)**, `compileSdk 35`, `minSdk 24`. Default skill ini: **Compose** untuk UI baru (bukan XML View), **MVVM + StateFlow**, **Hilt** untuk DI, **Retrofit + OkHttp** untuk network, **Room** untuk DB lokal, **DataStore** untuk preferensi. Pakai XML View hanya jika pengguna sudah punya proyek XML dan tidak minta migrasi.

## Daftar Isi
1. Setup & Struktur Proyek
2. Dependensi (version catalog)
3. UI State + ViewModel (pattern inti)
4. Screen Compose (loading/error/empty/success)
5. Repository + Retrofit + Room
6. DI dengan Hilt
7. Navigasi (Navigation Compose)
8. DataStore & Secure Storage
9. Tabel Gotcha

## 1. Setup & Struktur Proyek

```
app/src/main/java/com/example/app/
├── MainActivity.kt
├── App.kt                      # @HiltAndroidApp
├── di/AppModule.kt             # provide Retrofit, Room, dst
├── data/
│   ├── remote/ProductApi.kt    # interface Retrofit
│   ├── local/ProductDao.kt     # Room DAO
│   ├── local/AppDatabase.kt
│   └── ProductRepository.kt
├── domain/Product.kt           # model domain
└── ui/
    ├── products/ProductListScreen.kt
    ├── products/ProductListViewModel.kt
    └── theme/
```

## 2. Dependensi (version catalog `gradle/libs.versions.toml`)

```toml
[versions]
agp = "8.5.2"
kotlin = "2.0.20"
composeBom = "2024.09.02"
hilt = "2.52"
retrofit = "2.11.0"
okhttp = "4.12.0"
room = "2.6.1"
navigation = "2.8.1"
datastore = "1.1.1"
coil = "2.7.0"

[libraries]
compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
retrofit = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }
retrofit-moshi = { group = "com.squareup.retrofit2", name = "converter-moshi", version.ref = "retrofit" }
okhttp-logging = { group = "com.squareup.okhttp3", name = "logging-interceptor", version.ref = "okhttp" }
room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "room" }
room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }
```

Compose memerlukan plugin `org.jetbrains.kotlin.plugin.compose` (Kotlin 2.0+). Room & Hilt memerlukan **KSP**. Izin internet di Manifest: `<uses-permission android:name="android.permission.INTERNET"/>`.

## 3. UI State + ViewModel (pattern inti)

```kotlin
// ui/products/ProductListViewModel.kt
sealed interface ProductListUiState {
    data object Loading : ProductListUiState
    data class Success(val products: List<Product>) : ProductListUiState
    data class Error(val message: String) : ProductListUiState
    data object Empty : ProductListUiState
}

@HiltViewModel
class ProductListViewModel @Inject constructor(
    private val repository: ProductRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow<ProductListUiState>(ProductListUiState.Loading)
    val uiState: StateFlow<ProductListUiState> = _uiState.asStateFlow()

    init { load() }

    fun load() {
        viewModelScope.launch {
            _uiState.value = ProductListUiState.Loading
            _uiState.value = try {
                val items = repository.getProducts()
                if (items.isEmpty()) ProductListUiState.Empty
                else ProductListUiState.Success(items)
            } catch (e: IOException) {
                ProductListUiState.Error("Tidak ada koneksi internet")
            } catch (e: HttpException) {
                ProductListUiState.Error("Server bermasalah (${e.code()})")
            }
        }
    }
}
```

Aturan: ViewModel TIDAK menyimpan `Context`/`Activity`/`View`. Jika butuh string resource, kirim resource ID atau pakai `@ApplicationContext` via Hilt hanya di repository/util, bukan disimpan di field ViewModel.

## 4. Screen Compose

```kotlin
// ui/products/ProductListScreen.kt
@Composable
fun ProductListScreen(
    onProductClick: (Long) -> Unit,
    viewModel: ProductListViewModel = hiltViewModel()
) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    when (val s = state) {
        ProductListUiState.Loading -> Box(Modifier.fillMaxSize(), Alignment.Center) {
            CircularProgressIndicator()
        }
        is ProductListUiState.Error -> Column(
            Modifier.fillMaxSize(), Arrangement.Center, Alignment.CenterHorizontally
        ) {
            Text(s.message)
            Button(onClick = viewModel::load) { Text("Coba Lagi") }
        }
        ProductListUiState.Empty -> Box(Modifier.fillMaxSize(), Alignment.Center) {
            Text("Belum ada produk")
        }
        is ProductListUiState.Success -> LazyColumn(Modifier.fillMaxSize()) {
            items(s.products, key = { it.id }) { product ->
                ListItem(
                    headlineContent = { Text(product.nama) },
                    supportingContent = { Text("Rp ${product.harga}") },
                    modifier = Modifier.clickable { onProductClick(product.id) }
                )
            }
        }
    }
}
```

Wajib: `collectAsStateWithLifecycle()` (bukan `collectAsState()`) agar Flow berhenti saat app di background. `LazyColumn` selalu diberi `key` agar recomposition efisien.

## 5. Repository + Retrofit + Room

```kotlin
// data/remote/ProductApi.kt
interface ProductApi {
    @GET("api/v1/products")
    suspend fun getProducts(
        @Query("page") page: Int,
        @Query("limit") limit: Int = 20
    ): ApiResponse<List<ProductDto>>
}

// data/ProductRepository.kt — offline-first sederhana
class ProductRepository @Inject constructor(
    private val api: ProductApi,
    private val dao: ProductDao
) {
    suspend fun getProducts(): List<Product> = try {
        val remote = api.getProducts(page = 1).data
        dao.replaceAll(remote.map { it.toEntity() })
        remote.map { it.toDomain() }
    } catch (e: IOException) {
        val cached = dao.getAll()
        if (cached.isNotEmpty()) cached.map { it.toDomain() } else throw e
    }
}
```

Semua fungsi Retrofit & Room DAO ditandai `suspend` — Retrofit dan Room otomatis pindah ke thread IO, JANGAN bungkus manual dengan `Dispatchers.IO` lagi (redundan tapi tidak salah; yang dilarang: memanggilnya tanpa suspend dari main thread).

## 6. DI dengan Hilt

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    @Provides @Singleton
    fun provideRetrofit(): Retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.BASE_URL)          // dari buildConfigField, bukan hardcode
        .client(OkHttpClient.Builder()
            .connectTimeout(15, TimeUnit.SECONDS)
            .readTimeout(15, TimeUnit.SECONDS)
            .build())
        .addConverterFactory(MoshiConverterFactory.create())
        .build()

    @Provides @Singleton
    fun provideProductApi(retrofit: Retrofit): ProductApi = retrofit.create(ProductApi::class.java)

    @Provides @Singleton
    fun provideDatabase(@ApplicationContext ctx: Context): AppDatabase =
        Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db").build()
}
```

`BASE_URL` didefinisikan di `build.gradle.kts`: `buildConfigField("String", "BASE_URL", "\"https://api.example.com/\"")` per build type (debug vs release beda URL).

## 7. Navigasi (Navigation Compose, type-safe 2.8+)

```kotlin
@Serializable data object ProductListRoute
@Serializable data class ProductDetailRoute(val id: Long)

@Composable
fun AppNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController, startDestination = ProductListRoute) {
        composable<ProductListRoute> {
            ProductListScreen(onProductClick = { id ->
                navController.navigate(ProductDetailRoute(id))
            })
        }
        composable<ProductDetailRoute> { entry ->
            val route: ProductDetailRoute = entry.toRoute()
            ProductDetailScreen(productId = route.id)
        }
    }
}
```

## 8. DataStore & Secure Storage

- Preferensi non-sensitif (tema, bahasa, flag onboarding): **DataStore Preferences** — jangan SharedPreferences untuk kode baru.
- Token/kredensial: **EncryptedSharedPreferences** (androidx.security-crypto) atau simpan key di **Android Keystore**. Lihat `cross-cutting.md` bagian Secure Storage untuk kode lengkap.

## 9. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Network di main thread | `NetworkOnMainThreadException` / ANR | Fungsi `suspend` + Retrofit; jangan blokir main |
| Menyimpan Context di ViewModel/companion | Memory leak (LeakCanary teriak) | Hanya `@ApplicationContext` via DI, jangan Activity |
| `collectAsState()` biasa untuk Flow | Flow tetap jalan saat app background, boros | `collectAsStateWithLifecycle()` |
| Side effect langsung di body composable | Dipanggil ulang tiap recomposition | `LaunchedEffect(key)` / `remember` |
| Lupa `key` di `items()` LazyColumn | Recomposition boros, animasi item kacau | `items(list, key = { it.id })` |
| State hilang saat rotasi | Form kosong lagi setelah rotate | State di ViewModel / `rememberSaveable` |
| R8/ProGuard release strip model JSON | Response null semua hanya di build release | Rule `-keep` untuk model, atau `@Keep`, atau Moshi codegen |
| `minifyEnabled false` selamanya | APK bengkak, kode mudah direverse | Aktifkan R8 di release + uji build release |
| Minta `POST_NOTIFICATIONS` tanpa runtime request (API 33+) | Notifikasi diam-diam tidak muncul | Runtime permission request di Android 13+ |
| Hardcode `10.0.2.2` vs `localhost` | API lokal tidak terjangkau dari emulator | Emulator memakai `10.0.2.2` untuk host machine |
| Cleartext HTTP di API 28+ | `CLEARTEXT communication not permitted` | HTTPS; untuk dev lokal pakai `networkSecurityConfig` |
