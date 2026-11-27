# iOS Native — Swift + SwiftUI

Target: **Swift 5.10+ (siap Swift 6)**, **SwiftUI**, minimum **iOS 16** (pakai iOS 17+ bila boleh, agar dapat `@Observable`). Default skill ini: **SwiftUI** untuk UI baru (bukan UIKit), **MVVM dengan `@Observable`** (fallback `ObservableObject` untuk iOS 16), **URLSession + async/await** untuk network (tanpa Alamofire kecuali diminta), **SwiftData** untuk DB lokal (fallback Core Data bila minimum < iOS 17), **Keychain** untuk data sensitif.

## Daftar Isi
1. Struktur Proyek
2. Model + API Client (URLSession async/await)
3. ViewModel `@Observable` + UI State
4. View SwiftUI (loading/error/empty/success)
5. Navigasi (NavigationStack)
6. SwiftData (persistensi lokal)
7. Keychain & Konfigurasi
8. Tabel Gotcha

## 1. Struktur Proyek

```
App/
├── AppMain.swift               # @main App
├── Core/
│   ├── APIClient.swift
│   ├── APIError.swift
│   └── KeychainHelper.swift
├── Features/Products/
│   ├── Product.swift           # model
│   ├── ProductRepository.swift
│   ├── ProductListViewModel.swift
│   ├── ProductListView.swift
│   └── ProductDetailView.swift
└── Resources/
```

Dependensi eksternal via **Swift Package Manager** (File → Add Package). Untuk kebutuhan standar (network, JSON, Keychain) TIDAK perlu package pihak ketiga — stdlib + Foundation cukup.

## 2. Model + API Client

```swift
// Features/Products/Product.swift
struct Product: Identifiable, Codable, Hashable {
    let id: Int
    let nama: String
    let harga: Double
}

// Core/APIError.swift
enum APIError: LocalizedError {
    case tidakAdaKoneksi
    case server(Int)
    case sesiHabis
    case decoding

    var errorDescription: String? {
        switch self {
        case .tidakAdaKoneksi: "Tidak ada koneksi internet"
        case .server(let code): "Server bermasalah (\(code))"
        case .sesiHabis: "Sesi berakhir, silakan login ulang"
        case .decoding: "Format data tidak dikenali"
        }
    }
}

// Core/APIClient.swift
struct APIClient {
    let baseURL: URL
    let session: URLSession = {
        let cfg = URLSessionConfiguration.default
        cfg.timeoutIntervalForRequest = 15
        return URLSession(configuration: cfg)
    }()

    func get<T: Decodable>(_ path: String) async throws -> T {
        let url = baseURL.appending(path: path)
        do {
            let (data, response) = try await session.data(from: url)
            guard let http = response as? HTTPURLResponse else { throw APIError.decoding }
            switch http.statusCode {
            case 200...299:
                do { return try JSONDecoder().decode(T.self, from: data) }
                catch { throw APIError.decoding }
            case 401: throw APIError.sesiHabis
            default: throw APIError.server(http.statusCode)
            }
        } catch let e as APIError { throw e }
        catch { throw APIError.tidakAdaKoneksi }
    }
}
```

## 3. ViewModel `@Observable` + UI State

```swift
// Features/Products/ProductListViewModel.swift
enum ProductListState {
    case loading
    case success([Product])
    case error(String)
    case empty
}

@Observable
@MainActor
final class ProductListViewModel {
    private(set) var state: ProductListState = .loading
    private let repository: ProductRepository

    init(repository: ProductRepository = ProductRepository()) {
        self.repository = repository
    }

    func load() async {
        state = .loading
        do {
            let products = try await repository.fetchProducts()
            state = products.isEmpty ? .empty : .success(products)
        } catch {
            state = .error(error.localizedDescription)
        }
    }
}
```

`@MainActor` di ViewModel memastikan semua mutasi state terjadi di main thread — wajib, karena SwiftUI hanya boleh diupdate dari main. Untuk iOS 16: ganti `@Observable` dengan `final class ...: ObservableObject` + `@Published private(set) var state`.

## 4. View SwiftUI

