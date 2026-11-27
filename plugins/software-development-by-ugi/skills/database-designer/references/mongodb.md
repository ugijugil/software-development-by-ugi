# MongoDB — Desain Document Schema

## Keputusan inti: Embed vs Reference

Ini keputusan paling penting di MongoDB. Aturan praktis:

| Embed (nested di dokumen induk) | Reference (koleksi terpisah + id) |
|---|---|
| Data selalu diakses bersama induknya | Data diakses sendiri / dari banyak arah |
| Kardinalitas kecil & terbatas (alamat, item order) | Kardinalitas besar / tumbuh tanpa batas (komentar viral, log) |
| Jarang diubah sendiri | Sering di-update independen |
| — | Data dirujuk banyak dokumen (author, kategori) |

Batas keras: dokumen maksimal **16 MB**; array yang tumbuh tanpa batas adalah anti-pattern (unbounded array). Pola tengah: **subset pattern** — embed N item terbaru (mis. 10 komentar terakhir) + koleksi penuh terpisah.

## Contoh: CMS artikel

```javascript
// Koleksi: articles
{
  _id: ObjectId(),
  title: "…",
  slug: "…",                        // unique index
  body: "…",
  status: "published",              // draft | published | archived
  authors: [                        // extended reference: id + data yang sering ditampilkan
    { author_id: ObjectId(), name: "…" }
  ],
  tags: ["database", "tutorial"],   // multikey index
  comment_count: 42,                // counter denormalized
  // field audit standar (wajib di setiap koleksi):
  created_at: ISODate(), updated_at: ISODate(),
  created_by: ObjectId(), updated_by: ObjectId()
}

// Koleksi: comments (reference — bisa tumbuh tanpa batas)
{ _id, article_id, author_name, body, created_at }

// Koleksi: article_revisions (history — append-only)
{ _id, article_id, version, snapshot: { …salinan artikel… }, changed_by, changed_at }
```

**Extended reference pattern**: simpan id + field yang sering ditampilkan (nama author) — menghindari lookup, dengan biaya sinkronisasi saat nama berubah (jarang → tradeoff bagus).

## Schema validation (jangan lewatkan)

MongoDB "schemaless" bukan berarti tanpa aturan — selalu pasang validator:

```javascript
db.createCollection("articles", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "slug", "status", "created_at"],
      properties: {
        title:  { bsonType: "string", minLength: 1 },
        status: { enum: ["draft", "published", "archived"] },
        tags:   { bsonType: "array", items: { bsonType: "string" }, maxItems: 30 }
      }
    }
  },
  validationLevel: "moderate"   // dokumen lama yang invalid tetap bisa dibaca
})
```

## Indexing

```javascript
db.articles.createIndex({ slug: 1 }, { unique: true })
db.articles.createIndex({ status: 1, created_at: -1 })   // listing terbaru per status
db.articles.createIndex({ tags: 1 })                       // multikey
db.articles.createIndex({ title: "text", body: "text" })  // full-text (basic)
db.comments.createIndex({ article_id: 1, created_at: -1 })
// Partial index:
db.articles.createIndex({ published_at: -1 }, { partialFilterExpression: { status: "published" } })
// TTL (auto-expire):
db.sessions.createIndex({ expires_at: 1 }, { expireAfterSeconds: 0 })
```

Aturan sama dengan SQL: index mengikuti pola query (perhatikan urutan field pada compound index — equality dulu, lalu sort, lalu range: aturan **ESR**).

## Hal yang perlu diingat

- Transaksi multi-dokumen ada (4.0+) tapi mahal — desain yang baik meminimalkan kebutuhannya (embed data yang harus konsisten bersama).
- Tidak ada JOIN murah; `$lookup` ada tapi jangan jadikan tulang punggung — kalau semua query butuh $lookup, mungkin datanya relational.
- Sharding: pilih shard key dengan kardinalitas tinggi & sebaran merata (hindari monotonically increasing key seperti timestamp murni).
- Full-text bawaan cukup untuk dasar; kebutuhan search serius → Atlas Search / Elasticsearch.
