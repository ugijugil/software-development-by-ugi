# React Native

Target: **React Native 0.75+ (New Architecture)**, **TypeScript wajib**. Keputusan pertama: **Expo vs bare**. Default skill ini: **Expo (SDK 51+)** — tooling, build (EAS), dan update OTA jauh lebih sederhana; pilih bare React Native CLI hanya jika proyek butuh native module yang tidak didukung Expo atau pengguna memintanya. Stack default: **Expo Router** (atau React Navigation di bare), **TanStack Query** untuk server state, **Zustand** untuk client state, **MMKV / expo-secure-store** untuk storage.

## Daftar Isi
1. Keputusan Expo vs Bare
2. Struktur Proyek & package.json
3. API Layer + TanStack Query
4. Screen (loading/error/empty/data) + FlatList
5. Navigasi (Expo Router)
6. Client State (Zustand) & Storage
7. Konfigurasi Environment
8. Tabel Gotcha

## 1. Keputusan Expo vs Bare

| Kondisi | Pilihan |
|---|---|
| Proyek baru, kebutuhan umum (API, kamera, lokasi, push, maps) | **Expo** — semua ada modulnya |
| Butuh SDK native khusus tanpa config plugin / modifikasi native build dalam | **Bare (RN CLI)** atau Expo prebuild |
| Tim ingin build di cloud tanpa Xcode/Android Studio lokal | **Expo + EAS Build** |

Catatan: Expo modern bisa memakai hampir semua native module via `expo prebuild` (development build) — "Expo tidak bisa native module" adalah informasi usang.

## 2. Struktur Proyek & package.json

```
app/                      # Expo Router: file = route
├── _layout.tsx           # root layout + provider
├── index.tsx             # daftar produk
└── products/[id].tsx     # detail produk
src/
├── api/client.ts
├── api/products.ts
├── hooks/useProducts.ts
├── store/useSettings.ts  # Zustand
└── components/
```

```json
{
  "dependencies": {
    "expo": "~51.0.0",
    "expo-router": "~3.5.0",
    "expo-secure-store": "~13.0.0",
    "react": "18.2.0",
    "react-native": "0.74.5",
    "@tanstack/react-query": "^5.56.2",
    "zustand": "^4.5.5",
    "react-native-mmkv": "^2.12.2"
  },
  "devDependencies": {
    "typescript": "~5.3.3",
    "@types/react": "~18.2.79"
  }
}
```

## 3. API Layer + TanStack Query

```typescript
// src/api/client.ts
const BASE_URL = process.env.EXPO_PUBLIC_API_URL ?? 'https://api.example.com';

export class ApiError extends Error {
  constructor(public status: number, message: string) {
    super(message);
  }
}

export async function apiGet<T>(path: string): Promise<T> {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 15_000);
  try {
    const res = await fetch(`${BASE_URL}${path}`, { signal: controller.signal });
    if (!res.ok) {
      if (res.status === 401) throw new ApiError(401, 'Sesi berakhir, silakan login ulang');
      throw new ApiError(res.status, `Server bermasalah (${res.status})`);
    }
    return (await res.json()) as T;
  } catch (e) {
    if (e instanceof ApiError) throw e;
    throw new ApiError(0, 'Tidak ada koneksi internet');
  } finally {
    clearTimeout(timeout);
  }
}

// src/api/products.ts
export type Product = { id: number; nama: string; harga: number };

export const fetchProducts = () =>
  apiGet<{ data: Product[] }>('/api/v1/products?page=1&limit=20').then(r => r.data);

// src/hooks/useProducts.ts
import { useQuery } from '@tanstack/react-query';
import { fetchProducts } from '../api/products';

export const useProducts = () =>
  useQuery({ queryKey: ['products'], queryFn: fetchProducts });
```

TanStack Query menangani loading/error/refetch/cache/dedup otomatis — JANGAN tulis `useEffect + useState + fetch` manual untuk data server; itu sumber bug klasik (race condition, tidak ada cancel, tidak ada retry).

## 4. Screen + FlatList