```swift
// Features/Products/ProductListView.swift
struct ProductListView: View {
    @State private var viewModel = ProductListViewModel()

    var body: some View {
        Group {
            switch viewModel.state {
            case .loading:
                ProgressView("Memuat...")
            case .error(let message):
                ContentUnavailableView {
                    Label("Terjadi Kesalahan", systemImage: "wifi.exclamationmark")
                } description: { Text(message) } actions: {
                    Button("Coba Lagi") { Task { await viewModel.load() } }
                }
            case .empty:
                ContentUnavailableView("Belum ada produk", systemImage: "tray")
            case .success(let products):
                List(products) { product in
                    NavigationLink(value: product) {
                        VStack(alignment: .leading) {
                            Text(product.nama)
                            Text("Rp \(product.harga, specifier: "%.0f")")
                                .font(.caption).foregroundStyle(.secondary)
                        }
                    }
                }
                .refreshable { await viewModel.load() }
            }
        }
        .navigationTitle("Produk")
        .task { await viewModel.load() }
    }
}
```

`.task {}` otomatis membatalkan pekerjaan saat view hilang — pakai ini, bukan `onAppear + Task {}` manual. `List` sudah virtualized (lazy) secara bawaan.

## 5. Navigasi (NavigationStack)

```swift
struct RootView: View {
    var body: some View {
        NavigationStack {
            ProductListView()
                .navigationDestination(for: Product.self) { product in
                    ProductDetailView(product: product)
                }
        }
    }
}
```

`NavigationStack` + `navigationDestination(for:)` = navigasi type-safe & mendukung deep link (path bisa dimanipulasi programatik). JANGAN pakai `NavigationView` (deprecated).

## 6. SwiftData (iOS 17+)

```swift
@Model
final class CachedProduct {
    @Attribute(.unique) var id: Int
    var nama: String
    var harga: Double
    init(id: Int, nama: String, harga: Double) {
        self.id = id; self.nama = nama; self.harga = harga
    }
}

// Di App: .modelContainer(for: CachedProduct.self)
// Di View: @Query(sort: \CachedProduct.nama) var cached: [CachedProduct]
//          @Environment(\.modelContext) var context
```

Minimum iOS 16 atau butuh kontrol migrasi kompleks → Core Data. Data sederhana non-relasional (preferensi) → `UserDefaults` / `@AppStorage`, TIDAK untuk token.

## 7. Keychain & Konfigurasi

- Token/kredensial → **Keychain** (`SecItemAdd`/`SecItemCopyMatching`) — kode helper lengkap di `cross-cutting.md`.
- Base URL & konfigurasi per environment → file **`.xcconfig`** (Debug.xcconfig / Release.xcconfig) dibaca via `Bundle.main.infoDictionary`, bukan hardcode di Swift.
- HTTP non-TLS diblokir **App Transport Security** — hanya boleh exception untuk dev, jangan `NSAllowsArbitraryLoads` di release.

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Update state dari background thread | Crash / warning "Publishing changes from background threads" | `@MainActor` di ViewModel |
| Retain cycle di closure (`self` kuat) | Memori naik, deinit tak terpanggil | `[weak self]` di closure yang disimpan; async/await umumnya aman |
| `NavigationView` untuk kode baru | Deprecated, perilaku aneh di iPad | `NavigationStack` / `NavigationSplitView` |
| `onAppear { Task { ... } }` | Task tidak dibatalkan saat view hilang | `.task {}` modifier |
| Data model tidak `Codable`-compatible dengan JSON server (snake_case) | Field nil semua | `keyDecodingStrategy = .convertFromSnakeCase` atau `CodingKeys` |
| Lupa `Info.plist` usage description (kamera, lokasi, foto) | App crash saat minta permission | `NSCameraUsageDescription` dkk wajib ada |
| Memakai `@State` untuk object reference (iOS 16 pattern lama) | View tidak update | iOS 17: `@Observable` + `@State`; iOS 16: `@StateObject` |
| ATS memblokir API dev `http://` | Request gagal diam-diam di device | HTTPS, atau exception domain spesifik hanya untuk Debug |
| Force unwrap (`!`) pada data jaringan | Crash produksi | `guard let` / optional chaining + error state |
| Menyimpan token di UserDefaults | Terbaca dari backup/jailbreak | Keychain |
