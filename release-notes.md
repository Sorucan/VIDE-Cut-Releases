VIDE Cut 0.7.2 — khusus perangkat Android 10–13, termasuk perangkat dengan RAM terbatas.

**Penting:** versi ini hanya mendukung Android 10, Android 11, Android 12, dan Android 13 (minimum Android 10, maksimum Android 13). Android 9 ke bawah dan Android 14 ke atas tidak didukung, dan APK ini tidak dapat dipasang di sana.

Yang berubah:
- Batas kompatibilitas Android ditetapkan secara eksplisit: minSdk 29 (Android 10), targetSdk 33 (Android 13), dan maxSdkVersion 33 (Android 13).
- Seluruh pustaka native dibangun ulang atau diaudit pada API 29 atau lebih rendah, termasuk mesin utama VIDE Cut di kedua arsitektur dan pustaka ucapan-ke-teks 32-bit, agar benar-benar dapat berjalan mulai Android 10 — bukan sekadar perubahan angka versi.
- Izin media disesuaikan per versi: Android 10–12 memakai izin media lama, Android 13 memakai izin media baru dan izin notifikasi untuk layanan ekspor. Ekspor tetap memakai MediaStore tanpa izin tulis, dan pemilih file sistem tetap tersedia di semua versi yang didukung.
- Izin khusus versi Android di atas 13 dihapus dari aplikasi.
- Semua fitur versi sebelumnya dipertahankan: Beranda, navigasi Beranda–Studio–Proyek–Pengaturan, AI Like, Gallery AI, tombol Power, playhead putih, banner musiman, Custom Effects & Filters, cek pembaruan, ekspor cepat, dan perbaikan stabilitas 0.7.1 (OpenGL ES saja sejak startup, pratinjau GPU malas, layar pemulihan).

Detail file:
- Paket: id.vicut.app, versionCode 70002, minSdk 29, maxSdkVersion 33, targetSdk 33.
- Satu APK universal: arm64-v8a (111 pustaka) dan armeabi-v7a (104 pustaka), semua pustaka native ber-API 29 atau lebih rendah.
- Ukuran: 167.056.567 byte (sekitar 159 MB).
- SHA-256: e22e51c2d4e36e08515413b2d1cf0526d40513311da0d8d1ddd86277b8b659d8

Cara pasang: unduh VIDE-Cut.apk dari asset rilis ini di perangkat Android 10–13, buka file-nya, lalu izinkan pemasangan dari sumber tersebut bila Android meminta izin. Ini pembaruan dengan tanda tangan yang sama, jadi proyek dan pengaturan tetap ada.

Catatan kejujuran pengujian: struktur APK terverifikasi penuh (badging minSdk 29/maxSdkVersion 33/targetSdk 33, label VIDE Cut, kedua ABI, semua pustaka native ≤ API 29, zipalign, dan tanda tangan sama dengan versi sebelumnya). Versi ini belum terbukti terpasang dan terbuka di perangkat Android 10–13 sungguhan maupun emulator; pengujian cold start, editor, efek, dan ekspor di perangkat nyata pada rentang Android 10–13 masih diperlukan sebelum dinyatakan stabil di semua perangkat tersebut.

VIDE Cut adalah karya turunan berlisensi GPL-3.0; atribusi lengkap ada di dalam aplikasi dan dokumentasi source.
