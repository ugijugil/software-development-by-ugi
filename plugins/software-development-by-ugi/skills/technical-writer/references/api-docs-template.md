# Template: API Documentation

Audiens: **developer** (internal, eksternal, atau partner). Gaya bahasa: teknis penuh, presisi. Istilah standar (endpoint, header, payload, response) tidak diterjemahkan.

Dokumentasi API adalah **kontrak**. Setiap field, tipe data, dan error code yang ditulis akan dijadikan acuan implementasi oleh pihak lain — akurasi lebih penting daripada kelengkapan. Jika satu detail tidak pasti, tandai `[PERLU KONFIRMASI]` daripada menebak.

## Struktur Dokumen

```
# API Documentation — [Nama Aplikasi/Service]

## 1. Overview
   - Deskripsi singkat service & fungsinya (2–3 kalimat)
   - Base URL per environment (dev / staging / production)
   - Versi API & kebijakan versioning (jika ada)

## 2. Authentication
   - Mekanisme auth (Bearer JWT / API key / OAuth2 / Basic)
   - Cara mendapatkan kredensial
   - Contoh header auth
   - Masa berlaku token & cara refresh (jika relevan)

## 3. Konvensi Umum
   - Format request/response (JSON, encoding)
   - Format standar response sukses & error (envelope, jika ada)
   - Pagination, sorting, filtering (jika berlaku lintas endpoint)
   - Rate limiting (jika ada)

## 4. Endpoints — dikelompokkan per resource/modul
   (satu bagian per endpoint, format di bawah)

## 5. Error Codes
   - Tabel kode error global: HTTP status + kode internal + arti + saran penanganan

## 6. Changelog API (opsional, jika API sudah beberapa versi)
```

## Format per Endpoint

Setiap endpoint ditulis dengan blok konsisten:

````markdown
### [Nama operasi singkat] — `METHOD /path/{param}`

[1–2 kalimat: apa yang dilakukan endpoint ini dan kapan dipakai.]

**Auth**: [Required — role apa saja / Public]

**Path Parameters**

| Parameter | Tipe | Wajib | Deskripsi |
|---|---|---|---|
| `id` | string (UUID) | Ya | ID pengajuan SPPD |

**Query Parameters** (jika ada — format tabel sama)

**Request Body**

```json
{
  "tujuan": "Kantor PLN UP3 Bandung",
  "tanggal_berangkat": "2026-08-01",
  "transportasi": "KERETA"
}
```

| Field | Tipe | Wajib | Deskripsi & aturan validasi |
|---|---|---|---|
| `tujuan` | string | Ya | Maks 200 karakter |
| `tanggal_berangkat` | string (date, YYYY-MM-DD) | Ya | Tidak boleh tanggal lampau |
| `transportasi` | enum | Ya | Salah satu: `KERETA`, `PESAWAT`, `MOBIL_DINAS` |

**Response — 200 OK**

```json
{
  "status": "success",
  "data": {
    "id": "9f1c...",
    "status_pengajuan": "MENUNGGU_PERSETUJUAN"
  }
}
```

**Error Responses**

| HTTP | Kode | Kondisi |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Field wajib kosong / format salah |
| 401 | `UNAUTHORIZED` | Token tidak ada / expired |
| 403 | `FORBIDDEN` | Role tidak berhak membuat pengajuan |

**Contoh Request (curl)**

```bash
curl -X POST "https://api.example.com/v1/sppd" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"tujuan":"Kantor PLN UP3 Bandung","tanggal_berangkat":"2026-08-01","transportasi":"KERETA"}'
```
````

Aturan tambahan:

- Contoh request/response harus **konsisten satu sama lain** (field di contoh = field di tabel, nilai realistis sesuai domain aplikasi).
- Jika sumbernya kode backend, turunkan tipe & validasi dari kode (struct/DTO/validator) — jangan dari asumsi.
- Endpoint yang di-deprecate tetap didokumentasikan dengan label **[DEPRECATED]** + pengganti yang disarankan.

## OpenAPI/Swagger-style (opsional)

Untuk API kompleks atau dikonsumsi pihak eksternal, tawarkan file `openapi.yaml` sebagai pelengkap. Struktur minimum: `info`, `servers`, `components.securitySchemes`, `components.schemas`, `paths`. Markdown tetap dibuat sebagai dokumen yang mudah dibaca manusia; YAML untuk tooling (Swagger UI, Postman import).

## Contoh Before/After — kalibrasi gaya

**Before (terlalu kasual/ambigu — salah untuk API docs):**
> Endpoint ini buat bikin SPPD baru. Kirim aja datanya, nanti kalau sukses dapet balikan ID-nya. Kalau gagal biasanya karena datanya kurang.

**After (benar):**
> Membuat pengajuan SPPD baru atas nama pegawai yang terautentikasi. Request memerlukan Bearer token dengan role `PEGAWAI`. Response 201 mengembalikan objek pengajuan berisi `id` dan `status_pengajuan` awal `MENUNGGU_PERSETUJUAN`. Response 400 dengan kode `VALIDATION_ERROR` jika field wajib tidak lengkap — daftar aturan validasi ada di tabel Request Body.

Perbedaannya: yang benar menyebut role, status code eksplisit, nama field & nilai enum persis, dan merujuk tabel — semuanya bisa dijadikan acuan implementasi tanpa menebak.
