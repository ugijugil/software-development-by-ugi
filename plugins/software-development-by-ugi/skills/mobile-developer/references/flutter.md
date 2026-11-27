# Flutter

Target: **Flutter 3.24+ / Dart 3.5+**. Default skill ini: **Riverpod 2 (flutter_riverpod + AsyncValue)** untuk state management, **go_router** untuk navigasi, **dio** untuk network, **drift** untuk DB relasional lokal (atau `shared_preferences` untuk preferensi ringan), **flutter_secure_storage** untuk token. Jika pengguna sudah pakai Provider/BLoC/GetX → ikuti pilihan pengguna, jangan migrasi paksa.

## Daftar Isi
1. Struktur Proyek & pubspec
2. Model + API Client (dio)
3. Repository + Provider Riverpod
4. Screen (AsyncValue: loading/error/empty/data)
5. Navigasi (go_router)
6. Penyimpanan Lokal & Secure Storage
7. Konfigurasi Environment (dart-define)
8. Tabel Gotcha

## 1. Struktur Proyek & pubspec

```
lib/
├── main.dart
├── core/
│   ├── api_client.dart
│   └── router.dart
└── features/products/
    ├── product.dart              # model
    ├── product_repository.dart
    ├── product_providers.dart    # Riverpod providers
    ├── product_list_screen.dart
    └── product_detail_screen.dart
```

```yaml
# pubspec.yaml (bagian dependensi)
environment:
  sdk: ^3.5.0

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.1
  go_router: ^14.2.7
  dio: ^5.7.0
  flutter_secure_storage: ^9.2.2
  shared_preferences: ^2.3.2
  cached_network_image: ^3.4.1
```

## 2. Model + API Client (dio)

```dart
// features/products/product.dart
class Product {
  final int id;
  final String nama;
  final double harga;

  const Product({required this.id, required this.nama, required this.harga});

  factory Product.fromJson(Map<String, dynamic> json) => Product(
        id: json['id'] as int,
        nama: json['nama'] as String,
        harga: (json['harga'] as num).toDouble(),
      );
}

// core/api_client.dart
import 'package:dio/dio.dart';

class ApiClient {
  final Dio dio;

  ApiClient({required String baseUrl})
      : dio = Dio(BaseOptions(
          baseUrl: baseUrl,
          connectTimeout: const Duration(seconds: 15),
          receiveTimeout: const Duration(seconds: 15),
        ));
}

/// Ubah DioException menjadi pesan yang bisa dimengerti pengguna.
String pesanError(Object error) {
  if (error is DioException) {
    switch (error.type) {
      case DioExceptionType.connectionTimeout:
      case DioExceptionType.receiveTimeout:
      case DioExceptionType.connectionError:
        return 'Tidak ada koneksi internet';
      case DioExceptionType.badResponse:
        final code = error.response?.statusCode ?? 0;
        if (code == 401) return 'Sesi berakhir, silakan login ulang';
        return 'Server bermasalah ($code)';
      default:
        return 'Terjadi kesalahan jaringan';
    }
  }
  return 'Terjadi kesalahan';
}
```

## 3. Repository + Provider Riverpod

```dart
// features/products/product_repository.dart
class ProductRepository {
  final ApiClient client;
  ProductRepository(this.client);

  Future<List<Product>> getProducts({int page = 1, int limit = 20}) async {
    final res = await client.dio
        .get('/api/v1/products', queryParameters: {'page': page, 'limit': limit});
    final data = res.data['data'] as List<dynamic>;
    return data.map((e) => Product.fromJson(e as Map<String, dynamic>)).toList();
  }
}

// features/products/product_providers.dart
final apiClientProvider = Provider<ApiClient>((ref) {
  const baseUrl = String.fromEnvironment('BASE_URL',
      defaultValue: 'https://api.example.com');
  return ApiClient(baseUrl: baseUrl);
});

final productRepositoryProvider =
    Provider<ProductRepository>((ref) => ProductRepository(ref.watch(apiClientProvider)));

final productListProvider = FutureProvider<List<Product>>((ref) {
  return ref.watch(productRepositoryProvider).getProducts();
});
```

`FutureProvider` otomatis memberikan `AsyncValue` = state loading/error/data dalam satu tipe — TIDAK perlu boolean `isLoading` manual. Untuk state yang bisa dimutasi (form, tambah/hapus item) pakai `AsyncNotifierProvider`.

