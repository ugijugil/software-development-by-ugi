# Panduan Event Tracking — Referensi Tetap

Referensi ini dipakai di tahap 5 (Rekomendasi Event Tracker). Tujuannya: menghasilkan spesifikasi event yang (a) terhubung langsung ke goals/success metrics, (b) cukup jelas untuk langsung diimplementasikan dev tanpa banyak tanya balik, (c) konsisten naming-nya.

## Prinsip Penentuan Event

**Aturan emas: setiap event harus bisa menjawab pertanyaan bisnis.** Sebelum menambahkan event, tanya: "metrik/keputusan apa yang akan dihitung dari event ini?" Kalau tidak ada jawabannya, buang. Tracking "asal banyak" membebani dev, membebani pipeline data, dan menghasilkan dashboard yang tidak pernah dibaca.

### Lima kategori titik yang WAJIB dipertimbangkan

| Kategori | Definisi | Contoh | Dipakai untuk |
|---|---|---|---|
| **Entry point** | User pertama kali masuk ke fitur/halaman | `feature_view`, buka halaman promo | Awareness, funnel top |
| **Titik keputusan** | User memilih/berkomitmen pada suatu aksi | Klik CTA utama, submit form, pilih opsi paket | Engagement, funnel middle |
| **Goal completion** | Tujuan fitur tercapai | Checkout selesai, pendaftaran berhasil, tagihan terbayar | Conversion — biasanya selaras langsung dengan success metrics PRD |
| **Titik kegagalan/error** | Sesuatu gagal — dari sisi user atau sistem | Validasi form gagal, transaksi ditolak, timeout | Drop-off analysis. **Jangan hanya track yang sukses** — tanpa event error, tim tidak bisa membedakan "user tidak mau" vs "user tidak bisa" |
| **Drop-off potensial** | User keluar dari flow multi-step di tengah jalan | Cart abandonment, keluar di step 3 dari 4 | Funnel leak analysis |

### Cara praktis: turunkan dari user flow

Event yang relevan hampir selalu adalah **node dan transisi di user flow**. Prosedur:
1. Ambil user flow yang sudah dibuat (tahap 3)
2. Tandai: setiap entry node → kandidat event view; setiap decision diamond → kandidat event aksi; setiap goal node → event completion; setiap error node → event error
3. Untuk flow multi-step, pastikan tiap step punya event supaya funnel bisa dihitung per step (drop-off antar step terlihat)
4. Saring dengan aturan emas — hapus kandidat yang tidak menjawab pertanyaan bisnis apa pun

## Struktur Dokumentasi Event Tracker

Gunakan tabel ini sebagai format standar output ke tim dev:

| Event Name | Trigger (kapan event terjadi) | Platform (Web/Mobile/Both) | Properties/Parameters | Screen/Halaman Terkait | Terkait Goal/Metric PRD |
|---|---|---|---|---|---|
| feature_view | User membuka halaman fitur X | Web & Mobile | user_id, timestamp, source (referrer) | Halaman utama fitur X | Awareness metric |
| cta_click_submit | User klik tombol "Submit" di form Y | Web & Mobile | user_id, form_type, timestamp | Form Y | Conversion metric |
| form_validation_error | Validasi form gagal | Web & Mobile | field_name, error_type | Form Y | Drop-off analysis |
| checkout_complete | Pembayaran terkonfirmasi sukses | Web & Mobile | order_id, payment_method, amount | Halaman konfirmasi | Conversion (success metric utama) |
| checkout_abandon | User keluar dari flow checkout sebelum selesai | Web & Mobile | last_step, cart_value | Semua step checkout | Drop-off analysis |

Aturan pengisian kolom:
- **Trigger** harus tidak ambigu — dev harus tahu persis kapan memanggil event tanpa bertanya. "User membuka halaman X" jelas; "user tertarik dengan X" tidak bisa diimplementasi.
- **Properties** — hanya yang benar-benar dipakai analisis. `user_id` dan `timestamp` biasanya otomatis dikirim SDK analytics; sebutkan hanya kalau perlu ditegaskan. Fokus ke properties spesifik konteks (form_type, error_type, payment_method).
- **Terkait Goal/Metric PRD** — kolom ini yang memaksa disiplin. Kalau kolom ini kosong untuk suatu event, event itu kandidat dihapus.

