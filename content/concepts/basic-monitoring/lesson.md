---
concept: basic-monitoring
title: Monitoring dasar - log, metrik, dan health check
sources:
  - {id: google-sre-book-monitoring-ch6, loc: "Symptoms Versus Causes; The Four Golden Signals; Worrying About Your Tail; As Simple as Possible, No Simpler; Tying These Principles Together"}
  - prometheus-instrumentation-practices
  - aws-builders-implementing-health-checks
  - pg-docs-monitoring-stats
  - owasp-logging-cheat-sheet
  - grafana-red-method
status: review
---

Log, metric, dan health check menjawab tiga pertanyaan berbeda tentang satu masalah: apa yang terjadi, seberapa sering, dan apakah service bisa dipakai sekarang.

## Satu masalah, tiga alat

Misalkan toko online dari lesson sebelumnya, dengan satu aplikasi dan satu database di satu mesin, mulai gagal di halaman checkout pukul 14.05. Kamu perlu tahu apa yang rusak, seberapa parah, dan apakah sudah pulih.

*Log* adalah catatan satu kejadian: kapan, apa, dan pada request mana. Contohnya `14:05:12 req=a81f checkout gagal: koneksi database ditolak`. Beri tiap request satu id supaya barisnya bisa dilacak.[^owasp-logging-cheat-sheet] Jangan catat password, token, atau data kartu.[^owasp-logging-cheat-sheet] Satu baris memberi sebab untuk satu request, tetapi tidak memberi tahu apakah itu terjadi sekali atau di setiap request.

*Metric* adalah angka yang dihitung terus-menerus dan bisa digrafikkan. Ia menjawab seberapa sering dan sejak kapan, hal yang tidak dijawab satu baris log.[^prometheus-instrumentation-practices] Grafik request gagal menunjukkan 0% sampai 14.05, lalu 40%. Sekarang kamu tahu skalanya dan kapan mulainya, jadi kamu bisa memeriksa apa yang berubah sekitar jam itu.

*Health check* adalah alamat seperti `/health` yang dipanggil program pemantau (monitor) tiap menit. Ia hanya menjawab satu hal: sehat atau tidak, saat ini.[^aws-builders-implementing-health-checks] Ia tidak menjelaskan sebab dan tidak menyimpan riwayat.

## Metric minimum: rate, error, duration

Mulailah dengan tiga metric per service, yang disebut metode *RED*. Rate adalah jumlah request per detik, error adalah persentase request yang gagal, dan duration adalah lama request.[^grafana-red-method] Error dan duration langsung dirasakan pembeli: error tinggi berarti halaman gagal, duration tinggi berarti situs lambat.[^grafana-red-method] Pasang alert (notifikasi otomatis ke kamu) terutama pada gejala seperti ini, bukan pada tebakan penyebab.[^google-sre-book-monitoring-ch6]

Di toko tadi, error 40% sementara rate dan duration normal. Itu gejalanya. Penyebabnya baru kelihatan di log. Perhatikan bahwa duration tetap normal: request yang gagal cepat tidak menaikkan duration, jadi duration normal tidak membuktikan database sehat.[^google-sre-book-monitoring-ch6]

Hati-hati membaca duration sebagai rata-rata. Kalau satu dari seratus request butuh 5 detik dan sisanya cepat, rata-ratanya tetap bisa sekitar 100 ms.[^google-sre-book-monitoring-ch6] Pada 1.000 request per detik itu berarti sekitar 10 pembeli menunggu lama setiap detik, dan angka rata-rata tidak menunjukkannya. Lihat sebaran waktunya, bukan rata-ratanya saja. Cara membacanya dibahas di lesson percentile nanti.

## Health check: hidup atau sehat?

Misalkan `/health` hanya membalas 200 selama proses aplikasi berjalan. Itu *liveness check*: ia memeriksa bahwa proses ada dan port menjawab.[^aws-builders-implementing-health-checks] Pukul 14.05 proses aplikasi tetap hidup, jadi `/health` tetap hijau padahal checkout gagal.

*Dependency check* menguji juga apa yang dibutuhkan service, misalnya menjalankan query `SELECT 1` ke database.[^aws-builders-implementing-health-checks] Check ini berubah merah pukul 14.05, dan itu yang kamu inginkan.

Satu hal perlu dijaga: jangan hubungkan hasil check ini ke restart otomatis. Me-restart aplikasi tidak menghidupkan database, jadi pakai hasilnya untuk memberi tahu kamu.

## Kapan cukup

Untuk toko kecil, satu dashboard (halaman grafik) dengan tiga metric RED, log dengan request id, dan satu dependency check sudah cukup. Metric yang tidak muncul di dashboard maupun alert sebaiknya dihapus, karena monitoring yang terus membesar jadi sulit diubah dan beban perawatan.[^google-sre-book-monitoring-ch6] Kalau kamu bekerja sendirian tanpa jadwal jaga, kirim alert ke chat atau email dan buka dashboard tiap hari.

## Lebih dalam

RED setara tiga dari empat golden signals Google: traffic sama dengan rate, latency sama dengan duration, ditambah saturation.[^grafana-red-method] Saturation adalah seberapa penuh resource yang paling terbatas.[^google-sre-book-monitoring-ch6] Untuk service yang melayani request, metric kuncinya adalah jumlah query, jumlah error, dan latency.[^prometheus-instrumentation-practices]

Pisahkan latency request sukses dari yang gagal, karena error yang cepat membuat rata-rata tampak bagus.[^google-sre-book-monitoring-ch6] Error juga bukan hanya HTTP 500: halaman 200 berisi data salah tetap error, dan hitungan 500 di load balancer tidak menangkapnya; itu butuh tes menyeluruh dari sisi pengguna.[^google-sre-book-monitoring-ch6]

Counter hanya naik dan kembali nol saat proses restart, jadi ambil laju per detiknya.[^prometheus-instrumentation-practices] Statistik PostgreSQL juga kumulatif dan direset setelah crash, jadi laju butuh dua sampel.[^pg-docs-monitoring-stats] Untuk mencari sebab di database, `pg_stat_activity` menampilkan satu baris per proses server, lengkap dengan state seperti `idle in transaction`.[^pg-docs-monitoring-stats]

Dependency check bisa memberi alarm keliru kalau yang mati adalah dependency-nya, bukan servernya. Pada banyak server di belakang load balancer, semuanya bisa dicabut sekaligus; dan tanpa perlindungan fail-open, dependency yang sebenarnya opsional berubah menjadi wajib.[^aws-builders-implementing-health-checks] Di satu mesin ini tidak terjadi, karena toko memang tidak berfungsi tanpa database. Tim besar dengan jadwal jaga menilai alert lewat email cepat menjadi noise, sehingga tidak mengandalkannya.[^google-sre-book-monitoring-ch6]
