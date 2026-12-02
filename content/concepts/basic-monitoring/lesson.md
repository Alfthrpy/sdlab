---
concept: basic-monitoring
title: Monitoring dasar - log, metrik, dan health check
sources:
  - {id: google-sre-book-monitoring-ch6, loc: "Symptoms Versus Causes; The Four Golden Signals; Worrying About Your Tail; As Simple as Possible, No Simpler"}
  - prometheus-instrumentation-practices
  - aws-builders-implementing-health-checks
  - pg-docs-monitoring-stats
  - owasp-logging-cheat-sheet
  - grafana-red-method
status: draft
---

Log, metric, dan health check menjawab tiga pertanyaan berbeda tentang satu masalah: apa yang terjadi, seberapa sering, dan apakah service bisa dipakai sekarang. Tanpa ketiganya, kamu baru tahu toko bermasalah saat pembeli mengeluh.

## Satu masalah, tiga alat

Misalkan toko online dari lesson sebelumnya, dengan satu aplikasi dan satu database di satu mesin, mulai gagal di halaman checkout pukul 14.05. Kamu perlu tahu apa yang rusak, seberapa parah, dan apakah sudah pulih.

*Log* adalah catatan satu kejadian: kapan, apa, dan pada request mana. Contohnya `14:05:12 req=a81f checkout gagal: koneksi database ditolak`. Beri tiap request satu id supaya barisnya bisa dilacak. Jangan catat password, token, atau data kartu.[^owasp-logging-cheat-sheet] Satu baris memberi sebab untuk satu request, tetapi tidak memberi tahu apakah itu terjadi sekali atau di setiap request.

*Metric* adalah angka yang dihitung terus-menerus dan bisa digrafikkan. Ia menjawab seberapa sering dan sejak kapan, hal yang tidak dijawab satu baris log.[^prometheus-instrumentation-practices] Grafik request gagal menunjukkan 0% sampai 14.05, lalu 40%. Sekarang kamu tahu skalanya dan kapan mulainya, jadi kamu bisa memeriksa apa yang berubah sekitar jam itu.[^google-sre-book-monitoring-ch6]

*Health check* adalah alamat seperti `/health` yang dipanggil monitor tiap menit. Ia hanya menjawab satu hal: sehat atau tidak, saat ini. Ia tidak menjelaskan sebab dan tidak menyimpan riwayat.

## Metric minimum: rate, error, duration

Mulailah dengan tiga metric per service, yang disebut metode *RED*. Rate adalah jumlah request per detik, error adalah jumlah yang gagal, dan duration adalah lama request.[^grafana-red-method] Ketiganya mewakili yang dialami pembeli: error tinggi berarti halaman gagal, duration tinggi berarti situs lambat.[^grafana-red-method] Pasang alert terutama pada gejala seperti ini, bukan pada tebakan penyebab.[^google-sre-book-monitoring-ch6]

Di toko tadi, error 40% sementara rate dan duration normal. Itu gejalanya. Penyebabnya baru kelihatan di log.

Hati-hati dengan duration. Rata-rata 100 ms pada 1.000 request per detik bisa berjalan bersama 1% request yang butuh 5 detik.[^google-sre-book-monitoring-ch6] Lihat sebaran waktunya, bukan rata-ratanya saja. Cara membacanya dibahas di lesson percentile nanti.

## Health check: hidup atau sehat?

Misalkan `/health` hanya membalas 200 selama proses aplikasi berjalan. Itu *liveness check*: ia memeriksa bahwa proses ada dan port menjawab.[^aws-builders-implementing-health-checks] Pukul 14.05 proses aplikasi tetap hidup, jadi `/health` tetap hijau padahal checkout gagal.

*Dependency check* menguji juga apa yang dibutuhkan service, misalnya menjalankan query `SELECT 1` ke database.[^aws-builders-implementing-health-checks] Check ini berubah merah pukul 14.05, dan itu yang kamu inginkan.

Harganya: dependency check bisa memberi alarm keliru kalau yang mati adalah dependency-nya, bukan servernya.[^aws-builders-implementing-health-checks] Di satu mesin itu masih tepat, karena toko memang tidak berfungsi tanpa database. Tetapi jangan hubungkan hasilnya ke restart otomatis. Me-restart aplikasi tidak menghidupkan database, jadi pakai hasilnya untuk memberi tahu kamu.

## Kapan cukup

Untuk toko kecil, satu dashboard dengan tiga metric RED, log dengan request id, dan satu dependency check sudah cukup. Metric yang tidak muncul di dashboard maupun alert sebaiknya dihapus, karena monitoring yang terus membesar jadi rapuh.[^google-sre-book-monitoring-ch6] Kalau kamu bekerja sendirian tanpa jadwal jaga, kirim alert ke chat atau email dan buka dashboard tiap hari.

## Lebih dalam

Google menambah satu sinyal ke tiga di atas: saturation, yaitu seberapa penuh resource yang paling terbatas. Dalam namanya, traffic setara rate dan latency setara duration.[^google-sre-book-monitoring-ch6] Halaman Prometheus menyebut "queries, errors, latency" untuk service yang melayani request.[^prometheus-instrumentation-practices]

Pisahkan latency request sukses dari yang gagal, karena error yang cepat membuat rata-rata tampak bagus. Error juga bukan hanya HTTP 500: halaman 200 berisi data salah dan request yang lebih lambat dari janji ikut dihitung. Counter di load balancer tidak melihat keduanya.[^google-sre-book-monitoring-ch6]

Counter hanya naik dan kembali nol saat proses restart, jadi ambil laju per detiknya.[^prometheus-instrumentation-practices] Statistik PostgreSQL juga kumulatif dan direset setelah crash, jadi laju butuh dua sampel.[^pg-docs-monitoring-stats] Untuk mencari sebab di database, `pg_stat_activity` menampilkan satu baris per proses server, lengkap dengan state seperti `idle in transaction`.[^pg-docs-monitoring-stats]

Dependency check juga bisa mengubah dependency yang sebenarnya opsional menjadi wajib.[^aws-builders-implementing-health-checks] Bab SRE ditulis untuk tim besar dengan jadwal jaga; di sana email alert dianggap cepat jadi noise.[^google-sre-book-monitoring-ch6]
