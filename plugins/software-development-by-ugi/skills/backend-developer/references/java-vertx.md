# Java Vert.x

Target versi: **Vert.x 4.5.x + Java 21**. Vert.x adalah toolkit event-driven non-blocking — SATU aturan menentukan hidup-mati aplikasi: **jangan pernah memblokir event loop**.

## Daftar Isi
1. Model Mental & Aturan Emas
2. Setup & Struktur Proyek
3. Pattern HTTP Server + Router
4. Pattern Handler + Validasi
5. Akses Database (Reactive Pg Client)
6. Kode Blocking & Worker
7. Error Handling & Konfigurasi
8. Tabel Gotcha

## 1. Model Mental & Aturan Emas

- Semua kode berjalan di **event loop** (sedikit thread, masing-masing melayani ribuan koneksi). Operasi blocking (JDBC, `Thread.sleep`, file I/O sinkron, HTTP client blocking) membekukan SEMUA request di thread itu.
- Gunakan API `Future<T>` Vert.x (versi 4: `compose`, `map`, `onSuccess`, `onFailure`) — bukan callback bersarang.
- Unit deployment = **Verticle**. Aplikasi kecil cukup 1 `MainVerticle`.

## 2. Setup & Struktur Proyek

Dependensi `pom.xml` (BOM `io.vertx:vertx-stack-depchain:4.5.x`): `vertx-core`, `vertx-web`, `vertx-pg-client`, `vertx-config`, `vertx-auth-jwt` (bila perlu auth), `vertx-junit5` untuk test. Reactive Pg client juga butuh `com.ongres.scram:client` untuk auth SCRAM PostgreSQL.

```
src/main/java/com/example/app/
├── MainVerticle.java        # start HTTP server, susun router
├── handler/ProductHandler.java
├── service/ProductService.java
├── repository/ProductRepository.java
└── util/Responses.java      # helper response JSON konsisten
```

## 3. Pattern HTTP Server + Router

```java
public class MainVerticle extends AbstractVerticle {

  @Override
  public void start(Promise<Void> startPromise) {
    PgPool pool = PgPool.pool(vertx,
        new PgConnectOptions()
            .setHost(config().getString("db.host", "localhost"))
            .setPort(config().getInteger("db.port", 5432))
            .setDatabase(config().getString("db.name", "appdb"))
            .setUser(config().getString("db.user", "app"))
            .setPassword(config().getString("db.password")),
        new PoolOptions().setMaxSize(10));

    ProductRepository repo = new ProductRepository(pool);
    ProductService service = new ProductService(repo);
    ProductHandler handler = new ProductHandler(service);

    Router router = Router.router(vertx);
    router.route().handler(BodyHandler.create());          // WAJIB sebelum baca body
    router.get("/health").handler(ctx -> ctx.json(new JsonObject().put("status", "UP")));

    router.get("/api/v1/products").handler(handler::list);
    router.get("/api/v1/products/:id").handler(handler::detail);
    router.post("/api/v1/products").handler(handler::create);

    // Error handler terpusat — dipanggil saat ctx.fail(...) atau exception tak tertangkap
    router.route().failureHandler(ctx -> {
      Throwable t = ctx.failure();
      int status = ctx.statusCode() > 0 ? ctx.statusCode() : 500;
      String message = status == 500 ? "Terjadi kesalahan internal"
                                     : (t != null ? t.getMessage() : "Error");
      if (status == 500 && t != null) t.printStackTrace(); // ganti dengan logger di produksi
      ctx.response().setStatusCode(status)
         .putHeader("content-type", "application/json")
         .end(new JsonObject().put("success", false)
              .put("error", new JsonObject().put("code", codeFor(status)).put("message", message))
              .encode());
    });

    vertx.createHttpServer()
        .requestHandler(router)
        .listen(config().getInteger("http.port", 8080))
        .onSuccess(s -> startPromise.complete())
        .onFailure(startPromise::fail);
  }

  private static String codeFor(int status) {
    return switch (status) {
      case 400 -> "VALIDATION_ERROR"; case 401 -> "UNAUTHORIZED";
      case 404 -> "NOT_FOUND"; case 409 -> "CONFLICT"; default -> "INTERNAL_ERROR";
    };
  }
}
```

Main class untuk menjalankan: `Vertx.vertx().deployVerticle(new MainVerticle())`. Graceful shutdown: `Runtime.getRuntime().addShutdownHook(...)` yang memanggil `vertx.close()`.

## 4. Pattern Handler + Validasi

