VIDE Cut 0.7.4 — perbaikan stabilitas menyeluruh: aplikasi tidak lagi memuat semua mesin editing saat dibuka dan saat masuk proyek.

Pilih file yang sesuai dengan perangkat Anda:

- **VIDE-Cut.apk** — versi utama untuk perangkat **Android 10–13** (minimum Android 10, maksimum Android 13).
- **VIDE-Cut-Android11.apk** — varian khusus perangkat **Android 11 saja** (minimum dan maksimum Android 11) dengan profil performa ringan sebagai bawaan. Semua fitur sama dan kualitas ekspor pilihan Anda tidak diturunkan.

Yang diperbaiki di 0.7.4:

- Beranda tampil dahulu: daftar proyek dan sampul proyek dibaca/didecode di latar, bukan memblokir layar pertama.
- Membuka proyek tidak lagi menyiapkan proxy, audio, dan cache untuk semua media sekaligus; media disiapkan saat benar-benar tampil atau dipakai, dan pekerjaan latar berjalan di pool utas tetap yang kecil, bukan satu utas per pekerjaan.
- Perangkat suara dibuka malas saat pertama diputar; cache warp audio dan kartu efek dibatasi mengikuti memori perangkat; menutup proyek membebaskan cache pratinjau, timeline, dan audio proyek tersebut.
- Data proyek rusak dijinakkan saat dimuat, panik startup ditangkap dan ditampilkan dengan pesan jelas, log diagnostik lokal kini tertulis ke folder data yang benar, dan ekspor yang resolusinya tidak muat di RAM perangkat berhenti dengan pesan jelas sebelum mulai, bukan ditutup sistem di tengah ekspor.
- Tidak ada fitur yang dihapus.

Detail file:

- VIDE-Cut.apk: 167.068.855 byte, SHA-256 993f4460cf1d7ee8d2d70dde305e3fd18e394412804d855ce1cf8e93c4b41514, minSdk 29, maxSdkVersion 33, targetSdk 33.
- VIDE-Cut-Android11.apk: 167.060.663 byte, SHA-256 eed82d11257345c7a4714b77e4638853d8cfd9de5106e0e5777ed44db18f4034, minSdk 30, maxSdkVersion 30, targetSdk 30.
- Keduanya satu APK universal arm64-v8a + armeabi-v7a dengan tanda tangan yang sama seperti versi sebelumnya, jadi bisa dipasang sebagai pembaruan dan proyek serta pengaturan tetap ada.

Cara pasang: unduh file yang sesuai, buka file-nya di perangkat, lalu izinkan pemasangan dari sumber tersebut bila Android meminta izin. Periksa versi Android perangkat Anda sebelum mengunduh; file yang tidak sesuai rentang versinya akan ditolak sistem.

Catatan kejujuran pengujian: struktur kedua APK terverifikasi (badging, tanda tangan, zipalign, inventaris pustaka native dan FFmpeg per ABI) dan pemeriksaan kompilasi serta tes regresi stabilitas lulus di lingkungan build. Pembukaan aplikasi dan perjalanan editor belum teruji di perangkat Android 10–13 sungguhan; silakan laporkan hasilnya bila Anda mengujinya, termasuk pesan galat persisnya bila masih keluar sendiri.

VIDE Cut adalah fork berlisensi GPL-3.0; atribusi lisensi dipertahankan di dalam aplikasi dan dokumentasi.
