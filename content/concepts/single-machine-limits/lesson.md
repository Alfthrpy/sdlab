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

Misalkan toko online dari lesson sebelumnya, dengan satu aplikasi dan satu PostgreSQL di satu mesin 4 vCPU (kira-kira 4 thread prosesor), mengadakan promo. Dashboard RED menunjukkan duration naik dan error mulai muncul. Gejalanya jelas, tetapi resource mana yang penuh belum diketahui. Resource itu disebut *bottleneck*: bagian yang penuh lebih dulu dan membatasi seluruh sistem.

*USE method* mengajukan tiga pertanyaan untuk satu resource.[^gregg-use-method] *Utilization* adalah seberapa sibuk resource itu. *Saturation* adalah tanda resource sudah penuh: ada pekerjaan yang harus antre karena belum bisa dilayani.[^gregg-use-method] Yang ketiga adalah error, yaitu berapa kali resource itu melaporkan kegagalan.[^gregg-use-method]

Langkahnya: daftar semua resource, periksa tiap satu, catat yang mencurigakan, lalu putuskan apakah beban dikurangi atau resource itu ditingkatkan.[^gregg-use-method] Toko punya empat resource:

- CPU: persentase waktu sibuk, dan panjang antrean proses yang menunggu giliran.[^gregg-use-method]
- Memori: memori bebas yang tersisa, dan paging atau swapping (sistem operasi memindahkan isi memori ke disk karena RAM habis) sebagai tanda saturation.[^gregg-use-method] Kalau RAM dan swap habis, Linux bisa mematikan proses, termasuk database.[^pg-docs-kernel-resources]
- Disk: persentase waktu sibuk, panjang antrean tunggu, dan error perangkat.[^gregg-use-method]
- Koneksi: PostgreSQL menjalankan satu proses per koneksi, jadi koneksi memakai memori dan proses mesin.[^pg-docs-kernel-resources] Batas software seperti jumlah thread yang boleh jalan bersamaan boleh diperlakukan sebagai resource.[^gregg-use-method] Pool koneksi dibaca sama: utilization adalah koneksi terpakai, saturation adalah request yang menunggu koneksi.

Misalkan pukul 14.30 hasilnya begini. CPU 97% sibuk dengan antrean panjang. Memori tanpa swapping. Disk sibuk 15%. Lima dari sembilan koneksi terpakai dan tidak ada yang menunggu. Bottleneck-nya CPU. Resource dengan utilization rendah, tanpa saturation dan error, bisa dicoret dari daftar tersangka.[^gregg-use-method]

Utilization rendah belum tentu aman. Rata-rata lima menit pernah menunjukkan CPU paling tinggi 80%, padahal CPU 100% selama beberapa detik dan latency memburuk.[^gregg-use-method] Periksa saturation juga, dan pakai rata-rata yang pendek.

## Cukupkah mesin yang lebih besar?

Langkah paling sederhana adalah *vertical scaling*: pindah ke mesin yang lebih besar. Di AWS caranya menghentikan mesin, mengganti tipe, lalu menyalakannya lagi, dan itu memakan beberapa menit.[^aws-startups-scaling-part1-primer] Selama itu toko mati.

Misalkan promo berikutnya diperkirakan tiga kali lebih ramai. CPU sudah 97% dan antre, jadi beban sebenarnya lebih tinggi dari angka itu, dan tiga kali lipatnya jauh melewati 100%. Mesin 16 vCPU punya empat kali kapasitas, jadi CPU di sana paling sedikit sekitar 73%, dan bisa lebih tinggi karena beban sebenarnya tidak terukur. Hitungan sebanding ini berlaku untuk CPU; memori, disk, dan jaringan perlu dicek sendiri dengan data USE-nya. Harganya: di keluarga tipe m7i, harga naik sebanding ukuran. Per November 2026, m7i.xlarge (4 vCPU, 16 GiB) sekitar USD 147 per bulan dan m7i.4xlarge (16 vCPU, 64 GiB) sekitar USD 589.[^aws-ec2-price-list-us-east-1]

Berapa jauh langkah ini bisa diulang? Tipe umum m8i.96xlarge punya 384 vCPU dan 1.536 GiB memori, sekitar USD 14.800 per bulan.[^aws-docs-ec2-general-purpose-specs][^aws-ec2-price-list-us-east-1] Tipe memory optimized mencapai 32.768 GiB.[^aws-docs-ec2-memory-optimized-specs] Plafonnya jauh di atas kebutuhan toko, jadi untuk toko ini vertical scaling cukup dan paling murah dikerjakan.

Ada tiga harga yang dibayar. Satu mesin besar tetap satu titik kegagalan: kalau mati, toko mati.[^aws-startups-scaling-part1-primer] Mesin lebih besar tidak menolong kalau yang penuh bukan resource mesin, misalnya satu query lambat atau pool yang kekecilan. Dan resize butuh downtime beberapa menit. Kalau kebutuhanmu mendekati plafon, atau toko tidak boleh mati walau beberapa menit, kamu perlu lebih dari satu mesin.

## Lebih dalam

USE adalah penyaring awal, bukan diagnosis lengkap. Penulisnya menyebut metode ini tidak menyelesaikan semua jenis masalah.[^gregg-use-method] Query yang lambat sulit terbaca lewat tiga pertanyaan itu. Kata utilization punya dua arti, waktu sibuk atau fraksi kapasitas yang terpakai; pilih satu per grafik.[^gregg-use-method]

Di atas sekitar 70%, utilization bisa mulai bermasalah, karena rata-rata menyembunyikan lonjakan dan resource yang tidak bisa disela, seperti disk, lebih sering antre. Itu petunjuk, bukan batas keras.[^gregg-use-method]

Satu vCPU di tipe m7i adalah satu hardware thread, jadi mesin 4 vCPU hanya punya 2 core fisik.[^aws-docs-ec2-general-purpose-specs] Lesson connection pooling memakai "4 core" sebagai contoh hitungan; untuk mesin sungguhan, cek dulu berapa core fisiknya sebelum memakai rumus ukuran pool.

Harga di atas adalah On-Demand, Linux, us-east-1, dari daftar yang terbit 14 November 2026, tanpa storage, transfer, atau diskon; harga bulanan dihitung dari harga per jam dikali 730 jam.[^aws-ec2-price-list-us-east-1] Harga per vCPU tetap di keluarga m7i, tetapi u7in-32tb.224xlarge sekitar delapan kali lebih mahal per vCPU, karena harganya dihitung untuk memori yang sangat besar.[^aws-ec2-price-list-us-east-1] Tipe memory optimized terbesar (1.920 vCPU) tidak punya harga di daftar itu.[^aws-docs-ec2-memory-optimized-specs][^aws-ec2-price-list-us-east-1] Tipe sebesar itu jarang masuk akal untuk toko biasa.

Plafon ini terus naik: pada 2015 tipe terbesar yang disebut AWS hanya sekitar 40 vCPU dan 244 GB.[^aws-startups-scaling-part1-primer] Stack Overflow melayani lebih dari 200 juta request HTTP sehari pada 2016 dengan server database yang RAM-nya 384 sampai 768 GB, tetapi servernya berada di hardware sendiri dan semuanya redundan di dua data center, jadi itu bukan contoh satu mesin.[^craver-stack-overflow-architecture-2016]
