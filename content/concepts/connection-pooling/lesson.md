---
concept: connection-pooling
title: Connection pooling
sources:
  - pg-docs-connections
  - pg-docs-connect-estab
  - pg-wiki-number-of-connections
  - hikaricp-about-pool-sizing
  - hikaricp-readme
  - hikaricp-wiki-dropwizard-metrics
  - brandur-postgres-connections-2018
  - freund-connection-scalability-2020
  - heroku-concurrency-database-connections
  - brooker-telling-stories-littles-law
  - pgbouncer-usage
  - pgbouncer-config
  - pgbouncer-features
status: review
---

Membuka koneksi database baru di setiap request memboroskan waktu dan kerja server. Karena itu aplikasi menyimpan beberapa koneksi yang sudah terbuka dan memakainya bergantian. Ukuran simpanan itu sebaiknya kecil dan dihitung, bukan sebesar mungkin.

Lanjutkan toko online dari lesson sebelumnya, dengan puncak sekitar 70 RPS. Awalnya setiap request membuka koneksi baru ke PostgreSQL. Biayanya terdiri dari negosiasi enkripsi (TLS), latensi jaringan, lalu kerja PostgreSQL sendiri.[^freund-connection-scalability-2020] PostgreSQL melayani tiap koneksi dengan satu proses khusus, yang dimulai saat koneksi diminta.[^pg-docs-connect-estab] Semua biaya itu dibayar ulang di setiap request, lalu dibuang.

## Tahap 1: pakai pool

*Connection pool* adalah sekumpulan koneksi yang tetap terbuka. Request meminjam satu koneksi, memakainya, lalu mengembalikannya. Biaya pembukaan tidak dibayar lagi.[^brandur-postgres-connections-2018]

## Tahap 2: berapa ukurannya?

Pool besar terasa aman, tetapi database punya sumber daya terbatas. Menambah koneksi menaikkan *throughput* (jumlah request yang selesai per detik) sampai sumber daya itu penuh, lalu throughput turun.[^pg-wiki-number-of-connections] Saat database penuh, transaksi yang antre sering selesai lebih cepat daripada yang dipaksa jalan bersamaan.[^pg-wiki-number-of-connections] Jadi kelebihan pekerjaan sebaiknya antre di pool.

Mulai dari kebutuhan toko. Menurut *Little's law*, koneksi yang terpakai rata-rata sama dengan RPS dikali lama satu request memegang koneksi.[^brooker-telling-stories-littles-law] Misalkan puncak 70 RPS dan tiap request memegang koneksi 50 ms (angka contoh): 70 × 0,05 = 3,5 koneksi. Tambahkan sedikit ruang untuk lonjakan.

Lalu acuan sehat untuk database. Database toko berjalan di mesin 4 core dengan satu disk. Titik awal untuk koneksi yang aktif bekerja adalah 2 × jumlah core ditambah jumlah disk.[^pg-wiki-number-of-connections] Untuk mesin ini hasilnya 9.[^hikaricp-about-pool-sizing] Itu hanya titik awal, jadi uji beban di sekitarnya.[^hikaricp-about-pool-sizing]

Kebutuhan 3,5 ada di bawah acuan 9, jadi pool untuk seluruh toko yang masuk akal ada di antara 4 dan 9 koneksi. Angka 4 hanya batas minimum: pada kebutuhan 3,5 pool itu hampir penuh.

## Tahap 3: banyak proses dan batas server

Server aplikasi sering menjalankan beberapa proses, dan pool biasanya milik satu proses.[^brandur-postgres-connections-2018] Toko menjalankan 3 proses. Angka tadi berlaku untuk seluruh toko, jadi ambil batas atasnya, 9, demi ruang lonjakan, lalu bagi tiga: pool 3 koneksi per proses.

Server juga punya batas. PostgreSQL membatasi koneksi lewat `max_connections`, umumnya 100, dan secara bawaan 3 di antaranya dicadangkan untuk admin database.[^pg-docs-connections] Tersisa 97 slot, jadi total 9 aman. Hitung juga saat deploy: proses baru bisa menyala sebelum yang lama berhenti,[^brandur-postgres-connections-2018] jadi 3 proses lama dan 3 proses baru bisa hidup bersamaan, dengan total sementara 6 × 3 = 18, masih jauh di bawah 97.

