---
concept: simple-deploys
---

## overwrite-in-place-ok

**Keyakinan keliru:** Cara deploy paling sederhana adalah menyalin kode baru ke folder aplikasi yang sama, lalu restart. Kalau gagal, saya tinggal menyalin versi lama lagi.

**Kenapa keliru:** Setelah kode ditimpa, versi lama sudah tidak ada di server, jadi "menyalin lagi" berarti mencarinya dari tempat lain sambil toko bermasalah. Dengan satu folder per release dan satu penunjuk `current` yang dipindah hanya setelah deploy berhasil, versi lama tetap utuh dan rollback cuma memindahkan penunjuk itu kembali.[^capistrano-docs-rollbacks] Release juga tidak diubah setelah dibuat, jadi rollback berarti menjalankan release sebelumnya.[^twelve-factor-app]

## rollback-undoes-database

**Keyakinan keliru:** Kalau versi baru bermasalah, saya rollback dan semuanya kembali seperti sebelum deploy, termasuk database.

**Kenapa keliru:** Rollback hanya mengembalikan kode. Migration yang sudah dijalankan tetap berlaku, jadi kamu sendiri yang harus merencanakan dan menguji perubahan strukturnya.[^capistrano-docs-rollbacks] Perubahan yang aman dilakukan bertahap: migration yang cocok untuk versi lama dan baru dulu, lalu kode baru, dan dukungan versi lama baru dihapus setelah versi baru stabil.[^fowler-bluegreen-deployment]

## restart-is-instant

**Keyakinan keliru:** Me-restart service itu instan, jadi pengguna tidak akan merasakan apa-apa.

**Kenapa keliru:** Restart dijalankan sebagai stop lalu start, jadi ada celah ketika tidak ada proses yang menerima request.[^systemd-service-man] Celah itu sering pendek, tetapi request yang masuk saat itu gagal. Berhenti rapi menjaga request yang sedang berjalan tidak terputus,[^twelve-factor-app] dan start dalam beberapa detik memperkecil celah, tetapi tidak menghapusnya.[^twelve-factor-app]

## blue-green-is-free

**Keyakinan keliru:** Blue/green membuat deploy tanpa downtime dan rollback tanpa risiko, tanpa biaya tambahan.

**Kenapa keliru:** Blue/green butuh dua lingkungan produksi yang semirip mungkin.[^fowler-bluegreen-deployment] Di satu mesin, memori terpakai dua kali selama kedua salinan hidup, dan CPU ikut terpakai saat salinan baru start. Kedua salinan aplikasi tetap berbagi satu database, sehingga perubahan struktur tabel harus cocok untuk dua versi sekaligus.[^fowler-bluegreen-deployment] Kalau tiap lingkungan punya datanya sendiri, rollback lewat router juga bisa menemui data yang hilang, sebab transaksi yang masuk saat lingkungan baru aktif mungkin tidak ada di lingkungan lama.[^fowler-bluegreen-deployment]

## config-in-code-is-fine

**Keyakinan keliru:** Alamat dan password database boleh ditulis di file kode, asalkan repositorinya privat.

**Kenapa keliru:** Config adalah nilai yang berbeda antar deploy, seperti alamat database dan kredensial layanan lain. Nilai itu harus terpisah dari kode dan disimpan di environment variable.[^twelve-factor-app] Repositori privat tetap bisa dibuka orang lain, di-clone, atau bocor, dan nilainya toh berbeda per deploy. Ujinya: kalau repositori dibuka untuk umum sekarang, apakah ada kredensial yang bocor?[^twelve-factor-app] File config yang tidak dilacak lebih baik daripada konstanta di kode, tetapi mudah ter-commit tanpa sengaja.[^twelve-factor-app]