```java
public class ProductHandler {
  private final ProductService service;
  public ProductHandler(ProductService service) { this.service = service; }

  public void create(RoutingContext ctx) {
    JsonObject body = ctx.body().asJsonObject();
    if (body == null) { ctx.fail(400, new IllegalArgumentException("Body JSON wajib")); return; }

    String nama = body.getString("nama", "").trim();
    Double harga = body.getDouble("harga");
    if (nama.isEmpty() || harga == null || harga <= 0) {
      ctx.fail(400, new IllegalArgumentException("Field nama wajib diisi dan harga harus positif"));
      return;
    }

    service.create(nama, harga)
        .onSuccess(p -> ctx.response().setStatusCode(201)
            .putHeader("content-type", "application/json")
            .end(new JsonObject().put("success", true).put("data", p).encode()))
        .onFailure(ctx::fail);   // teruskan ke failureHandler terpusat
  }

  public void detail(RoutingContext ctx) {
    long id;
    try { id = Long.parseLong(ctx.pathParam("id")); }
    catch (NumberFormatException e) { ctx.fail(400, new IllegalArgumentException("ID harus angka")); return; }

    service.findById(id)
        .onSuccess(p -> {
          if (p == null) ctx.fail(404, new NoSuchElementException("Produk tidak ditemukan"));
          else ctx.json(new JsonObject().put("success", true).put("data", p));
        })
        .onFailure(ctx::fail);
  }
}
```

Setiap rantai `Future` WAJIB diakhiri `onFailure(ctx::fail)` — tanpa itu, error hilang diam-diam dan request menggantung sampai timeout.

## 5. Akses Database (Reactive Pg Client)

Pakai `vertx-pg-client` (reactive), BUKAN JDBC. Parameter memakai `$1, $2, ...`:

```java
public class ProductRepository {
  private final PgPool pool;
  public ProductRepository(PgPool pool) { this.pool = pool; }

  public Future<JsonArray> findAll(int limit, int offset) {
    return pool.preparedQuery("SELECT id, nama, harga FROM products ORDER BY id LIMIT $1 OFFSET $2")
        .execute(Tuple.of(limit, offset))
        .map(rows -> {
          JsonArray arr = new JsonArray();
          rows.forEach(r -> arr.add(new JsonObject()
              .put("id", r.getLong("id"))
              .put("nama", r.getString("nama"))
              .put("harga", r.getDouble("harga"))));
          return arr;
        });
  }

  public Future<JsonObject> insert(String nama, double harga) {
    return pool.preparedQuery("INSERT INTO products (nama, harga) VALUES ($1, $2) RETURNING id")
        .execute(Tuple.of(nama, harga))
        .map(rows -> new JsonObject()
            .put("id", rows.iterator().next().getLong("id"))
            .put("nama", nama).put("harga", harga));
  }
}
```

Transaksi: `pool.withTransaction(client -> client.preparedQuery(...).execute(...).compose(r -> ...))` — rollback otomatis jika Future gagal.

## 6. Kode Blocking & Worker

Jika terpaksa memakai library blocking (JDBC, SDK lama, bcrypt dengan cost tinggi):

```java
vertx.executeBlocking(() -> {
  // kode blocking di sini, berjalan di worker pool
  return hasil;
}).onSuccess(hasil -> { /* kembali di event loop */ })
  .onFailure(err -> { /* tangani */ });
```

Jangan bungkus semua ke `executeBlocking` sebagai kebiasaan — itu membuang keunggulan Vert.x. Gunakan hanya untuk operasi yang memang tidak punya API async.

## 7. Error Handling & Konfigurasi

- Error handling terpusat = `failureHandler` di router (Bagian 3). Handler individual cukup `ctx.fail(status, exception)`.
- Konfigurasi: `vertx-config` membaca env/JSON. Pola cepat tanpa modul tambahan: baca `System.getenv()` di main lalu oper sebagai `DeploymentOptions().setConfig(json)`.
- JWT: `vertx-auth-jwt` → buat `JWTAuth.create(vertx, new JWTAuthOptions()...)`, pasang `JWTAuthHandler.create(jwtAuth)` di route yang dilindungi; identitas user tersedia di `ctx.user()`.

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| Kode blocking di event loop | Warning "Thread blocked" di log, semua request macet | Pindah ke `executeBlocking` / API reactive |
| Lupa `BodyHandler.create()` | `ctx.body()` selalu null | Daftarkan `router.route().handler(BodyHandler.create())` paling awal |
| Rantai Future tanpa `onFailure` | Request menggantung, error hilang | Selalu akhiri dengan `onFailure(ctx::fail)` |
| Response ditulis dua kali | `IllegalStateException: Response head already sent` | Pastikan tiap jalur kode hanya satu kali `end()`; `return` setelah `ctx.fail()` |
| Pakai JDBC langsung | Event loop terblokir | `vertx-pg-client` / `vertx-jdbc-client` (yang membungkus worker) |
| State dibagi antar verticle via field static | Race condition | Event bus / `SharedData` |
| Prepared query pakai `?` | Syntax error PostgreSQL | Pg client memakai `$1, $2, ...` |
