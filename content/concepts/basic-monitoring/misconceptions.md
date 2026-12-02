---
concept: basic-monitoring
---

## health-200-means-healthy

**Keyakinan keliru:** Kalau `/health` membalas 200, berarti toko sehat dan pembeli bisa checkout.

**Kenapa keliru:** Check yang hanya membalas 200 selama proses hidup adalah liveness check: ia memeriksa proses dan port, tidak memeriksa apakah service bisa memakai apa yang dibutuhkannya.[^aws-builders-implementing-health-checks] Aplikasi yang prosesnya masih jalan tetapi tidak bisa menjangkau database tetap membalas 200, sementara semua request yang butuh database gagal.

## average-latency-enough

**Keyakinan keliru:** Kalau rata-rata waktu respons stabil di 100 ms, tidak ada pembeli yang menunggu lama.

**Kenapa keliru:** Rata-rata menyembunyikan ekor yang lambat: kalau hanya satu dari seratus request yang butuh 5 detik, rata-ratanya tetap bisa sekitar 100 ms.[^google-sre-book-monitoring-ch6] Pembeli yang terkena tetap mengeluh, jadi lihat sebaran waktu, bukan rata-rata saja.

## logs-are-enough

**Keyakinan keliru:** Semua sudah tercatat di log, jadi metric tidak perlu. Kalau ada masalah, tinggal baca lognya.

**Kenapa keliru:** Satu baris log menceritakan apa yang terjadi satu kali. Counter di titik yang sama menceritakan seberapa sering dan sejak kapan.[^prometheus-instrumentation-practices] Counter (angka yang naik setiap kejadian) selalu menyala dan langsung bisa digrafikkan, jadi kapan error mulai naik terlihat sekali lihat tanpa menghitung baris log.

## monitor-server-resources-only

**Keyakinan keliru:** Memantau CPU, memori, dan disk sudah cukup untuk tahu toko sehat.

**Kenapa keliru:** Angka mesin itu penyebab yang mungkin, bukan yang dirasakan pembeli. Metode RED mengukur sisi pengguna: rate, error, dan duration per service, sedangkan angka mesin melengkapinya sebagai sisi lain.[^grafana-red-method] Alert sebaiknya terutama dipasang pada gejala, dan sinyal penyebab dipakai untuk melacak sebabnya.[^google-sre-book-monitoring-ch6]

## deeper-check-always-better

**Keyakinan keliru:** Semakin banyak yang diperiksa health check, semakin baik, dan hasilnya boleh langsung memicu restart otomatis.

**Kenapa keliru:** Dependency check bisa memberi alarm keliru kalau yang mati adalah dependency-nya, bukan servernya sendiri.[^aws-builders-implementing-health-checks] Otomasi yang bereaksi pada hasil check juga perlu batas dan umpan balik ke manusia.[^aws-builders-implementing-health-checks] Me-restart aplikasi tidak menghidupkan database yang mati, jadi hasil check seperti ini lebih cocok untuk alert.

## monitor-everything

**Keyakinan keliru:** Makin banyak metric dan alert yang dipasang, makin aman toko dipantau.

**Kenapa keliru:** Monitoring yang terus membesar menjadi sulit diubah dan jadi beban perawatan. Metric yang tidak muncul di dashboard mana pun dan tidak memicu alert apa pun sebaiknya dihapus.[^google-sre-book-monitoring-ch6] Alert yang terlalu sering berbunyi juga melatih orang untuk mengabaikannya.[^google-sre-book-monitoring-ch6]
