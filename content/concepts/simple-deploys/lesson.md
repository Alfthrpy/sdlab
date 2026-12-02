---
concept: simple-deploys
title: Deploy sederhana di satu server
sources:
  - {id: twelve-factor-app, loc: "III Config; IV Backing services; V Build, release, run; IX Disposability; XII Admin processes"}
  - {id: systemd-service-man, loc: "ExecStop= (restart = stop lalu start); Example 3; ExecReload="}
  - {id: fowler-bluegreen-deployment, loc: "paragraf 3-5, 8 dan 9"}
  - {id: capistrano-docs-rollbacks, loc: "Rollbacks; Structure"}
status: draft
---

Deploy di satu server aman kalau versi baru disiapkan di samping versi lama, dipindah dalam satu langkah, dan nilai konfigurasinya tidak tertanam di kode. Toko online dari lesson sebelumnya: satu aplikasi dan satu database di satu mesin. Cara tercepat adalah menimpa file aplikasi lalu me-restart prosesnya. Tetapi kalau versi baru rusak, versi lama sudah tidak ada.

## Tahap 1: urutan deploy dan jalan mundur

Simpan tiap versi di folder *release* sendiri.[^capistrano-docs-rollbacks] Satu penunjuk bernama `current` mengarah ke release yang aktif. Penunjuk itu baru dipindah setelah deploy berhasil, jadi deploy yang gagal sebelum pemindahan meninggalkan versi lama tetap jalan.[^capistrano-docs-rollbacks]

Urutan deploy toko:

1. Taruh kode baru di folder release baru. Nilai konfigurasi seperti password database tidak tertanam di kode; proses membacanya dari luar (Tahap 3).[^twelve-factor-app]
2. Jalankan *migration*, yaitu skrip yang mengubah struktur tabel, dari release baru.[^twelve-factor-app] Migration ini hanya menambah, karena kode lama masih jalan sampai langkah 3 dan tidak boleh kehilangan struktur yang dibacanya.
3. Pindahkan `current` ke release baru, lalu restart proses.
4. Buka beberapa halaman toko dan periksa log.
5. Kalau ada yang salah, arahkan `current` kembali ke release sebelumnya, lalu restart.[^capistrano-docs-rollbacks]

Langkah 5 hanya mengembalikan kode. *Rollback* kode tidak membalik migration.[^capistrano-docs-rollbacks] Misalkan migration mengganti nama kolom `phone` menjadi `mobile`, padahal kode lama masih membaca `phone`. Kembali ke kode lama langsung error.

Maka migration yang menghapus tidak boleh ikut deploy yang sama. Mengganti nama kolom berarti menambah kolom baru lalu menghapus yang lama, jadi urutannya: tambah `mobile` dan salin isi `phone` ke sana, deploy kode baru yang membaca `mobile` dengan lima langkah di atas, dan baru di deploy terpisah, setelah versi baru stabil, hapus `phone`.[^fowler-bluegreen-deployment] Dengan urutan ini rollback punya tempat kembali.

## Tahap 2: kenapa toko mati sebentar?

Aplikasi toko dijalankan dan diawasi oleh systemd, program pengelola proses di Linux. Restart lewat systemd berjalan sebagai stop lalu start.[^systemd-service-man] Di antara keduanya tidak ada proses yang menerima request, jadi request yang datang gagal. Misalkan restart makan beberapa detik pukul 23.00, saat toko hampir sepi. Kalau itu bisa diterima, restart langsung sudah cukup.

Kalau tidak, ada dua cara mengurangi dampaknya. Pertama, perbaiki restart-nya. Start cepat, dalam hitungan detik, memperkecil celah.[^twelve-factor-app] Berhenti rapi menjaga request yang sedang berjalan tidak terputus. Caranya lewat SIGTERM, sinyal sistem operasi yang meminta proses berhenti: aplikasimu berhenti menerima koneksi baru, menyelesaikan request yang berjalan, lalu keluar.[^twelve-factor-app]

Kedua, pakai *blue/green*: dua lingkungan produksi yang semirip mungkin. Yang satu melayani pembeli, yang lain menerima versi baru dan dites. Lalu pengalih request (router) mengarahkan semua request ke lingkungan baru. Rollback berarti mengalihkannya kembali.[^fowler-bluegreen-deployment] Di satu mesin, bentuknya dua salinan aplikasi di port berbeda, dengan proxy (program di depan aplikasi yang meneruskan request) sebagai pengalihnya. Memindahkan proxy menggantikan restart di langkah 3, jadi tidak ada celah.

Harganya: memori terpakai dua kali selama kedua salinan hidup, dan CPU ikut terpakai saat salinan baru start dan dites. Keduanya juga berbagi satu database, jadi aturan migration di Tahap 1 tetap berlaku.

## Tahap 3: konfigurasi bukan bagian kode

Misalkan alamat dan password database tertulis di kode toko. Memindahkan database berarti mengubah kode. Password ikut tersimpan di repositori.

*Config* adalah semua nilai yang berbeda antar deploy: alamat database dan kredensial layanan pihak ketiga.[^twelve-factor-app] Pisahkan dari kode dan simpan sebagai environment variable, yaitu pasangan nama dan nilai yang dibawa proses saat dijalankan.[^twelve-factor-app] Ujinya: kalau repositori dibuka untuk umum sekarang, apakah ada kredensial yang bocor?[^twelve-factor-app]

Hasilnya, kode yang sama jalan di laptop dan produksi, hanya nilainya yang berbeda. Memindahkan toko ke database yang dikelola penyedia layanan cukup dengan mengganti satu nilai.[^twelve-factor-app] Harganya: nilai itu tidak ikut tersimpan di git, jadi kamu perlu menyimpan salinannya dengan aman di tempat lain.

## Lebih dalam

Penunjuk `current` itu adalah symlink. Nilai yang tidak berubah antar deploy, seperti tabel routing, boleh tetap di kode.[^twelve-factor-app] Sering lebih masuk akal membatalkan kode yang rusak lalu deploy ulang daripada rollback, dan tiap aplikasi harus menguji rollback-nya sendiri.[^capistrano-docs-rollbacks]

Blue/green juga punya varian: satu proyek mengalihkan trafik dengan me-restart web server, proyek lain berbagi satu database dan hanya mengalihkan lapisan web.[^fowler-bluegreen-deployment] Dua lingkungan bisa berupa satu sistem operasi yang dibagi ke zona dengan alamat IP berbeda.[^fowler-bluegreen-deployment] Kalau tiap lingkungan punya data sendiri, transaksi baru bisa hilang saat rollback. Dua usulnya: kirim transaksi ke kedua lingkungan, atau jalankan aplikasi dalam mode read-only sebelum peralihan.[^fowler-bluegreen-deployment]

Detail systemd, yang perilakunya bisa berbeda antar versi. Tanpa perintah stop khusus (`ExecStop=`), systemd mengirim SIGTERM, lalu SIGKILL (mematikan paksa) kalau proses belum keluar setelah batas waktu.[^systemd-service-man] Celah di Tahap 2 berlaku tanpa pengaturan tambahan; pengaturan seperti socket activation bisa mengubahnya, tetapi di luar lesson ini. `ExecReload=` meminta service memuat ulang konfigurasi tanpa restart. Reload yang melewati batas waktu dianggap gagal, dan service tetap jalan dengan konfigurasi lama.[^systemd-service-man]

Twelve-factor ditulis untuk platform ala Heroku, terakhir diperbarui 2017, jadi sebagian faktornya perlu diterjemahkan ke VPS biasa.[^twelve-factor-app]
