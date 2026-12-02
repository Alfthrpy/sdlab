---
concept: backup-recovery
---

## replica-is-backup

**Keyakinan keliru:** Database saya sudah punya replica yang menyalin semuanya ke mesin lain, jadi itu sudah sama dengan backup.

**Kenapa keliru:** Replica menyalin setiap perubahan secara otomatis, termasuk delete yang keliru dan baris yang rusak. Semua salinan ikut rusak, sering sebelum masalahnya disadari.[^google-sre-book-data-integrity-ch26] Replica melindungi dari matinya satu mesin, sedangkan data yang salah dan kesalahan operator ditolong oleh backup yang bisa dikembalikan ke titik sebelumnya.[^atlassian-pir-april-2022]

## backup-same-disk

**Keyakinan keliru:** Backup boleh disimpan di disk yang sama dengan database, asal berkasnya di folder lain.

**Kenapa keliru:** Kerusakan pada satu lapisan menimpa semua salinan yang bergantung padanya, termasuk salinan di perangkat yang sama. Melindungi dari kegagalan di satu lapisan menuntut data disimpan pada komponen yang berbeda di lapisan itu.[^google-sre-book-data-integrity-ch26] Contoh di MySQL: perubahan yang tercatat di log pada perangkat yang sama dengan data ikut hilang bila perangkatnya rusak.[^mysql-84-backup-recovery]

## backup-daily-by-habit

**Keyakinan keliru:** Backup sekali sehari itu standar, jadi saya tidak perlu menghitung jadwalnya.

**Kenapa keliru:** Data terbaru berisiko sampai sempat disalin, jadi jarak antar backup menentukan berapa banyak yang hilang.[^google-sre-book-data-integrity-ch26] Jadwal harus diturunkan dari berapa banyak data terbaru yang boleh hilang (RPO) dan berapa cepat data harus kembali (RTO).[^google-sre-book-data-integrity-ch26][^atlassian-pir-april-2022] Sekali sehari bisa terlalu jarang untuk satu toko dan terlalu rapat untuk toko lain.

## frequent-backup-fast-restore

**Keyakinan keliru:** Kalau backup dibuat sering, pemulihannya otomatis cepat dan target waktu mati pasti terpenuhi.

**Kenapa keliru:** Frekuensi backup penuh menentukan berapa banyak data yang hilang, bukan berapa lama pemulihan. Memuat data kembali kira-kira selama membuat backup yang sama, dan salinan yang disimpan lebih dekat ke database bisa dipulihkan lebih cepat.[^google-sre-book-data-integrity-ch26] Incremental yang makin banyak malah menambah pekerjaan, sebab backup penuh dimuat dulu lalu tiap incremental diterapkan satu per satu.[^mysql-84-backup-recovery]

## backup-ran-means-safe

**Keyakinan keliru:** Skrip backup selesai tanpa error tiap malam, jadi datanya pasti bisa dipulihkan saat dibutuhkan.

**Kenapa keliru:** Status sukses hanya berarti skrip berjalan sampai akhir. Ia tidak memeriksa apakah isi file lengkap, apakah mesin pemulihan punya sumber daya cukup, atau apakah pemuatan selesai dalam waktu wajar.[^google-sre-book-data-integrity-ch26] Atlassian punya backup dan bisa memulihkan satu situs, tetapi pemulihan ratusan situs sekaligus belum pernah dilatih, dan sebagian pelanggan menunggu sampai 14 hari.[^atlassian-pir-april-2022]
