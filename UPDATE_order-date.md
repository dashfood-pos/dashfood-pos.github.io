# Dash Food v1.7.1 — tanggal order — 13 Desember 2026

Keranjang kini memiliki **Tanggal Order**, bawaan hari ini. Pilih tanggal sebelumnya untuk mencatat transaksi yang terlupa. Tanggal wajib valid dan tidak boleh melewati hari ini; server memvalidasi ulang sebelum menyimpan.

Tanggal pilihan tersimpan bersama keranjang saat halaman dimuat ulang. Nomor transaksi, struk, riwayat, dan laporan mengikuti tanggal order. Waktu pembuatan, pembayaran, dan mutasi stok tetap mencatat waktu proses sebenarnya. Harga dan ketersediaan stok memakai data saat input. Setelah transaksi selesai atau keranjang dikosongkan, tanggal kembali ke bawaan hari ini. Dalam mode edit order lama, tanggal hanya ditampilkan dan dipertahankan.

Backup kode sebelum perubahan: `../backups/dashfood-before-order-date-20261213.tar.gz` (termasuk riwayat Git; tanpa node_modules, hasil dev build, dan screenshot). Arsip sudah diperiksa dengan gzip dan daftar isinya. Backup ini tidak mencakup data Google Sheets live atau kunci APK di luar folder kode.

## Penerapan

Versi 1.7.1 sudah diterapkan ke layanan live pada 13 Desember 2026. Backend aktif memakai Apps Script versi 15 (sebelumnya 14); URL deployment tetap sama. Web admin dan kasir sudah terverifikasi memuat versi 1.7.1 dan form tanggal order. APK memakai versionName 1.7.1 dan versionCode 3, dengan tanda tangan yang cocok dengan aplikasi sebelumnya.

APK: https://github.com/dashfood-pos/dashfood-pos.github.io/releases/download/apk-1.7.1/DashFood-1.7.1.apk

SHA-256 APK: `7e3870b41b711beefa2d30c50750f64563442ac5e23fc2e741d7346de6c1bb23`

Backup kode backend live sebelum penerapan: `../backups/live-before-1.7.1/`.

Langkah berikut disimpan sebagai panduan penerapan ulang:

1. Di proyek Apps Script aktif, ganti `App.html` dan `Orders.gs` dengan isi dari `src/` atau `../dashfood-update-order-date-apps-script/`, lalu buat versi deployment baru pada deployment yang sama.
2. Untuk PWA/GitHub Pages, terbitkan perubahan `src/App.html` melalui workflow repo yang sudah ada. Variabel `DF_API_URL` harus tetap menunjuk ke deployment Apps Script aktif. Konfigurasi lokal `web/pwa.config.json` tidak menyimpan URL tersebut.
3. Tidak ada perubahan struktur sheet atau migrasi data. Order lama tetap mempertahankan tanggalnya.

## Verifikasi

- Backend: 53 tes lulus, termasuk nomor transaksi per tanggal, riwayat dan omzet kemarin, audit waktu input, pembayaran, stok, idempotensi, kompatibilitas request lama, dan penolakan tanggal tidak valid/masa depan.
- UI v1.7: 5 tes lulus di Google Chrome, termasuk pilih tanggal kemarin, validasi kosong/masa depan, reload, pembayaran, struk, dan reset tanggal.
- Build PWA/dev serta pemeriksaan sintaks frontend berhasil. Build PWA lokal membutuhkan `DF_API_URL` sebelum dipakai terhubung ke backend live.
