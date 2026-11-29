---
concept: indexes-query-basics
title: Index dan dasar optimasi query
sources:
  - pg-docs-indexes-intro
  - pg-docs-using-explain
  - {id: use-the-index-luke, loc: "Ch. 1 Anatomy of an Index; Ch. 2 The Where Clause; Ch. 8 Modifying Data"}
  - mysql-84-optimization-indexes
status: draft
---

Index membuat database menemukan baris tanpa membaca seluruh tabel, tetapi setiap index membuat tulisan sedikit lebih mahal. Jadi beri index hanya pada kolom yang dipakai query lambatmu.

Lanjutkan toko online dari lesson sebelumnya. Puncak trafiknya masih jauh di bawah kapasitas terukur, tetapi halaman "pesanan saya" mulai lambat. Query-nya:

```sql
SELECT * FROM orders WHERE customer_id = 42;
```

Misalkan tabel `orders` berisi 2.000.000 baris, dan pelanggan 42 hanya punya 30 pesanan. Tanpa index, database membaca tabel dari baris pertama sampai terakhir. Itu disebut *full scan*. Waktunya naik sebanding dengan ukuran tabel: baris sepuluh kali lipat berarti waktu sepuluh kali lipat.[^use-the-index-luke] Saat data masih sedikit kamu tidak merasakannya.

## Tahap 1: baca rencana query

Sebelum menambah apa pun, lihat cara database menjalankan query itu. Perintah *EXPLAIN* menampilkan rencananya.[^pg-docs-using-explain]

```text
EXPLAIN SELECT * FROM orders WHERE customer_id = 42;

Seq Scan on orders  (cost=...)
  Filter: (customer_id = 42)
```

`Seq Scan` berarti full scan. Angka `cost` memakai satuan sembarang milik database, bukan milidetik.[^pg-docs-using-explain] Pakai angka itu untuk membandingkan dua rencana, bukan untuk membaca waktu.

Sekarang buat index pada kolom itu:

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id);
```

*Index* adalah struktur terpisah yang menyimpan nilai kolom secara terurut, beserta penunjuk ke baris tabelnya.[^use-the-index-luke] Database menuruni struktur itu langsung ke nilai 42 dan hanya mengambil 30 baris. Jalankan EXPLAIN lagi, dan rencananya berubah:

```text
Index Scan using idx_orders_customer on orders  (cost=...)
  Index Cond: (customer_id = 42)
```

Database memutuskan per query apakah index lebih murah daripada full scan.[^pg-docs-indexes-intro] Karena itu `Seq Scan` kadang benar. Pada tabel yang sangat kecil, full scan bisa menang.[^pg-docs-using-explain] Hal yang sama berlaku bila query memang butuh sebagian besar baris.[^mysql-84-optimization-indexes]

## Tahap 2: pilih kolom yang layak

Beri index pada kolom yang diuji oleh WHERE di query yang lambat.[^mysql-84-optimization-indexes] Jangan beri index pada semua kolom. Index yang tidak perlu memakai ruang dan membuat database lebih lama memilih rencana.[^mysql-84-optimization-indexes]

Kolom yang *selektif*, yaitu menyisakan sedikit baris, paling berguna.[^mysql-84-optimization-indexes] `customer_id` menyisakan 30 dari 2.000.000 baris. Kolom `status` dengan tiga nilai yang tersebar merata menyisakan sekitar sepertiga tabel.

Bagaimana kalau query memfilter `customer_id` dan `status` sekaligus? Satu *index multi-kolom* pada `(customer_id, status)` bisa melayani keduanya. Index ini terurut menurut kolom pertama, lalu kolom kedua di dalam nilai yang sama.[^use-the-index-luke] Ia hanya terpakai mulai dari kolom paling kiri.[^mysql-84-optimization-indexes] Query yang hanya memfilter `status` tetap jatuh ke full scan.[^use-the-index-luke]

## Tahap 3: harga di sisi tulis

Index adalah salinan data yang harus tetap terurut. Karena itu setiap INSERT, UPDATE, dan DELETE ikut memperbarui index.[^mysql-84-optimization-indexes] Pesanan baru kini ditulis ke tabel dan ke setiap index-nya. Jumlah index adalah faktor utama kecepatan insert.[^use-the-index-luke] UPDATE hanya menyentuh index yang berisi kolom yang berubah.[^use-the-index-luke]

Tabel riwayat pesanan lebih sering dibaca daripada ditulis, jadi index di sana sepadan. Tabel log yang menerima tulisan terus-menerus sebaiknya punya index sedikit. Index yang tidak pernah dipakai tetap membayar biaya tulis, jadi hapus.[^pg-docs-indexes-intro]

Urutan kerjanya: temukan query yang lambat, baca EXPLAIN-nya, lalu tambah satu index. Setelah itu jalankan EXPLAIN lagi untuk memastikan index itu benar-benar terpakai.[^mysql-84-optimization-indexes]

## Lebih dalam

Kebanyakan jenis index di MySQL disimpan sebagai B-tree.[^mysql-84-optimization-indexes] Untuk jutaan baris, pohon seperti itu biasanya hanya empat atau lima level.[^use-the-index-luke] Setiap insert bisa memecah node dan menjaga pohon tetap seimbang, dan itulah biaya tulisnya.[^use-the-index-luke]

Index Scan belum tentu cepat. Setelah menuruni pohon, database mengikuti rantai leaf lalu mengambil tiap baris dari tabel, dan dua langkah itu bisa menyentuh banyak blok.[^use-the-index-luke]

Sebuah kondisi hanya terbantu bila berbentuk kolom ber-index, operator yang didukung index, dan nilai yang tetap selama query.[^pg-docs-indexes-intro] Di MySQL, membandingkan kolom string dengan angka bisa mematikan pemakaian index.[^mysql-84-optimization-indexes]

ORM yang selalu mengirim semua kolom pada UPDATE menyentuh semua index, jadi periksa SQL yang dihasilkannya.[^use-the-index-luke] Detail pembersihan index saat DELETE juga berbeda antar engine.[^use-the-index-luke]

Label rencana berbeda antar database. `type: const` di MySQL setara pencarian unik lewat index, dan `type: ref` setara range scan.[^use-the-index-luke]

EXPLAIN ANALYZE benar-benar menjalankan query. Untuk INSERT, UPDATE, atau DELETE, bungkus dalam transaksi yang di-rollback.[^pg-docs-using-explain] Jalankan ANALYZE secara rutin agar statistik yang dipakai database untuk memilih rencana tetap berguna.[^pg-docs-indexes-intro]

Di PostgreSQL, CREATE INDEX biasa memblokir tulisan ke tabel selama index dibangun, dan pembacaan tetap jalan.[^pg-docs-indexes-intro] Ada varian concurrent yang menghindarinya dengan harga tertentu.[^pg-docs-indexes-intro]
