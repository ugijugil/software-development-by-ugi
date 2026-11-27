# Java Spring Boot

Target versi: **Spring Boot 3.x + Java 21**. Konsekuensi penting: semua package `javax.*` sudah menjadi `jakarta.*` — memakai `javax.persistence` atau `javax.validation` di Boot 3 = compile error.

## Daftar Isi
1. Setup & Struktur Proyek
2. Pattern Controller + Validasi
3. Pattern Service & Repository (JPA)
4. Error Handling Terpusat (@RestControllerAdvice)
5. Konfigurasi & Profil
6. Security + JWT
7. Testing Minimal
8. Tabel Gotcha

## 1. Setup & Struktur Proyek

Dependensi inti di `pom.xml`: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, driver DB (`postgresql`), `lombok` (opsional — jika dipakai, sebutkan perlu plugin IDE). Parent: `spring-boot-starter-parent` versi `3.3.x`.

```
src/main/java/com/example/app/
├── AppApplication.java
├── controller/ProductController.java
├── service/ProductService.java
├── repository/ProductRepository.java
├── entity/Product.java
├── dto/                      # request & response terpisah dari entity
│   ├── ProductRequest.java
│   └── ProductResponse.java
├── exception/
│   ├── NotFoundException.java
│   └── GlobalExceptionHandler.java
└── config/SecurityConfig.java
src/main/resources/application.yml
```

Aturan: entity JPA TIDAK pernah dikembalikan langsung dari controller — selalu lewat DTO (record). Ini mencegah bocornya kolom sensitif dan error lazy-loading saat serialisasi.

## 2. Pattern Controller + Validasi

```java
@RestController
@RequestMapping("/api/v1/products")
public class ProductController {
    private final ProductService service;
    public ProductController(ProductService service) { this.service = service; } // constructor injection, bukan @Autowired field

    @GetMapping
    public ApiResponse<Page<ProductResponse>> list(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int limit) {
        return ApiResponse.ok(service.findAll(PageRequest.of(page, Math.min(limit, 100))));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ApiResponse<ProductResponse> create(@Valid @RequestBody ProductRequest req) {
        return ApiResponse.ok(service.create(req));
    }
}
```

DTO dengan validasi (Bean Validation — butuh starter `validation`, tanpa itu `@Valid` diam-diam tidak berjalan):

```java
public record ProductRequest(
    @NotBlank(message = "Nama wajib diisi") String nama,
    @NotNull @Positive(message = "Harga harus positif") BigDecimal harga
) {}

public record ProductResponse(Long id, String nama, BigDecimal harga, Instant createdAt) {
    public static ProductResponse from(Product p) {
        return new ProductResponse(p.getId(), p.getNama(), p.getHarga(), p.getCreatedAt());
    }
}
```

Wrapper response konsisten (lihat format di `cross-cutting.md`):

```java
public record ApiResponse<T>(boolean success, T data) {
    public static <T> ApiResponse<T> ok(T data) { return new ApiResponse<>(true, data); }
}
```

## 3. Pattern Service & Repository (JPA)

```java
@Service
public class ProductService {
    private final ProductRepository repo;
    public ProductService(ProductRepository repo) { this.repo = repo; }

    public Page<ProductResponse> findAll(Pageable pageable) {
        return repo.findAll(pageable).map(ProductResponse::from);
    }

    public ProductResponse findById(Long id) {
        return repo.findById(id).map(ProductResponse::from)
            .orElseThrow(() -> new NotFoundException("Produk " + id + " tidak ditemukan"));
    }

    @Transactional
    public ProductResponse create(ProductRequest req) {
        Product p = new Product();
        p.setNama(req.nama());
        p.setHarga(req.harga());
        return ProductResponse.from(repo.save(p));
    }
}
```

```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    Page<Product> findByNamaContainingIgnoreCase(String nama, Pageable pageable);

    @Query("select p from Product p where p.harga between :min and :max")
    List<Product> findByRentangHarga(@Param("min") BigDecimal min, @Param("max") BigDecimal max);
}
```

