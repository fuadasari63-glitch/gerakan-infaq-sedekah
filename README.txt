GERAKAN INFAQ & SEDEKAH — FITUR LOGIN, LUPA PASSWORD & REKAP

Paket tambahan ini menambahkan:
- Login dan daftar donatur tetap
- Lupa password dan set password baru lewat tautan email Supabase
- Form infaq satu kali tanpa akun
- Riwayat infaq pribadi untuk donatur tetap
- Rekap bulanan admin dan unduh CSV

CARA PASANG
1. Buka repository GitHub: https://github.com/fuadasari63-glitch/gerakan-infaq-sedekah
2. Upload file auth-rekap.js dari ZIP ke folder utama repository (sejajar dengan index.html).
3. Buka index.html di GitHub, klik Edit (ikon pensil).
4. Cari baris paling bawah: <script src="app.js"></script>
5. Tepat setelahnya tambahkan:
   <script src="auth-rekap.js"></script>
6. Commit changes, tunggu GitHub Pages selesai deploy, lalu refresh situs.

CATATAN PENTING
- Paket ini memakai project Supabase yang sudah digunakan portal.
- Untuk email reset password, pastikan Supabase Authentication > URL Configuration berisi URL situs GitHub Pages sebagai Site URL dan Redirect URL yang diizinkan.
- Admin yang diizinkan adalah akun fuadasari63@gmail.com yang sudah diberi peran admin pada database.
- Untuk form infaq sekali, kolom ID Program harus diisi UUID campaign aktif dari database. Tahap berikutnya sebaiknya mengubah pilihan ini menjadi dropdown otomatis dari daftar program.
- Admin recap merangkum transaksi terverifikasi, menunggu verifikasi, ditolak, dan jumlah dana terverifikasi per bulan. CSV berisi ringkasan angka.
- Jangan pernah memasukkan service_role key ke file website. Publishable key yang ada di aplikasi memang boleh digunakan di browser.
