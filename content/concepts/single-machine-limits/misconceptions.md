---
concept: single-machine-limits
---

## low-utilization-is-safe

**Keyakinan keliru:** Grafik CPU toko tidak pernah lewat 80%, jadi CPU bukan penyebab checkout lambat.

**Kenapa keliru:** Utilization rata-rata bisa menyembunyikan lonjakan singkat. Pernah ada kasus CPU yang tampak paling tinggi 80% pada rata-rata lima menit, padahal CPU menyentuh 100% selama beberapa detik dan menyebabkan latency.[^gregg-use-method] Saturation, misalnya panjang antrean CPU, menangkap hal ini lebih langsung daripada utilization.

## connections-are-just-a-counter

**Keyakinan keliru:** Koneksi database hanya angka di konfigurasi, jadi menaikkan batasnya tidak membebani mesin.

**Kenapa keliru:** PostgreSQL menjalankan satu proses server per koneksi, sehingga setiap koneksi ikut memakai memori dan jatah proses di mesin yang sama.[^pg-docs-kernel-resources] Karena itu jumlah koneksi diperlakukan sebagai resource yang bisa penuh, dengan utilization dan saturation sendiri.

## bigger-machine-fixes-everything

**Keyakinan keliru:** Selama toko lambat, naikkan saja spesifikasi mesin, pasti membaik.

**Kenapa keliru:** Mesin besar hanya menolong kalau resource mesin yang penuh. USE method adalah penyaring awal dan tidak menangkap semua jenis masalah.[^gregg-use-method] Query yang lambat karena tidak punya index tidak jadi cepat hanya karena mesinnya lebih besar, dan pool koneksi yang kekecilan tetap membuat request mengantre.

## ceiling-is-low

**Keyakinan keliru:** Satu mesin cepat mentok, jadi sebaiknya sejak awal memakai banyak mesin.

**Kenapa keliru:** Plafon satu mesin jauh lebih tinggi dari kebutuhan toko kecil. Per November 2026, tipe umum m8i.96xlarge punya 384 vCPU dan 1.536 GiB memori,[^aws-docs-ec2-general-purpose-specs] sedangkan pada 2015 tipe terbesar yang disebut AWS sekitar 40 vCPU dan 244 GB.[^aws-startups-scaling-part1-primer] Memakai banyak mesin sejak awal menambah kerumitan yang belum dibutuhkan.

## big-machine-no-downside

**Keyakinan keliru:** Kalau mesinnya cukup besar, toko aman dan tidak pernah perlu lebih dari satu mesin.

**Kenapa keliru:** Ukuran tidak menghilangkan titik kegagalan tunggal: kalau satu mesin mati, semua yang ada di dalamnya ikut mati.[^aws-startups-scaling-part1-primer] Mengganti ke tipe lebih besar juga butuh menghentikan mesin selama beberapa menit.[^aws-startups-scaling-part1-primer] Mesin yang dipakai Stack Overflow besar, tetapi seluruh sistemnya dibuat redundan.[^craver-stack-overflow-architecture-2016]