Terakhir, ukur dengan uji beban yang mirip produksi.[^hikaricp-about-pool-sizing] Ubah ukuran pool sedikit demi sedikit, lalu lihat apakah latency dan error membaik.[^pg-wiki-number-of-connections]

## Tahap 4: pool habis

Misalkan saat promo halaman checkout melambat, lalu sebagian request gagal. Log berisi pesan bahwa koneksi tidak didapat sebelum batas waktu. Itu *pool habis*: semua koneksi sedang dipinjam, sehingga request berikutnya menunggu, dan umumnya gagal bila batas waktunya lewat.[^heroku-concurrency-database-connections]

Menunggu sebentar itu normal. Yang berbahaya adalah antrean yang terus tumbuh. Pantau jumlah request yang menunggu, lama menunggu, dan lama tiap koneksi dipegang.[^hikaricp-wiki-dropwizard-metrics] Antrean tumbuh karena pool terlalu kecil untuk lajunya, atau karena server kewalahan sehingga koneksi lama kembali.[^pgbouncer-usage]

Lama pegang membedakan keduanya. Kalau koneksi dipegang jauh lebih lama dari biasanya, kemungkinan besar ada query lambat atau koneksi yang tidak dikembalikan. Menambah pool di situ tidak menyelesaikan penyebabnya dan bisa memperberat database. Kalau dipegang sebentar tetapi antrean tetap ada, pool memang kekecilan.

Harga pool kecil: request menunggu saat lonjakan. Itu disengaja. Untuk toko ini pool di dalam aplikasi sudah cukup, asal ukurannya diatur. Pooler terpisah seperti PgBouncer, yaitu program perantara antara aplikasi dan database, sering mulai dipertimbangkan saat total semua pool mendekati `max_connections`.[^brandur-postgres-connections-2018][^heroku-concurrency-database-connections]

## Lebih dalam

Memori satu proses koneksi sekitar 5 MB pada angka 2018,[^brandur-postgres-connections-2018] dan di bawah 2 MiB dengan huge pages pada pengukuran 2020.[^freund-connection-scalability-2020] Anggap itu orde besaran. Koneksi menganggur pun memperlambat koneksi aktif di PostgreSQL 12 yang diuji.[^freund-connection-scalability-2020] Sebagian tim sengaja membiarkan total pool melewati `max_connections` untuk menutup beban tak merata, tetapi proses tidak berkoordinasi, jadi klaster sibuk tetap bisa menabrak batas.[^brandur-postgres-connections-2018]

Rumus core dan disk menghitung koneksi yang aktif menjalankan query, bukan jumlah thread atau client. Disk dihitung 0 bila data aktif muat di cache, dan rumusnya belum dianalisis untuk SSD.[^pg-wiki-number-of-connections] Sisakan `max_connections` sedikit di atas ukuran pool untuk koneksi pemeliharaan.[^pg-wiki-number-of-connections] Pool yang terlalu besar bisa sendiri menjenuhkan database dan memperpanjang lama pegang, sehingga antrean makin parah.[^pg-wiki-number-of-connections][^brooker-telling-stories-littles-law] Batas `max_connections` yang sebenarnya bisa lebih rendah di paket database terkelola, misalnya 20 pada paket entry-level di Heroku.[^heroku-concurrency-database-connections] Little's law memakai rata-rata, dan retry saat timeout menaikkan laju sehingga memperburuk antrean.[^brooker-telling-stories-littles-law]

Satu thread yang butuh beberapa koneksi sekaligus bisa mengunci pool. Batas minimum bebas deadlock adalah Tn × (Cm − 1) + 1, dengan Tn jumlah thread dan Cm koneksi maksimum per thread.[^hikaricp-about-pool-sizing]

Bawaan HikariCP: pool 10 koneksi dan batas tunggu 30 detik.[^hikaricp-readme] Bawaan PgBouncer: pool 20 per pasangan user dan database, batas tunggu 120 detik.[^pgbouncer-config] Mode transaction PgBouncer mematikan fitur sesi seperti `SET` dan `LISTEN`.[^pgbouncer-features]

---
Sebagian materi diadaptasi dari 'Telling Stories About Little's Law' oleh Marc Brooker, CC BY 4.0, https://brooker.co.za/blog/2018/06/20/littles-law.html. Telah diubah.
