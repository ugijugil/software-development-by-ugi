# PHP

Target: **PHP 8.2+**. Pilihan framework:

| Sinyal | Pilihan |
|---|---|
| Default / aplikasi lengkap / tim butuh produktivitas | **Laravel 11** |
| API mikro sangat ringan / hosting terbatas / tanpa magic | **Slim 4** |
| PHP polos tanpa framework diminta eksplisit | PDO + struktur manual (pola Slim tetap jadi acuan) |

Bagian utama memakai Laravel; bagian 7 merangkum Slim. Apa pun pilihannya: akses DB SELALU lewat Eloquent/Query Builder/PDO prepared statement — `mysqli_query` dengan string rakitan dilarang.

## Daftar Isi
1. Setup & Struktur (Laravel)
2. Routing + Controller
3. Validasi (Form Request)
4. Model & Query (Eloquent)
5. Response Konsisten & Error Handling
6. Auth (Sanctum) & Konfigurasi
7. Slim 4 Ringkas
8. Tabel Gotcha

## 1. Setup & Struktur (Laravel)

`composer create-project laravel/laravel myapp` lalu `php artisan install:api` (Laravel 11 — mengaktifkan `routes/api.php` + Sanctum). File yang disentuh untuk satu resource:

```
routes/api.php
app/Http/Controllers/ProductController.php
app/Http/Requests/StoreProductRequest.php
app/Http/Resources/ProductResource.php
app/Models/Product.php
database/migrations/xxxx_create_products_table.php
```

Migrasi WAJIB dibuat untuk setiap tabel — jangan menyuruh pengguna membuat tabel manual di DB.

## 2. Routing + Controller

```php
// routes/api.php
use App\Http\Controllers\ProductController;

Route::get('/health', fn () => response()->json(['status' => 'UP']));
Route::apiResource('products', ProductController::class); // otomatis prefix /api
```

```php
// app/Http/Controllers/ProductController.php
namespace App\Http\Controllers;

use App\Http\Requests\StoreProductRequest;
use App\Http\Resources\ProductResource;
use App\Models\Product;

class ProductController extends Controller
{
    public function index()
    {
        $products = Product::orderBy('id')->paginate(request()->integer('limit', 20));
        return ProductResource::collection($products); // meta pagination otomatis
    }

    public function show(Product $product) // route model binding → 404 otomatis
    {
        return new ProductResource($product);
    }

    public function store(StoreProductRequest $request)
    {
        $product = Product::create($request->validated());
        return (new ProductResource($product))->response()->setStatusCode(201);
    }

    public function update(StoreProductRequest $request, Product $product)
    {
        $product->update($request->validated());
        return new ProductResource($product);
    }

    public function destroy(Product $product)
    {
        $product->delete();
        return response()->noContent();
    }
}
```

Logika bisnis kompleks (> sekadar CRUD) → pindahkan ke class Service (`app/Services/ProductService.php`) yang di-inject via constructor; controller tetap tipis.

## 3. Validasi (Form Request)

```php
// app/Http/Requests/StoreProductRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreProductRequest extends FormRequest
{
    public function authorize(): bool { return true; }

    public function rules(): array
    {
        return [
            'nama'  => ['required', 'string', 'max:200'],
            'harga' => ['required', 'numeric', 'gt:0'],
        ];
    }

    public function messages(): array
    {
        return [
            'nama.required' => 'Nama wajib diisi',
            'harga.gt'      => 'Harga harus positif',
        ];
    }
}
```

Request API dengan header `Accept: application/json` otomatis mendapat response 422 + daftar error saat validasi gagal — jangan tulis try-catch validasi manual.

## 4. Model & Query (Eloquent)

```php
// app/Models/Product.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    protected $fillable = ['nama', 'harga'];        // WAJIB — tanpa ini create() melempar MassAssignmentException
    protected $hidden   = [];                        // kolom sensitif (password, token) masuk sini
    protected $casts    = ['harga' => 'decimal:2'];
}
```

Aturan query:
- Relasi yang dipakai di list → eager load: `Product::with('kategori')->paginate()` — mencegah N+1.
- Query kompleks → Query Builder dengan binding: `DB::table('products')->where('harga', '>', $min)` — JANGAN `DB::raw` berisi input user.
- `SELECT` besar untuk proses batch → `chunkById(500, fn($rows) => ...)`, bukan `->get()` semua.

## 5. Response Konsisten & Error Handling

```php
// app/Http/Resources/ProductResource.php
namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class ProductResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id'         => $this->id,
            'nama'       => $this->nama,
            'harga'      => $this->harga,
            'created_at' => $this->created_at,
        ];
    }
}
```

Error handler terpusat (Laravel 11, di `bootstrap/app.php`):

