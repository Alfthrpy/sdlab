---
concept: connection-pooling
---

## new-connection-is-cheap

**Keyakinan keliru:** Membuka koneksi ke database hanya satu baris kode dan sekejap di jaringan. Yang mahal itu query-nya, jadi koneksi boleh dibuka dan ditutup di setiap request.

**Kenapa keliru:** Biaya koneksi baru terdiri dari TLS, latensi jaringan, dan kerja di sisi PostgreSQL.[^freund-connection-scalability-2020] PostgreSQL melayani tiap koneksi dengan satu proses khusus yang dimulai saat koneksi diminta.[^pg-docs-connect-estab] Pada pool, biaya pembukaan itu tidak dibayar lagi di setiap request.[^brandur-postgres-connections-2018]

## bigger-pool-faster

**Keyakinan keliru:** Makin besar pool, makin banyak query yang berjalan sekaligus, jadi makin cepat. Pool 200 pasti lebih baik daripada pool 10.

**Kenapa keliru:** Database punya sumber daya terbatas. Menambah koneksi menaikkan throughput sampai sumber daya itu jenuh, lalu throughput turun karena koneksi saling berebut.[^pg-wiki-number-of-connections] Satu core hanya menjalankan satu thread pada satu waktu. Pool sedikit di atas jumlah core masih berguna selama query menunggu disk dan CPU menganggur. Di luar titik itu, koneksi tambahan terutama menambah biaya pergantian konteks dan rebutan sumber daya tanpa menambah throughput.[^hikaricp-about-pool-sizing]

## pool-size-equals-users

**Keyakinan keliru:** Pool harus sebesar jumlah pengguna atau thread yang aktif bersamaan, supaya tidak ada request yang menunggu.

**Kenapa keliru:** Ukuran pool mengikuti kemampuan database, bukan jumlah pengguna. Titik awalnya dihitung dari jumlah core dan disk,[^pg-wiki-number-of-connections] dan keadaan yang diinginkan justru pool kecil dengan banyak thread yang menunggu giliran.[^hikaricp-about-pool-sizing] Pekerjaan berlebih antre di pool, bukan dipaksa masuk ke database sekaligus.[^pg-wiki-number-of-connections]

## waiting-means-add-connections

**Keyakinan keliru:** Kalau request menunggu koneksi dari pool, solusinya selalu menaikkan ukuran pool.

**Kenapa keliru:** Antrean yang terus tumbuh punya dua kemungkinan penyebab: pool terlalu kecil untuk laju request, atau server terlalu lambat melayani sehingga koneksi lama kembali.[^pgbouncer-usage] Kalau koneksi dipegang lama karena query lambat, menambah pool tidak menyelesaikan penyebabnya dan bisa memperberat database yang sudah kewalahan. Ukur dulu berapa lama koneksi dipegang.[^hikaricp-wiki-dropwizard-metrics]

## one-pool-one-limit

**Keyakinan keliru:** Cukup pastikan satu angka pool di konfigurasi lebih kecil dari `max_connections`. Berapa banyak proses aplikasi yang jalan tidak memengaruhi hitungan.

**Kenapa keliru:** Pool umumnya milik satu proses, dan server aplikasi yang membuat banyak proses memberi tiap proses pool sendiri.[^brandur-postgres-connections-2018] Total koneksi adalah angka per proses dikali jumlah proses, dan itu yang dibandingkan dengan `max_connections`.[^brandur-postgres-connections-2018] Saat deploy, proses baru bisa menyala sebelum yang lama berhenti, jadi hitung juga masa tumpang tindih itu.[^brandur-postgres-connections-2018]
