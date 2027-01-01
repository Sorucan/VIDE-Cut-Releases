VIDE Cut 0.7.1 — perbaikan stabilitas untuk perangkat Android 11–14, termasuk perangkat dengan RAM terbatas.

Yang diperbaiki:
- Aplikasi tidak lagi langsung keluar saat dibuka karena inisialisasi berat: Android memakai OpenGL ES saja sejak startup (driver Vulkan tidak disentuh), pratinjau GPU dan kompilasi shader efek dibuat malas saat editor atau kartu efek pertama dibuka, dan cek pembaruan ditunda sampai beranda tampil.
- Ekspor, sampul proyek, dan simpan gambar juga memakai OpenGL ES di Android, bukan jalur GPU kedua yang bisa menyentuh driver lain.
- Galat tampilan pada satu fitur ditangkap dan menampilkan layar pemulihan (Kembali ke Beranda / Coba lagi), bukan menutup aplikasi. Log diagnostik lokal aman tercatat di perangkat tanpa isi proyek, nama file, atau API key.
- Cache frame pratinjau mengikuti RAM perangkat (jauh lebih kecil di perangkat RAM terbatas) agar sistem tidak membunuh aplikasi karena kehabisan memori.
- Gambar berdimensi raksasa, berkas LUT/subtitle/huruf terlalu besar, file proyek rusak, dan cache frame rusak ditolak dengan pesan jelas sebelum memenuhi RAM.
- Folder data/cache yang gagal dibuat memakai cadangan sementara dengan pemberitahuan, bukan gagal membuka aplikasi.
- Nama file unduhan kini VIDE-Cut.apk. Semua fitur versi sebelumnya dipertahankan: Beranda baru, navigasi Beranda–Studio–Proyek–Pengaturan, AI Like, Gallery AI, tombol Power, playhead putih, banner musiman, Custom Effects & Filters, dan cek pembaruan dari aplikasi.

Detail file:
- Paket: id.vicut.app, versionCode 70001, minSdk 30, targetSdk 35.
- Ukuran: 167.052.471 byte (sekitar 159 MB).
- SHA-256: 2913e21aaff4cada138304149f916343ae564ad80bd008bea0e7ac9640ba9672

Cara pasang: unduh VIDE-Cut.apk dari asset rilis ini, buka file-nya di HP, lalu izinkan pemasangan dari sumber tersebut bila Android meminta izin. Ini pembaruan dengan tanda tangan yang sama, jadi proyek dan pengaturan tetap ada.

Catatan kejujuran pengujian: struktur APK terverifikasi (minSdk 30, kedua ABI armeabi-v7a + arm64-v8a, zipalign dan tanda tangan sama dengan versi sebelumnya). Versi ini belum terbukti terpasang/terbuka di HP sungguhan maupun emulator; pengujian cold start di perangkat nyata masih diperlukan sebelum dinyatakan stabil di semua perangkat.

VIDE Cut adalah karya turunan berlisensi GPL-3.0; atribusi lengkap ada di dalam aplikasi dan dokumentasi source.