## 4. Screen

```dart
// features/products/product_list_screen.dart
class ProductListScreen extends ConsumerWidget {
  const ProductListScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final asyncProducts = ref.watch(productListProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Produk')),
      body: asyncProducts.when(
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (err, _) => Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(pesanError(err)),
              const SizedBox(height: 8),
              FilledButton(
                onPressed: () => ref.invalidate(productListProvider),
                child: const Text('Coba Lagi'),
              ),
            ],
          ),
        ),
        data: (products) {
          if (products.isEmpty) {
            return const Center(child: Text('Belum ada produk'));
          }
          return RefreshIndicator(
            onRefresh: () => ref.refresh(productListProvider.future),
            child: ListView.builder(
              itemCount: products.length,
              itemBuilder: (context, i) {
                final p = products[i];
                return ListTile(
                  title: Text(p.nama),
                  subtitle: Text('Rp ${p.harga.toStringAsFixed(0)}'),
                  onTap: () => context.go('/products/${p.id}'),
                );
              },
            ),
          );
        },
      ),
    );
  }
}
```

`ListView.builder` (bukan `Column` + loop / `ListView(children: ...)`) untuk list yang bisa panjang — hanya widget yang terlihat yang dibangun.

## 5. Navigasi (go_router)

```dart
// core/router.dart
final router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const ProductListScreen(),
      routes: [
        GoRoute(
          path: 'products/:id',
          builder: (context, state) {
            final id = int.parse(state.pathParameters['id']!);
            return ProductDetailScreen(productId: id);
          },
        ),
      ],
    ),
  ],
);

// main.dart
void main() {
  runApp(const ProviderScope(child: MyApp()));
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) =>
      MaterialApp.router(routerConfig: router);
}
```

go_router = URL-based → deep link Android/iOS otomatis terpetakan ke route yang sama.

## 6. Penyimpanan Lokal & Secure Storage

| Kebutuhan | Pakai |
|---|---|
| Preferensi ringan (tema, flag onboarding) | `shared_preferences` |
| Token / kredensial | `flutter_secure_storage` (Keystore/Keychain di baliknya) |
| Data relasional / query kompleks / offline cache besar | `drift` (SQLite type-safe) |
| Objek key-value cepat tanpa relasi | `hive_ce` |

```dart
const storage = FlutterSecureStorage();
await storage.write(key: 'access_token', value: token);
final token = await storage.read(key: 'access_token');
```

## 7. Konfigurasi Environment

Jalankan dengan `--dart-define` — jangan hardcode base URL/key:

```bash
flutter run --dart-define=BASE_URL=https://api-dev.example.com
flutter build apk --release --dart-define=BASE_URL=https://api.example.com
```

Dibaca via `String.fromEnvironment('BASE_URL')`. Ingat: nilai ini tetap tertanam di binary — secret sejati harus tinggal di backend.

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Pakai `BuildContext` setelah `await` | Crash "deactivated widget" / lint `use_build_context_synchronously` | Cek `context.mounted` setelah await, atau ambil yang dibutuhkan sebelum await |
| `setState` setelah widget dispose | Exception "setState() called after dispose()" | Cek `mounted`; atau pindah ke Riverpod (aman otomatis) |
| `Column` + `for` untuk list panjang | Jank, memori bengkak | `ListView.builder` / `SliverList` |
| Pekerjaan berat (parsing JSON besar) di main isolate | UI freeze | `compute()` / `Isolate.run()` |
| `ref.watch` di dalam callback (onPressed) | Rebuild loop / nilai basi | `ref.read` di callback, `ref.watch` di build |
| Lupa `ProviderScope` di root | Error "No ProviderScope found" | Bungkus `runApp(ProviderScope(child: ...))` |
| `Image.network` polos untuk banyak gambar | Tidak ada cache, boros kuota | `cached_network_image` |
| Rasio widget rebuild besar karena state global | Semua screen rebuild tiap perubahan kecil | Provider granular per fitur, `select()` |
| Versi dependensi `any` di pubspec | Build tiba-tiba pecah saat upgrade | Versi caret eksplisit `^x.y.z` |
| Android emulator akses `localhost` | Connection refused | Pakai `10.0.2.2`; iOS simulator boleh `localhost` |
| Lupa permission internet di release Android | Hanya gagal di release | `<uses-permission android:name="android.permission.INTERNET"/>` (profile/release manifest) |