```php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(function (Throwable $e, $request) {
        if (! $request->is('api/*')) return null; // web tetap default

        $status = match (true) {
            $e instanceof \Illuminate\Validation\ValidationException => 422,
            $e instanceof \Symfony\Component\HttpKernel\Exception\NotFoundHttpException,
            $e instanceof \Illuminate\Database\Eloquent\ModelNotFoundException => 404,
            $e instanceof \Illuminate\Auth\AuthenticationException => 401,
            default => 500,
        };

        if ($status === 422) {
            return response()->json(['success' => false, 'error' => [
                'code' => 'VALIDATION_ERROR', 'message' => 'Data tidak valid',
                'details' => $e->errors()]], 422);
        }
        if ($status === 500) {
            report($e); // log lengkap; pesan generik ke client
            return response()->json(['success' => false, 'error' => [
                'code' => 'INTERNAL_ERROR', 'message' => 'Terjadi kesalahan internal']], 500);
        }
        return response()->json(['success' => false, 'error' => [
            'code' => $status === 404 ? 'NOT_FOUND' : 'UNAUTHORIZED',
            'message' => $status === 404 ? 'Resource tidak ditemukan' : 'Tidak terautentikasi']], $status);
    });
})
```

`APP_DEBUG=false` WAJIB di produksi — `true` membocorkan stack trace + query ke publik.

## 6. Auth (Sanctum) & Konfigurasi

Token API: Sanctum (sudah terpasang oleh `install:api`).

```php
// login
$user = User::where('email', $request->email)->first();
if (! $user || ! Hash::check($request->password, $user->password)) {
    return response()->json(['success' => false, 'error' => [
        'code' => 'UNAUTHORIZED', 'message' => 'Kredensial salah']], 401);
}
$token = $user->createToken('api')->plainTextToken;
return response()->json(['success' => true, 'data' => ['token' => $token]]);
```

Proteksi route: `Route::middleware('auth:sanctum')->group(...)`; user aktif = `$request->user()`. Rate limit login: `Route::post('/login', ...)->middleware('throttle:10,1')`.

Konfigurasi: semua via `.env` → dibaca HANYA di file `config/*.php` → kode memakai `config('app.name')`. Memanggil `env()` di luar folder config = nilai kosong saat `config:cache` dijalankan.

## 7. Slim 4 Ringkas

Dependensi: `slim/slim`, `slim/psr7`, `php-di/php-di`. Kerangka:

```php
$app = \Slim\Factory\AppFactory::create();
$app->addBodyParsingMiddleware();
$app->addRoutingMiddleware();
$errorMiddleware = $app->addErrorMiddleware(false, true, true); // displayErrorDetails=false di produksi

$errorMiddleware->setDefaultErrorHandler(function ($request, Throwable $e) {
    $response = new \Slim\Psr7\Response();
    $status = $e instanceof \Slim\Exception\HttpNotFoundException ? 404 : 500;
    if ($status === 500) error_log((string) $e);
    $response->getBody()->write(json_encode(['success' => false, 'error' => [
        'code' => $status === 404 ? 'NOT_FOUND' : 'INTERNAL_ERROR',
        'message' => $status === 404 ? 'Tidak ditemukan' : 'Terjadi kesalahan internal']]));
    return $response->withHeader('Content-Type', 'application/json')->withStatus($status);
});

$app->get('/health', function ($req, $res) {
    $res->getBody()->write(json_encode(['status' => 'UP']));
    return $res->withHeader('Content-Type', 'application/json');
});
```

DB di Slim/PHP polos = PDO dengan prepared statement:

```php
$pdo = new PDO(getenv('DATABASE_URL'), null, null, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);
$stmt = $pdo->prepare('SELECT * FROM products WHERE id = :id');
$stmt->execute(['id' => $id]);
$product = $stmt->fetch();
```

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| `$fillable` tidak diisi | `MassAssignmentException` saat `create()` | Deklarasikan `$fillable` di setiap model |
| `APP_DEBUG=true` di produksi | Stack trace + kredensial bocor ke publik | `false` + error handler API JSON |
| `env()` dipanggil di luar config/ | Nilai kosong setelah `config:cache` | Selalu lewat `config()` |
| N+1 pada relasi | Puluhan query per request | `with()` eager loading |
| Kolom sensitif ikut ter-serialize | Password hash muncul di response | `$hidden` di model + API Resource |
| `DB::raw` berisi input user | SQL injection | Binding parameter / Query Builder murni |
| `->get()` untuk jutaan baris | Memori habis | `paginate()` / `chunkById()` |
| Timezone default UTC dikira WIB | Selisih 7 jam di data | Set `APP_TIMEZONE=Asia/Jakarta` secara sadar, konsisten dengan DB |