```tsx
// app/index.tsx
import { View, Text, FlatList, ActivityIndicator, Pressable, RefreshControl } from 'react-native';
import { Link } from 'expo-router';
import { useProducts } from '../src/hooks/useProducts';

export default function ProductListScreen() {
  const { data, isPending, isError, error, refetch, isRefetching } = useProducts();

  if (isPending) {
    return <View style={center}><ActivityIndicator size="large" /></View>;
  }
  if (isError) {
    return (
      <View style={center}>
        <Text>{error.message}</Text>
        <Pressable onPress={() => refetch()} style={{ marginTop: 8 }}>
          <Text style={{ color: '#155F82', fontWeight: 'bold' }}>Coba Lagi</Text>
        </Pressable>
      </View>
    );
  }
  if (!data || data.length === 0) {
    return <View style={center}><Text>Belum ada produk</Text></View>;
  }
  return (
    <FlatList
      data={data}
      keyExtractor={item => String(item.id)}
      refreshControl={<RefreshControl refreshing={isRefetching} onRefresh={refetch} />}
      renderItem={({ item }) => (
        <Link href={`/products/${item.id}`} asChild>
          <Pressable style={{ padding: 16 }}>
            <Text style={{ fontWeight: '600' }}>{item.nama}</Text>
            <Text style={{ color: '#666' }}>Rp {item.harga}</Text>
          </Pressable>
        </Link>
      )}
    />
  );
}

const center = { flex: 1, justifyContent: 'center', alignItems: 'center' } as const;
```

`FlatList` (atau `FlashList` dari Shopify untuk list sangat panjang) — JANGAN `ScrollView` + `.map()` untuk data yang bisa tumbuh.

## 5. Navigasi (Expo Router)

File di folder `app/` otomatis menjadi route (`app/products/[id].tsx` → `/products/123`). Root layout memasang provider:

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();

export default function RootLayout() {
  return (
    <QueryClientProvider client={queryClient}>
      <Stack screenOptions={{ headerTitle: 'Produk' }} />
    </QueryClientProvider>
  );
}

// app/products/[id].tsx — ambil parameter
import { useLocalSearchParams } from 'expo-router';
const { id } = useLocalSearchParams<{ id: string }>();
```

Bare project → **React Navigation** (`@react-navigation/native-stack`) dengan tipe param list TypeScript.

## 6. Client State (Zustand) & Storage

```typescript
// src/store/useSettings.ts — hanya untuk CLIENT state (tema, draft form),
// BUKAN untuk data server (itu tugas TanStack Query)
import { create } from 'zustand';

type Settings = {
  darkMode: boolean;
  toggleDarkMode: () => void;
};

export const useSettings = create<Settings>(set => ({
  darkMode: false,
  toggleDarkMode: () => set(s => ({ darkMode: !s.darkMode })),
}));
```

| Kebutuhan | Pakai |
|---|---|
| Preferensi non-sensitif, cache kecil | `react-native-mmkv` (jauh lebih cepat dari AsyncStorage) |
| Token / kredensial | `expo-secure-store` / `react-native-keychain` |
| Data server | Cache TanStack Query (+ persister MMKV bila perlu offline) |

## 7. Konfigurasi Environment

Expo: variabel berawalan `EXPO_PUBLIC_` di `.env` otomatis tersedia di `process.env` — tapi nilainya TERTANAM di bundle JS (bisa diekstrak). Hanya untuk konfigurasi non-rahasia (base URL). Secret sejati → backend. `.env` masuk `.gitignore`, sediakan `.env.example`.

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| `useEffect` + fetch manual untuk data server | Race condition, state basi, tidak ada retry | TanStack Query |
| `ScrollView` + `.map()` untuk list panjang | Jank, memori bengkak | `FlatList` / `FlashList` |
| Inline function/object berat di `renderItem` tanpa memo | Re-render semua row tiap update | `React.memo` pada row + `useCallback` |
| Update state setelah unmount | Warning memory leak | TanStack Query/abort controller; hindari setState di async manual |
| Teks di luar `<Text>` | Crash "Text strings must be rendered within a <Text> component" | Selalu bungkus string dengan `<Text>` |
| Token di AsyncStorage | Terbaca plaintext | `expo-secure-store` / Keychain |
| Mengakses `localhost` dari device fisik | Connection refused | IP LAN mesin dev; emulator Android `10.0.2.2` |
| Style angka di properti yang butuh string (atau sebaliknya) | Silent fail / crash native | TypeScript ketat + `StyleSheet.create` |
| Lupa `keyExtractor` di FlatList | Warning + diff list tidak efisien | `keyExtractor={item => String(item.id)}` |
| Bundel gambar resolusi penuh dari URL | Lambat & boros memori | `expo-image` (caching + placeholder) |
| Menaruh secret di `EXPO_PUBLIC_*` | Terekstrak dari bundle | Hanya konfigurasi publik; secret di backend |
| Logika native ditulis padahal Expo Go dipakai | Module not found saat runtime | `expo prebuild` + development build |
