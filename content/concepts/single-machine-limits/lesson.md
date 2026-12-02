---
concept: single-machine-limits
title: Batas satu mesin dan cara mengenalinya
sources:
  - gregg-use-method
  - pg-docs-kernel-resources
  - craver-stack-overflow-architecture-2016
  - aws-startups-scaling-part1-primer
  - aws-docs-ec2-memory-optimized-specs
  - aws-docs-ec2-general-purpose-specs
  - aws-ec2-price-list-us-east-1
status: review
---

Satu mesin akhirnya kehabisan satu resource lebih dulu daripada yang lain. Mengetahui yang mana menentukan apakah mesin yang lebih besar sudah cukup.

## Mencari resource yang penuh

Misalkan toko online dari lesson sebelumnya, dengan satu aplikasi dan satu PostgreSQL di satu mesin 4 vCPU, mengadakan promo. Dashboard RED menunjukkan duration naik dan error mulai muncul. Gejalanya jelas, tetapi resource mana yang penuh belum diketahui. Resource itu disebut *bottleneck*: bagian yang penuh lebih dulu dan membatasi seluruh sistem.

*USE method* mengajukan tiga pertanyaan untuk satu resource.[^gregg-use-method] *Utilization* adalah seberapa sibuk resource itu. *Saturation* adalah seberapa banyak pekerjaan yang menunggu karena resource tidak sanggup melayaninya sekarang, biasanya berupa antrean.[^gregg-use-method] Pertanyaan ketiga: berapa kali error terjadi pada resource itu.[^gregg-use-method]

Toko punya empat resource untuk diperiksa:

- CPU: persentase waktu sibuk, dan panjang antrean proses yang menunggu giliran.[^gregg-use-method]
- Memori: memori bebas yang tersisa, dan paging atau swapping sebagai tanda saturation.[^gregg-use-method] Kalau RAM dan swap habis, Linux bisa mematikan proses, termasuk database.[^pg-docs-kernel-resources]
- Disk: persentase waktu sibuk, panjang antrean tunggu, dan error perangkat.[^gregg-use-method]
- Koneksi: PostgreSQL menjalankan satu proses per koneksi, jadi koneksi memakai memori dan proses mesin.[^pg-docs-kernel-resources] Batas software seperti thread pool boleh diperlakukan sebagai resource.[^gregg-use-method] Pool koneksi dibaca sama: utilization adalah koneksi terpakai, saturation adalah request yang menunggu koneksi.

Misalkan pukul 14.30 hasilnya begini. CPU 97% sibuk dengan antrean panjang. Memori tanpa swapping. Disk sibuk 15%. Lima dari sembilan koneksi terpakai dan tidak ada yang menunggu. Bottleneck-nya CPU. Resource dengan utilization rendah, tanpa saturation dan error, bisa dicoret dari daftar tersangka.[^gregg-use-method]

Utilization rendah belum tentu aman. Rata-rata lima menit pernah menunjukkan CPU paling tinggi 80%, padahal CPU 100% selama beberapa detik dan latency memburuk.[^gregg-use-method] Periksa saturation juga, dan pakai rata-rata yang pendek.

## Cukupkah mesin yang lebih besar?

Langkah paling sederhana adalah *vertical scaling*: pindah ke mesin yang lebih besar. Di AWS caranya menghentikan mesin, mengganti tipe, lalu menyalakannya lagi, dan itu memakan beberapa menit.[^aws-startups-scaling-part1-primer] Selama itu toko mati.

Misalkan promo berikutnya diperkirakan tiga kali lebih ramai. CPU 97% dikali tiga jauh melewati 100%. Mesin 16 vCPU punya empat kali kapasitas, jadi CPU kira-kira 73%. Harganya: di keluarga tipe m7i, harga naik sebanding ukuran. Per November 2026, m7i.xlarge (4 vCPU, 16 GiB) sekitar USD 147 per bulan dan m7i.4xlarge (16 vCPU, 64 GiB) sekitar USD 589.[^aws-ec2-price-list-us-east-1]

Berapa jauh langkah ini bisa diulang? Tipe umum m8i.96xlarge punya 384 vCPU dan 1.536 GiB memori, sekitar USD 14.800 per bulan.[^aws-docs-ec2-general-purpose-specs][^aws-ec2-price-list-us-east-1] Tipe memory optimized mencapai 32.768 GiB.[^aws-docs-ec2-memory-optimized-specs] Pada 2015 tipe terbesar yang disebut AWS hanya sekitar 40 vCPU dan 244 GB, jadi plafon ini terus naik.[^aws-startups-scaling-part1-primer] Stack Overflow melayani lebih dari 200 juta request HTTP sehari pada 2016 dengan server database yang RAM-nya 384 sampai 768 GB.[^craver-stack-overflow-architecture-2016] Plafonnya jauh di atas kebutuhan toko, jadi untuk toko ini vertical scaling cukup dan paling murah dikerjakan.

Ada tiga harga yang dibayar. Satu mesin besar tetap satu titik kegagalan: kalau mati, toko mati.[^aws-startups-scaling-part1-primer] Mesin lebih besar tidak menolong kalau yang penuh bukan resource mesin, misalnya satu query lambat atau pool yang kekecilan. Dan resize butuh downtime beberapa menit. Kalau kebutuhanmu mendekati plafon, atau toko tidak boleh mati walau beberapa menit, kamu perlu lebih dari satu mesin.

## Lebih dalam

USE adalah penyaring awal, bukan diagnosis lengkap. Penulisnya menyebut metode ini tidak menyelesaikan semua jenis masalah.[^gregg-use-method] Query lambat dan lock contention lolos dari tiga pertanyaan itu. Kata utilization punya dua arti, waktu sibuk atau fraksi kapasitas yang terpakai; pilih satu per grafik.[^gregg-use-method]

Di atas sekitar 70%, utilization bisa mulai bermasalah, karena rata-rata menyembunyikan lonjakan dan resource yang tidak bisa disela, seperti disk, lebih sering antre. Itu petunjuk, bukan batas keras.[^gregg-use-method]

Satu vCPU di tipe m7i adalah satu hardware thread, jadi mesin 4 vCPU hanya punya 2 core fisik.[^aws-docs-ec2-general-purpose-specs] Ingat ini saat memakai rumus ukuran pool.

Harga di atas adalah On-Demand, Linux, us-east-1, dari daftar yang terbit 14 November 2026, tanpa storage, transfer, atau diskon.[^aws-ec2-price-list-us-east-1] Harga per vCPU tetap di keluarga m7i, tetapi u7in-32tb.224xlarge sekitar delapan kali lebih mahal per vCPU. Tipe memory optimized terbesar (1.920 vCPU) tidak punya harga di daftar itu. Tipe sebesar itu jarang masuk akal untuk toko biasa.

Server Stack Overflow berada di hardware sendiri dan semuanya redundan di dua data center, jadi itu bukan contoh satu mesin.[^craver-stack-overflow-architecture-2016]
