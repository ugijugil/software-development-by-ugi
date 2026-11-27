# Golang

Target versi: **Go 1.22+**. Sejak 1.22, `net/http` bawaan sudah mendukung method + path parameter di routing (`GET /products/{id}`) — untuk API sederhana TIDAK perlu framework. Default skill ini: **stdlib `net/http`**; pakai **Gin** atau **Echo** hanya jika pengguna memintanya atau proyek butuh banyak middleware siap pakai.

## Daftar Isi
1. Setup & Struktur Proyek
2. Pattern Router + Handler (stdlib 1.22)
3. Validasi & Response Helper
4. Service & Repository (database/sql + pgx)
5. Middleware (logging, auth, recover)
6. Konfigurasi & Graceful Shutdown
7. Testing Minimal
8. Tabel Gotcha

## 1. Setup & Struktur Proyek

```
myapp/
├── go.mod
├── cmd/api/main.go            # wiring & start server
└── internal/
    ├── handler/product.go     # HTTP layer
    ├── service/product.go     # logika bisnis
    ├── repository/product.go  # akses DB
    ├── model/product.go       # struct domain
    └── httputil/response.go   # helper response JSON
```

`internal/` = tidak bisa diimpor proyek lain (enforcement Go). Dependensi minimum: `github.com/jackc/pgx/v5` (driver PostgreSQL). Error handling Go = nilai `error` yang dikembalikan — SELALU diperiksa, tidak pernah `_` kecuali benar-benar disengaja dan diberi komentar.

## 2. Pattern Router + Handler (stdlib 1.22)

```go
// cmd/api/main.go (inti)
mux := http.NewServeMux()
mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
    httputil.JSON(w, http.StatusOK, map[string]string{"status": "UP"})
})
mux.HandleFunc("GET /api/v1/products", productHandler.List)
mux.HandleFunc("GET /api/v1/products/{id}", productHandler.Detail)
mux.HandleFunc("POST /api/v1/products", productHandler.Create)

handler := middleware.Recover(middleware.Logging(mux))
```

```go
// internal/handler/product.go
type ProductHandler struct{ svc *service.ProductService }

func NewProductHandler(svc *service.ProductService) *ProductHandler {
    return &ProductHandler{svc: svc}
}

func (h *ProductHandler) Detail(w http.ResponseWriter, r *http.Request) {
    id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
    if err != nil {
        httputil.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "ID harus angka")
        return
    }
    p, err := h.svc.FindByID(r.Context(), id)
    if errors.Is(err, service.ErrNotFound) {
        httputil.Error(w, http.StatusNotFound, "NOT_FOUND", "Produk tidak ditemukan")
        return
    }
    if err != nil {
        httputil.Internal(w, err)
        return
    }
    httputil.JSON(w, http.StatusOK, p)
}

func (h *ProductHandler) Create(w http.ResponseWriter, r *http.Request) {
    var req struct {
        Nama  string  `json:"nama"`
        Harga float64 `json:"harga"`
    }
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        httputil.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "Body JSON tidak valid")
        return
    }
    if strings.TrimSpace(req.Nama) == "" || req.Harga <= 0 {
        httputil.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "Nama wajib diisi dan harga harus positif")
        return
    }
    p, err := h.svc.Create(r.Context(), req.Nama, req.Harga)
    if err != nil {
        httputil.Internal(w, err)
        return
    }
    httputil.JSON(w, http.StatusCreated, p)
}
```

Selalu teruskan `r.Context()` ke service → repository → query DB, agar query batal otomatis ketika client memutus koneksi.

## 3. Validasi & Response Helper

```go
// internal/httputil/response.go
package httputil

func JSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(map[string]any{"success": true, "data": data})
}

func Error(w http.ResponseWriter, status int, code, message string) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(map[string]any{
        "success": false,
        "error":   map[string]string{"code": code, "message": message},
    })
}

func Internal(w http.ResponseWriter, err error) {
    slog.Error("internal error", "err", err) // detail hanya ke log
    Error(w, http.StatusInternalServerError, "INTERNAL_ERROR", "Terjadi kesalahan internal")
}
```

Validasi kompleks (banyak field/aturan) → library `github.com/go-playground/validator/v10` dengan struct tag. Untuk ≤ 3 field, validasi manual seperti contoh di atas lebih jelas.

## 4. Service & Repository (pgx)

```go
// internal/service/product.go
var ErrNotFound = errors.New("tidak ditemukan")

type ProductService struct{ repo *repository.ProductRepository }

func (s *ProductService) FindByID(ctx context.Context, id int64) (*model.Product, error) {
    p, err := s.repo.FindByID(ctx, id)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, ErrNotFound
        }
        return nil, fmt.Errorf("service.FindByID: %w", err) // bungkus dengan konteks
    }
    return p, nil
}
```

