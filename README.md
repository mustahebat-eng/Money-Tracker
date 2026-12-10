# MoneyTrack Android

Aplikasi Android sederhana yang membungkus aplikasi MoneyTrack HTML dalam Android WebView.

## Membuat APK lewat GitHub
1. Buat repository GitHub bernama `MoneyTrack`.
2. Upload seluruh isi folder proyek ini ke repository (termasuk folder `.github`).
3. Buka tab **Actions** dan pilih workflow **Build MoneyTrack APK**.
4. Tekan **Run workflow** jika workflow belum berjalan otomatis.
5. Setelah selesai, buka hasil workflow dan unduh artifact **MoneyTrack-APK**.
6. Ekstrak ZIP artifact, lalu pasang `app-debug.apk` di Android.

Catatan: APK ini adalah versi debug untuk penggunaan pribadi. Data transaksi tersimpan di penyimpanan aplikasi/browser lokal. Sinkronisasi Google Sheets perlu dikonfigurasi terpisah dari menu aplikasi.
