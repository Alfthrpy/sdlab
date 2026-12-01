---
concept: backup-recovery
title: Backup dan recovery dasar
sources:
  - pg-docs-backup-restore
  - mysql-84-backup-recovery
  - atlassian-pir-april-2022
  - {id: google-sre-book-data-integrity-ch26, loc: "Ch. 26: Backups Versus Archives; Challenges of Maintaining Data Integrity Deep and Wide; Second Layer: Backups and Their Related Recovery Methods; Knowing That Data Recovery Will Work"}
status: review
---

*Backup* adalah salinan data yang disimpan terpisah dan tidak ikut berubah, sehingga bisa mengembalikan keadaan sebelum kerusakan. Untuk toko satu mesin, backup terjadwal ke tempat lain ditambah satu latihan pemulihan sudah cukup.

Lanjutkan toko online dari lesson sebelumnya: satu aplikasi dan satu database di satu mesin. Misalkan suatu sore skrip perawatan menjalankan `DELETE FROM orders` tanpa `WHERE`. Semua pesanan lenyap.

## Tahap 1: salinan mana yang menolong?

*Replica* (disebut juga mirror) adalah mesin kedua yang menyalin setiap perubahan dari mesin utama secara otomatis. Kalau disk mesin utama mati, replica masih punya datanya. Tetapi DELETE tadi ikut tersalin, jadi replica juga kosong. Baris rusak dan delete yang keliru terdorong ke semua salinan, sering sebelum kamu sadar.[^google-sre-book-data-integrity-ch26]

Backup diambil pada satu saat dan disimpan terpisah, jadi pesanan kemarin masih utuh di sana. Maka replica melindungi dari matinya satu mesin, sedangkan backup melindungi dari data yang salah.[^atlassian-pir-april-2022] Cara kerja replica dibahas di Unit 3.

Backup di disk yang sama ikut hilang saat disk itu rusak, jadi simpan di mesin atau lokasi lain.[^google-sre-book-data-integrity-ch26]

## Tahap 2: seberapa sering?

*RPO* adalah batas data terbaru yang boleh hilang, dihitung dalam waktu. *RTO* adalah batas waktu sampai data kembali dan bisa dipakai pelanggan.[^atlassian-pir-april-2022] Misalkan pemilik toko menerima kehilangan paling banyak satu jam pesanan, dan toko boleh mati paling lama dua jam (angka contoh).

Data terbaru berisiko sampai sempat disalin.[^google-sre-book-data-integrity-ch26] Kalau backup hanya sekali sehari pukul 02.00 dan DELETE terjadi pukul 17.00, pesanan 15 jam hilang. Itu melampaui RPO satu jam. Jadi jarak antar backup tidak boleh lebih panjang dari RPO.

Backup penuh tiap jam membebani database yang sedang melayani pengguna.[^google-sre-book-data-integrity-ch26] Maka toko membuat satu backup penuh di jam sepi, lalu tiap jam menyalin *incremental*, yaitu perubahan sejak backup sebelumnya. PostgreSQL dan MySQL menyediakannya lewat log perubahan.[^pg-docs-backup-restore][^mysql-84-backup-recovery] Saat memulihkan, muat backup penuh dulu, lalu terapkan log sampai saat yang dipilih.[^mysql-84-backup-recovery]

RTO dihitung dengan cara lain. Memulihkan kemungkinan besar selama membuat backup-nya.[^google-sre-book-data-integrity-ch26] Misalkan memuat dump penuh toko butuh tiga jam. Maka RTO dua jam terlewati, seberapa sering pun backup dibuat. Kamu perlu metode yang lebih cepat atau salinan yang lebih dekat.[^google-sre-book-data-integrity-ch26]

Harganya: jadwal rapat memakai lebih banyak ruang dan beban. Kalau toko menerima kehilangan sehari pesanan, satu backup penuh harian sudah cukup.

## Tahap 3: sudah pernah dicoba?

Backup yang tiap malam selesai tanpa error belum terbukti aman. Backup bisa rusak diam-diam: filenya kosong, datanya tidak lengkap, atau pemulihannya tidak selesai dalam waktu wajar.[^google-sre-book-data-integrity-ch26] Kamu baru tahu bisa pulih setelah benar-benar memulihkan.[^google-sre-book-data-integrity-ch26]

Karena itu latih pemulihan. Pulihkan backup terbaru ke mesin terpisah, periksa datanya, misalnya jumlah baris `orders`, lalu catat lamanya dan bandingkan dengan RTO. Mulai manual, lalu otomatiskan agar tidak terlewat.[^google-sre-book-data-integrity-ch26]

Latih juga dengan ukuran sebenarnya. Pada April 2022 skrip ber-ID tertukar menghapus 883 situs Atlassian. Mereka bisa memulihkan satu situs, tetapi belum punya cara memulihkan ratusan sekaligus, dan sebagian pelanggan menunggu sampai 14 hari.[^atlassian-pir-april-2022] Harga latihan adalah mesin cadangan dan waktu, tetapi kegagalan yang ketahuan saat latihan masih bisa diperbaiki.[^google-sre-book-data-integrity-ch26]

## Lebih dalam

Jarak antar backup hanyalah batas atas. Backup yang butuh waktu lama untuk dibuat juga memperlebar jendela kehilangan, jadi beri jarak lebih rapat dari RPO.[^google-sre-book-data-integrity-ch26]

PostgreSQL punya dua jalur. Dump logis bisa dimuat ke versi lain, tetapi tidak bisa jadi dasar pemutaran ulang WAL.[^pg-docs-backup-restore] Pemulihan sampai titik waktu memakai backup dasar plus arsip WAL, dan perintah arsip harus berhasil hanya jika berkas benar-benar tersimpan.[^pg-docs-backup-restore] Pemuatan dump biasa jalan terus setelah error kecuali diminta berhenti, jadi pemulihan yang sebagian bisa tak terlihat.[^pg-docs-backup-restore] Periksa hasil pemulihan.

MySQL 8.4 mengaktifkan binary log secara bawaan. Kalau log itu satu perangkat dengan data, perubahan sejak salinan log terakhir ikut hilang bersama disk.[^mysql-84-backup-recovery] Crash recovery InnoDB hanya menangani OS crash dan listrik padam, bukan disk rusak atau kesalahan pengguna.[^mysql-84-backup-recovery] MySQL sendiri tidak menjadwalkan backup, jadi jadwalnya memakai alat luar.[^mysql-84-backup-recovery]

Atlassian menyatakan RPO satu jam terpenuhi, dengan kehilangan data paling banyak 5 menit sebelum penghapusan. Angka RTO-nya tidak disebut di laporan itu. Pada 57 pelanggan yang dipulihkan awal, sebagian database kembali ke titik yang lebih awal dari target lima menit itu.[^atlassian-pir-april-2022]

Lama backup disimpan juga keputusan. Bug aplikasi kadang baru ketahuan berbulan-bulan kemudian, dan Google memilih 30 sampai 90 hari untuk banyak layanan.[^google-sre-book-data-integrity-ch26]
