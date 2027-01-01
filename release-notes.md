VIDE Cut 0.7.3 — FFmpeg dipastikan lengkap dan varian khusus Android 11 yang lancar.

Pilih file yang sesuai dengan perangkat Anda:

- **VIDE-Cut.apk** — versi utama untuk perangkat **Android 10–13** (minimum Android 10, maksimum Android 13).
- **VIDE-Cut-Android11.apk** — varian khusus perangkat **Android 11 saja** (minimum dan maksimum Android 11) dengan profil performa ringan sebagai bawaan: pratinjau lebih kecil, cache dan utas latar dibatasi, partikel banner dikurangi, dan model AI dimuat saat dibutuhkan. Semua fitur sama dan kualitas ekspor pilihan Anda tidak diturunkan.

Yang baru di 0.7.3:

- FFmpeg diaudit lengkap di kedua ABI (arm64-v8a dan armeabi-v7a): program ffmpeg dan ffprobe beserta libavcodec, libavformat, libavutil, libavfilter, libavdevice, libswscale, dan libswresample, termasuk seluruh pustaka pendukungnya.
- Jalur pemuatan FFmpeg diperbaiki: kegagalan sesaat saat aplikasi dibuka tidak lagi disimpan selamanya, sehingga FFmpeg tidak lagi terasa tidak ada padahal pustakanya lengkap di dalam APK. Impor, pratinjau, dan ekspor memakai FFmpeg yang sama.
- Varian Android 11 dibuat lancar untuk perangkat dengan RAM terbatas, tanpa menghapus fitur apa pun.

Detail file:

- VIDE-Cut.apk: 167.060.663 byte, SHA-256 9d0c31b3f7b149ee4c991d796c4494fe4bf4d3244cf0fee1ca53bb1cb3e57d64, minSdk 29, maxSdkVersion 33, targetSdk 33.
- VIDE-Cut-Android11.apk: 167.056.567 byte, SHA-256 4c42a253d8c81eaebab558872da2a5e8e239727a6ae438b54c131d6ed689f494, minSdk 30, maxSdkVersion 30, targetSdk 30.
- Keduanya satu APK universal arm64-v8a + armeabi-v7a dengan tanda tangan yang sama seperti versi sebelumnya, jadi bisa dipasang sebagai pembaruan dan proyek serta pengaturan tetap ada.

Cara pasang: unduh file yang sesuai, buka file-nya di perangkat, lalu izinkan pemasangan dari sumber tersebut bila Android meminta izin. Periksa versi Android perangkat Anda sebelum mengunduh; file yang tidak sesuai rentang versinya akan ditolak sistem.

Catatan kejujuran pengujian: struktur kedua APK terverifikasi (badging, tanda tangan, zipalign, inventaris pustaka native dan FFmpeg per ABI). Kelancaran varian Android 11 dan pembukaan aplikasi belum teruji di perangkat Android 11 sungguhan; silakan laporkan hasilnya bila Anda mengujinya.

VIDE Cut adalah fork berlisensi GPL-3.0; atribusi lisensi dipertahankan di dalam aplikasi dan dokumentasi.
