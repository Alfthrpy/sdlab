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

*Backup* adalah salinan data yang disimpan terpisah dan tidak ikut berubah, sehingga bisa mengembalikan keadaan sebelum kerusakan. Untuk toko satu mesin, backup terjadwal ke tempat lain ditambah latihan pemulihan berkala sudah cukup.

Lanjutkan toko online dari lesson sebelumnya: satu aplikasi dan satu database di satu mesin. Misalkan suatu sore skrip perawatan menjalankan `DELETE FROM orders` tanpa `WHERE`. Semua pesanan lenyap.

## Tahap 1: salinan mana yang menolong?

*Replica* adalah mesin kedua yang menyalin setiap perubahan dari mesin utama secara otomatis. Kalau disk mesin utama mati, replica masih punya datanya. Tetapi DELETE tadi ikut tersalin dalam hitungan detik, sebelum ada yang sempat menghentikannya, jadi replica juga kosong. Baris yang rusak menyebar dengan cara yang sama.[^google-sre-book-data-integrity-ch26]

Backup diambil pada satu saat dan disimpan terpisah, jadi pesanan kemarin masih utuh di sana. Maka replica melindungi dari matinya satu mesin, sedangkan backup melindungi dari data yang salah.[^atlassian-pir-april-2022] Cara kerja replica dibahas di Unit 3.

Backup di disk yang sama ikut hilang saat disk itu rusak, jadi simpan di mesin atau lokasi lain.[^google-sre-book-data-integrity-ch26]

## Tahap 2: seberapa sering?

*RPO* adalah batas data terbaru yang boleh hilang, dihitung dalam waktu. *RTO* adalah batas waktu sampai data kembali dan bisa dipakai pelanggan.[^atlassian-pir-april-2022] Misalkan pemilik toko menerima kehilangan paling banyak satu jam pesanan, dan toko boleh mati paling lama dua jam (angka contoh).

Data terbaru berisiko sampai sempat disalin.[^google-sre-book-data-integrity-ch26] Kalau backup hanya sekali sehari pukul 02.00 dan DELETE terjadi pukul 17.00, pesanan 15 jam hilang. Itu melampaui RPO satu jam. Jadi jarak antar backup tidak boleh lebih panjang dari RPO.

Backup penuh menyalin seluruh data, dan database harus tetap melayani pengguna selama itu.[^google-sre-book-data-integrity-ch26] Maka toko membuat satu backup penuh di jam sepi. Sesudahnya tiap jam toko menyalin *incremental*, yaitu perubahan sejak backup sebelumnya.[^google-sre-book-data-integrity-ch26] Database mencatat perubahan itu di sebuah *log*, dan log itu dipakai untuk incremental.[^mysql-84-backup-recovery] Saat memulihkan, muat backup penuh dulu, lalu terapkan log sampai saat yang dipilih.[^mysql-84-backup-recovery]

RTO punya hitungan lain: berapa lama data dimuat kembali. Lama itu kira-kira sama dengan lama membuat backup yang sama.[^google-sre-book-data-integrity-ch26] Misalkan memuat backup penuh toko ke mesin baru butuh tiga jam. Maka RTO dua jam terlewati, dan backup yang lebih sering tidak mempercepatnya. Kamu perlu metode yang lebih cepat atau salinan yang disimpan lebih dekat ke database, di penyimpanan lokal.[^google-sre-book-data-integrity-ch26]

Harganya: jadwal rapat memakai lebih banyak ruang dan beban.[^google-sre-book-data-integrity-ch26][^mysql-84-backup-recovery] Makin banyak incremental, makin lama memulihkan, sebab semuanya diterapkan satu per satu.[^mysql-84-backup-recovery] Kalau toko menerima kehilangan sehari pesanan, satu backup penuh harian sudah cukup.

## Tahap 3: sudah pernah dicoba?

Skrip backup yang tiap malam selesai tanpa error belum membuktikan apa-apa. Jalur pemulihan bisa rusak tanpa tanda, dan kamu baru tahu saat membutuhkannya. Yang bisa salah: file kosong, data kurang, atau pemuatan yang memakan waktu terlalu lama.[^google-sre-book-data-integrity-ch26] Pemulihan baru terbukti kalau kamu benar-benar menjalankannya.[^google-sre-book-data-integrity-ch26]

Karena itu latih pemulihan. Pulihkan backup terbaru ke mesin terpisah, periksa datanya, misalnya jumlah baris `orders`, lalu catat lamanya dan bandingkan dengan RTO. Mulai dengan latihan manual. Otomatiskan setelah itu, karena tes manual jarang dijalankan cukup sering.[^google-sre-book-data-integrity-ch26]

Latih juga dengan ukuran sebenarnya. Atlassian bisa memulihkan satu situs, tetapi belum pernah memulihkan ratusan sekaligus. Ketika skrip keliru menghapus 883 situs pada April 2022, sebagian pelanggan menunggu sampai 14 hari.[^atlassian-pir-april-2022] Harga latihan adalah mesin cadangan dan waktu, tetapi kegagalan yang ketahuan saat latihan masih bisa diperbaiki.[^google-sre-book-data-integrity-ch26]

## Lebih dalam

Backup yang lama dibuat memperlebar jendela kehilangan, karena data baru berisiko sampai salinannya selesai.[^google-sre-book-data-integrity-ch26] Karena itu beri jarak yang lebih rapat dari RPO. Rantai incremental yang panjang juga menambah risiko gagal, sebab tiap mata rantai harus utuh.[^google-sre-book-data-integrity-ch26]

PostgreSQL punya tiga pendekatan: dump logis, salinan berkas data, dan arsip WAL, yaitu log perubahan yang diarsipkan.[^pg-docs-backup-restore] Dump logis adalah skrip SQL yang membangun ulang database. Ia bisa dimuat ke versi lain, tetapi tidak bisa jadi dasar penerapan WAL.[^pg-docs-backup-restore] Pemulihan sampai titik waktu memakai salinan dasar berkas data plus arsip WAL, dan perintah arsip harus berhasil hanya jika berkas benar-benar tersimpan.[^pg-docs-backup-restore] Incremental base backup (PostgreSQL 17 ke atas) juga perlu seluruh rantai salinan saat dipulihkan.[^pg-docs-backup-restore] Pemuatan dump biasa jalan terus setelah error kecuali diminta berhenti, jadi pemulihan yang sebagian bisa tak terlihat.[^pg-docs-backup-restore]

MySQL 8.4 mengaktifkan binary log, log yang dipakai untuk incremental, secara bawaan. Kalau log itu satu perangkat dengan data, perubahan sejak salinan log terakhir ikut hilang bersama disk.[^mysql-84-backup-recovery] Crash recovery InnoDB hanya menangani OS crash dan listrik padam, bukan disk rusak atau kesalahan pengguna.[^mysql-84-backup-recovery] MySQL sendiri tidak menjadwalkan backup, jadi jadwalnya memakai alat luar.[^mysql-84-backup-recovery]

Atlassian menyatakan RPO satu jam terpenuhi, dengan kehilangan data paling banyak 5 menit sebelum penghapusan. Angka RTO-nya tidak disebut di laporan itu. Pada 57 pelanggan yang dipulihkan awal, sebagian database kembali ke titik yang lebih awal dari target lima menit itu.[^atlassian-pir-april-2022]

Bug yang merusak data pelan-pelan kadang baru ketahuan berbulan-bulan kemudian, dan Google memilih 30 sampai 90 hari untuk banyak layanan.[^google-sre-book-data-integrity-ch26]
