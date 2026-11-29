---
concept: indexes-query-basics
---

## index-every-column

**Keyakinan keliru:** Supaya semua query cepat, beri index pada setiap kolom yang pernah muncul di WHERE. Index murah, jadi lebih banyak lebih aman.

**Kenapa keliru:** Index yang tidak perlu memakai ruang dan membuat optimizer menghabiskan waktu memilih di antara index yang ada.[^mysql-84-optimization-indexes] Setiap index juga harus diperbarui pada INSERT, UPDATE, dan DELETE.[^mysql-84-optimization-indexes] Index yang tidak pernah dipakai tetap membayar biaya itu, jadi sebaiknya dihapus.[^pg-docs-indexes-intro]

## index-reads-only

**Keyakinan keliru:** Index hanya mempercepat query baca. Tulisan ke tabel tidak terpengaruh karena index hanya dipakai saat SELECT.

**Kenapa keliru:** Index adalah salinan data yang disimpan terurut, jadi setiap INSERT, UPDATE, dan DELETE harus ikut memperbarui index yang terkait.[^use-the-index-luke] Jumlah index adalah faktor dominan kecepatan insert.[^use-the-index-luke] Pada tabel yang ditulis terus-menerus, tiap index tambahan membuat tiap tulisan lebih lambat.

## index-always-used

**Keyakinan keliru:** Kalau sebuah kolom sudah punya index, database pasti memakainya. Kalau EXPLAIN masih menampilkan full scan, berarti ada yang rusak.

**Kenapa keliru:** Database memutuskan per query apakah index lebih murah daripada full scan.[^pg-docs-indexes-intro] Pada tabel yang sangat kecil, full scan bisa menang hanya karena seluruh tabel muat dalam satu halaman.[^pg-docs-using-explain] Pada query yang butuh sebagian besar baris, membaca berurutan lebih cepat daripada mengikuti index.[^mysql-84-optimization-indexes]

## cost-is-milliseconds

**Keyakinan keliru:** Angka cost di output EXPLAIN adalah perkiraan waktu dalam milidetik. Cost 1693 berarti query selesai sekitar 1,7 detik.

**Kenapa keliru:** Cost memakai satuan sembarang milik planner, bukan milidetik.[^pg-docs-using-explain] Angkanya berguna untuk membandingkan dua rencana di database yang sama. Waktu nyata baru muncul kalau query benar-benar dijalankan, misalnya dengan EXPLAIN ANALYZE.[^pg-docs-using-explain]

## column-order-irrelevant

**Keyakinan keliru:** Index dua kolom (customer_id, status) sama saja dengan (status, customer_id). Selama kedua kolom ada di index, query pada kolom mana pun akan terbantu.

**Kenapa keliru:** Index multi-kolom diurutkan menurut kolom pertama, lalu kolom kedua di dalam nilai yang sama, seperti buku telepon menurut nama belakang lalu nama depan. Syarat pada kolom yang lebih belakang saja tidak bisa memakai pohon index, sehingga database melakukan full scan.[^use-the-index-luke] Index pada (col1, col2, col3) bisa melayani col1, col1 dan col2, atau ketiganya.[^mysql-84-optimization-indexes]

## index-scan-means-fast

**Keyakinan keliru:** Kalau EXPLAIN menampilkan Index Scan, query pasti sudah cepat dan tidak perlu diperiksa lagi.

**Kenapa keliru:** Pencarian lewat index punya tiga langkah: menuruni pohon, mengikuti rantai leaf untuk hasil berikutnya, lalu mengambil tiap baris dari tabel. Dua langkah terakhir bisa menyentuh banyak blok.[^use-the-index-luke] Rencana yang memakai index bisa tetap lebih mahal daripada full scan kalau index-nya tidak cocok dengan filter query.[^use-the-index-luke]
