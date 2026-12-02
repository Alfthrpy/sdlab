---
concept: simple-deploys
title: Deploy sederhana di satu server
sources:
  - {id: twelve-factor-app, loc: "III Config; IV Backing services; V Build, release, run; IX Disposability; XII Admin processes"}
  - {id: systemd-service-man, loc: "ExecStop= (restart = stop lalu start); Example 3"}
  - {id: fowler-bluegreen-deployment, loc: "paragraf 3-5 dan 9"}
  - {id: capistrano-docs-rollbacks, loc: "Rollbacks; Structure"}
status: draft
---

Deploy di satu server aman kalau versi baru disiapkan di samping versi lama, dipindah dalam satu langkah, dan nilai konfigurasinya tidak tertanam di kode. Lanjutkan toko online dari lesson sebelumnya: satu aplikasi dan satu database di satu mesin. Cara tercepat adalah menimpa file aplikasi lalu me-restart prosesnya. Tetapi kalau versi baru rusak, versi lama sudah tidak ada.

## Tahap 1: urutan deploy dan jalan mundur

Simpan tiap versi di folder *release* sendiri, bernama cap waktu. File yang harus bertahan antar versi, seperti gambar unggahan, ada di folder `shared`.[^capistrano-docs-rollbacks] Satu penunjuk bernama `current` mengarah ke release yang aktif. Penunjuk itu baru dipindah setelah deploy berhasil, jadi deploy yang gagal sebelum pemindahan meninggalkan versi lama tetap jalan.[^capistrano-docs-rollbacks]

Urutan deploy toko:

1. Taruh kode baru di folder release baru. Nilai konfigurasi seperti password database tidak ikut di folder itu; proses membacanya dari luar (dijelaskan di Tahap 3).[^twelve-factor-app]
2. Jalankan *migration*, yaitu skrip yang mengubah struktur tabel, dari release baru supaya memakai kode dan konfigurasi yang sama. Harus aman untuk kode lama (lihat di bawah).[^twelve-factor-app]
3. Pindahkan `current` ke release baru, lalu restart proses.
4. Buka beberapa halaman toko dan periksa log.
5. Kalau ada yang salah, arahkan `current` kembali ke release sebelumnya, lalu restart.[^capistrano-docs-rollbacks]

Langkah 5 hanya mengembalikan kode. *Rollback* kode tidak membalik migration.[^capistrano-docs-rollbacks] Misalkan migration menghapus kolom `phone`, padahal kode lama masih membacanya. Kembali ke kode lama langsung error.

Maka pisahkan perubahan struktur dari perubahan kode. Mula-mula jalankan migration yang cocok untuk kode lama dan baru, misalnya menambah kolom, lalu pastikan toko sehat. Sesudah itu deploy kode baru. Hapus bagian struktur yang hanya dipakai versi lama, misalnya kolom lama, hanya setelah versi baru stabil.[^fowler-bluegreen-deployment] Dengan urutan ini rollback selalu punya tempat kembali.

## Tahap 2: kenapa toko mati sebentar?

Aplikasi toko dijalankan dan diawasi oleh systemd, program pengelola proses di Linux. Restart lewat systemd berjalan sebagai stop lalu start.[^systemd-service-man] Di antara keduanya tidak ada proses yang menerima request, jadi request yang datang gagal. Misalkan restart makan beberapa detik pukul 23.00, saat toko hampir sepi. Kalau itu bisa diterima, deploy langsung sudah cukup.

Kalau tidak, ada dua cara mengecilkan celahnya. Pertama, perpendek celahnya: aplikasi berhenti rapi dan start dalam hitungan detik. SIGTERM adalah sinyal dari sistem operasi yang meminta proses berhenti. Aplikasimu menanganinya dengan berhenti menerima koneksi baru, menyelesaikan request yang berjalan, lalu keluar.[^twelve-factor-app] Tanpa perintah stop khusus, systemd mengirim SIGTERM, lalu SIGKILL (mematikan paksa) kalau proses belum keluar setelah batas waktu.[^systemd-service-man]

Kedua, pakai *blue/green*: dua lingkungan produksi yang semirip mungkin. Yang satu melayani pembeli, yang lain menerima versi baru dan dites. Lalu router (pengalih request) mengarahkan semua request ke sana. Rollback berarti mengalihkannya kembali.[^fowler-bluegreen-deployment] Di satu mesin, bentuknya dua salinan aplikasi di port berbeda dengan proxy (program di depan aplikasi yang meneruskan request) yang memilih salinan aktif, menggantikan restart di langkah 3.

Harganya: memori dan CPU terpakai dua kali selama kedua salinan hidup. Keduanya juga berbagi satu database, jadi aturan migration di Tahap 1 tetap berlaku.

## Tahap 3: konfigurasi bukan bagian kode

Misalkan alamat dan password database tertulis di kode toko. Memindahkan database berarti mengubah kode. Password ikut tersimpan di repositori.

*Config* adalah semua nilai yang berbeda antar deploy: alamat database dan kredensial layanan pihak ketiga.[^twelve-factor-app] Pisahkan dari kode dan simpan sebagai environment variable, yaitu pasangan nama dan nilai yang dibawa proses saat dijalankan.[^twelve-factor-app] Ujinya: kalau repositori dibuka untuk umum sekarang, apakah ada kredensial yang bocor?[^twelve-factor-app]

Hasilnya, kode yang sama jalan di laptop dan produksi, hanya nilainya yang berbeda. Memindahkan toko ke database yang dikelola penyedia layanan cukup dengan mengganti satu nilai.[^twelve-factor-app] Harganya: nilai itu tidak ikut tersimpan di git, jadi kamu perlu menyimpan salinannya dengan aman di tempat lain.

## Lebih dalam

Penunjuk `current` itu adalah symlink. Nilai yang tidak berubah antar deploy, seperti tabel routing, boleh tetap di kode.[^twelve-factor-app] Sering lebih masuk akal membatalkan kode yang rusak lalu deploy ulang daripada rollback, dan tiap aplikasi harus menguji rollback-nya sendiri.[^capistrano-docs-rollbacks]

Blue/green juga punya varian: satu proyek mengalihkan trafik dengan me-restart web server, proyek lain berbagi satu database dan hanya mengalihkan lapisan web.[^fowler-bluegreen-deployment] Dua lingkungan bisa berupa satu sistem operasi yang dibagi ke zona dengan alamat IP berbeda.[^fowler-bluegreen-deployment] Kalau tiap lingkungan punya data sendiri, transaksi baru bisa hilang saat rollback. Dua usulnya: kirim transaksi ke kedua lingkungan, atau jalankan aplikasi dalam mode read-only sebelum peralihan.[^fowler-bluegreen-deployment]

Detail systemd, yang perilakunya bisa berbeda antar versi. Tipe `simple` melaporkan start sukses sesaat setelah fork, walau binary-nya tidak ada. Tipe `exec` melaporkan kegagalan itu, dan dokumentasi menyarankannya untuk service panjang.[^systemd-service-man] `Restart=on-failure` disarankan agar crash dicoba lagi otomatis, dengan jeda bawaan 100 ms.[^systemd-service-man] Restart yang kamu minta lewat systemd tidak memicu restart otomatis.[^systemd-service-man] `ExecReload=` meminta service memuat ulang konfigurasi tanpa restart. Reload yang melewati batas waktu dianggap gagal, dan service tetap jalan dengan konfigurasi lama.[^systemd-service-man]

Twelve-factor ditulis untuk platform ala Heroku, terakhir diperbarui 2017, jadi sebagian faktornya perlu diterjemahkan ke VPS biasa.[^twelve-factor-app]