Aturan `@Transactional`: taruh di method service yang menulis (create/update/delete), bukan di repository, bukan di controller.

## 4. Error Handling Terpusat

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidation(MethodArgumentNotValidException ex) {
        var details = ex.getBindingResult().getFieldErrors().stream()
            .map(fe -> Map.of("field", fe.getField(), "message", fe.getDefaultMessage()))
            .toList();
        return ResponseEntity.badRequest().body(Map.of(
            "success", false,
            "error", Map.of("code", "VALIDATION_ERROR", "message", "Data tidak valid", "details", details)));
    }

    @ExceptionHandler(NotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(NotFoundException ex) {
        return ResponseEntity.status(404).body(Map.of(
            "success", false, "error", Map.of("code", "NOT_FOUND", "message", ex.getMessage())));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> handleGeneric(Exception ex) {
        // log lengkap di server, pesan generik ke client
        LoggerFactory.getLogger(getClass()).error("Unhandled error", ex);
        return ResponseEntity.internalServerError().body(Map.of(
            "success", false, "error", Map.of("code", "INTERNAL_ERROR", "message", "Terjadi kesalahan internal")));
    }
}
```

`NotFoundException` = `public class NotFoundException extends RuntimeException { public NotFoundException(String m){super(m);} }` — harus RuntimeException agar rollback transaksi otomatis.

## 5. Konfigurasi & Profil

`application.yml`:
```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/appdb}
    username: ${DB_USER:app}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate   # produksi: validate/none + migrasi Flyway. update hanya untuk prototipe — sebutkan ini.
    open-in-view: false     # matikan OSIV — default true menahan koneksi DB sepanjang request
server:
  port: ${PORT:8080}
```

Health check: tambah dependensi `spring-boot-starter-actuator` → otomatis ada `GET /actuator/health`.

## 6. Security + JWT

Dependensi: `spring-boot-starter-security` + `io.jsonwebtoken:jjwt-api/impl/jackson` (0.12.x).

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http, JwtAuthFilter jwtFilter) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())          // aman untuk API stateless bearer-token
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**", "/actuator/health").permitAll()
                .anyRequest().authenticated())
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

`JwtAuthFilter` extends `OncePerRequestFilter`: baca header `Authorization`, verifikasi via `Jwts.parser().verifyWith(key)`, set `SecurityContextHolder`. Tulis lengkap saat dipakai — jangan referensi class hantu.

## 7. Testing Minimal

```java
@WebMvcTest(ProductController.class)
class ProductControllerTest {
    @Autowired MockMvc mvc;
    @MockBean ProductService service;

    @Test
    void create_denganNamaKosong_mengembalikan400() throws Exception {
        mvc.perform(post("/api/v1/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"nama\":\"\",\"harga\":100}"))
            .andExpect(status().isBadRequest());
    }
}
```
Catatan: jika SecurityConfig aktif, `@WebMvcTest` butuh `@AutoConfigureMockMvc(addFilters = false)` atau import config test.

## 8. Tabel Gotcha

| Gotcha | Gejala | Solusi |
|---|---|---|
| `javax.*` di Boot 3 | Compile error / anotasi tidak jalan | Ganti semua ke `jakarta.*` |
| Starter `validation` tidak ditambah | `@Valid` diabaikan diam-diam | Tambah `spring-boot-starter-validation` |
| Entity dikembalikan langsung dari controller | `LazyInitializationException` / bocor field sensitif | Selalu map ke DTO |
| `open-in-view: true` (default) | Koneksi DB tertahan sepanjang request | Set `false`, fetch data yang perlu di service |
| `ddl-auto: update` di produksi | Skema berubah tak terkendali | `validate` + Flyway/Liquibase |
| N+1 query pada relasi | Lambat, ratusan query per request | `@EntityGraph` atau `join fetch` |
| `@Autowired` di field | Sulit di-test | Constructor injection |
| Field injection `@Value` menyebar | Konfigurasi tercecer | `@ConfigurationProperties` untuk grup config |