```go
// internal/repository/product.go — parameter pgx = $1, $2, ...
type ProductRepository struct{ db *pgxpool.Pool }

func (r *ProductRepository) FindByID(ctx context.Context, id int64) (*model.Product, error) {
    var p model.Product
    err := r.db.QueryRow(ctx,
        `SELECT id, nama, harga, created_at FROM products WHERE id = $1`, id).
        Scan(&p.ID, &p.Nama, &p.Harga, &p.CreatedAt)
    if err != nil {
        return nil, err
    }
    return &p, nil
}

func (r *ProductRepository) List(ctx context.Context, limit, offset int) ([]model.Product, error) {
    rows, err := r.db.Query(ctx,
        `SELECT id, nama, harga, created_at FROM products ORDER BY id LIMIT $1 OFFSET $2`, limit, offset)
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    return pgx.CollectRows(rows, pgx.RowToStructByName[model.Product])
}
```

Pool: `pgxpool.New(ctx, os.Getenv("DATABASE_URL"))` — dibuat sekali di `main`, dioper turun. Transaksi: `pgx.BeginFunc(ctx, db, func(tx pgx.Tx) error { ... })` — rollback otomatis jika return error.

## 5. Middleware (logging, auth, recover)

```go
// Setup di main: slog.SetDefault(slog.New(slog.NewJSONHandler(os.Stdout, nil)).
//     With("service", "nama-app", "app_version", cmp.Or(os.Getenv("APP_VERSION"), "dev")))

type statusWriter struct {
    http.ResponseWriter
    status int
}

func (w *statusWriter) WriteHeader(code int) { w.status = code; w.ResponseWriter.WriteHeader(code) }

func Logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        reqID := r.Header.Get("X-Request-ID")
        if reqID == "" {
            reqID = uuid.NewString() // github.com/google/uuid
        }
        w.Header().Set("X-Request-ID", reqID)
        sw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
        // simpan logger ber-request_id ke context agar dipakai handler/service
        logger := slog.Default().With("request_id", reqID)
        next.ServeHTTP(sw, r.WithContext(context.WithValue(r.Context(), loggerKey, logger)))
        logger.Info("request completed",
            "method", r.Method, "path", r.URL.Path, "status", sw.status,
            "duration_ms", time.Since(start).Milliseconds(),
            "user_agent", r.UserAgent())
    })
}

func Recover(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                slog.Error("panic", "err", rec)
                httputil.Error(w, http.StatusInternalServerError, "INTERNAL_ERROR", "Terjadi kesalahan internal")
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

Auth JWT: library `github.com/golang-jwt/jwt/v5`. Middleware membaca `Authorization: Bearer`, `jwt.Parse` dengan keyfunc yang memverifikasi method signing (`token.Method.(*jwt.SigningMethodHMAC)` — wajib dicek, jangan terima alg apa pun), lalu simpan claims ke context: `context.WithValue(r.Context(), userKey, claims)`.

## 6. Konfigurasi & Graceful Shutdown

```go
func main() {
    port := cmp.Or(os.Getenv("PORT"), "8080")
    // ... wiring pool, repo, service, handler, mux ...

    srv := &http.Server{
        Addr:              ":" + port,
        Handler:           handler,
        ReadHeaderTimeout: 5 * time.Second, // wajib — tanpa ini rentan slowloris
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            slog.Error("server gagal", "err", err)
            os.Exit(1)
        }
    }()

    stop := make(chan os.Signal, 1)
    signal.Notify(stop, os.Interrupt, syscall.SIGTERM)
    <-stop

    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    srv.Shutdown(ctx)
    pool.Close()
}
```

## 7. Testing Minimal

```go
func TestCreate_NamaKosong_Mengembalikan400(t *testing.T) {
    h := NewProductHandler(service.New(nil)) // atau mock sesuai kebutuhan
    req := httptest.NewRequest(http.MethodPost, "/api/v1/products",
        strings.NewReader(`{"nama":"","harga":100}`))
    rec := httptest.NewRecorder()

    h.Create(rec, req)

    if rec.Code != http.StatusBadRequest {
        t.Fatalf("harap 400, dapat %d", rec.Code)
    }
}
```

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Error diabaikan (`_`) | Bug diam-diam | Selalu periksa `if err != nil` |
| Lupa `return` setelah menulis error response | "superfluous WriteHeader", response ganda | `return` setelah tiap `httputil.Error` |
| Variabel loop ditangkap goroutine (Go <1.22) | Semua goroutine memakai nilai terakhir | Go 1.22+ aman; atau shadow `v := v` |
| `defer rows.Close()` lupa | Kebocoran koneksi pool | Selalu defer setelah `Query` sukses |
| `http.Server` tanpa timeout | Rentan slowloris | Set `ReadHeaderTimeout` minimal |
| Context tidak dioper ke query | Query jalan terus setelah client putus | Teruskan `r.Context()` sampai DB |
| JWT `Parse` tanpa cek signing method | Bypass auth via `alg: none`/RS→HS | Validasi `token.Method` di keyfunc |
| Struct JSON tanpa tag | Field jadi PascalCase di output | Selalu beri tag `json:"snake_case"` |