## Naming Convention

**Konsistensi lebih penting daripada pilihan konvensinya.** Kalau tim sudah punya standar, ikuti. Kalau belum, tawarkan salah satu dari dua ini ke user:

### Opsi A — snake_case (umum untuk Amplitude, Mixpanel, Firebase, custom logging)
Pola: `[objek]_[aksi]` atau `[konteks]_[objek]_[aksi]`
```
feature_view
cta_click_submit
form_validation_error
checkout_complete
payment_method_select
```
Aturan: huruf kecil semua, underscore sebagai pemisah, hindari singkatan tidak umum, maksimal ~40 karakter (batas Firebase), konsisten urutan objek-aksi di seluruh spec.

### Opsi B — Format kategori: Category_Action_Label (umum untuk GA4/Universal Analytics gaya lama)
```
Checkout_Click_SubmitButton
Checkout_Error_PaymentDeclined
Registration_Complete_Success
```
Catatan: GA4 modern sebenarnya juga mendukung snake_case dan punya recommended events bawaan (`purchase`, `sign_up`, `login`, `add_to_cart`) — **kalau tim pakai GA4, prioritaskan recommended events GA4 untuk aksi standar** karena mendapat pelaporan bawaan, lalu snake_case custom untuk sisanya.

## Catatan Platform-Spesifik

| Platform | Tools umum | Mekanisme (untuk konteks dev, BUKAN untuk ditulis kodenya) |
|---|---|---|
| Web | GA4 + Google Tag Manager | Event via `dataLayer.push()` atau `gtag()` |
| Android/iOS | Firebase Analytics | Event via SDK native (`logEvent`) |
| Web + Mobile terpadu | Mixpanel / Amplitude | SDK masing-masing platform, event name harus identik lintas platform |

**Skill ini TIDAK menulis kode implementasi tracking.** Output hanya spesifikasi/dokumentasi. Implementasi diteruskan ke web-developer / mobile-developer. Kalau user minta kodenya, arahkan ke skill tersebut dengan membawa spec ini sebagai input.

Konstrain teknis yang perlu diketahui saat menyusun spec (supaya spec tidak mustahil diimplementasi):
- Firebase: nama event maks 40 karakter, maks 25 parameter per event, nama parameter maks 40 karakter
- GA4: batasan serupa Firebase (berbagi infrastruktur); custom dimensions perlu didaftarkan di GA4 admin agar muncul di report
- Mixpanel/Amplitude: lebih longgar, tapi tetap jaga konsistensi

## Decision Table Event Tracker

| Kondisi | Tindakan |
|---|---|
| Fitur kecil tanpa goal/metric spesifik di PRD | Cukup entry point & completion, tidak perlu granular |
| Fitur dengan goal bisnis jelas (conversion, retention, engagement) | Wajib lengkap: entry, decision point, completion, error, drop-off |
| User belum tentukan tools analytics | **Tanyakan dulu** sebelum dokumentasi final — naming & properties beda antar tools |
| PRD tidak menyebut goals/success metrics | Tanyakan metrik keberhasilan ke user — jangan mengarang |
| Flow multi-step (>2 step) | Setiap step wajib punya event supaya funnel per-step terukur |
| Event serupa muncul di banyak layar (misal klik CTA) | Satu event name + property pembeda (misal `cta_click` dengan property `screen_name`), JANGAN buat event terpisah per layar — menjaga jumlah event tetap terkendali |
| Data sensitif (nomor telepon, email, NIK, alamat) diminta jadi property | **Tolak** — jangan pernah masukkan PII mentah ke event properties. Pakai user_id internal/hashed |

## Format File Terpisah (Opsional)

Default file terpisah: `[nama-fitur]-event-tracking-spec.md` dengan tiga section:
- **Section "Event Spec"** — tabel utama (kolom sesuai format standar di atas) + kolom tambahan `Status Implementasi` (kosong, diisi dev) agar bisa langsung dipakai sebagai checklist
- **Section "Naming Convention"** — konvensi yang disepakati + contoh
- **Section "Catatan"** — asumsi, pertanyaan terbuka, referensi ke dokumen UX utama

Versi `.xlsx` (satu sheet per section, baca skill xlsx sebelum membuat) HANYA jika user eksplisit memintanya.
