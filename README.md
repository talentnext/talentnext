# SimpelHR-PWA (pasang sebagai aplikasi)

Aplikasi Google Apps Script tidak bisa menjadi aplikasi terpasang secara langsung (tidak punya manifest dan service worker sendiri, dan berjalan di dalam bingkai). Folder ini adalah pembungkus statis kecil yang membuka SimpelHR layar penuh dan bisa dipasang di HP atau komputer dengan ikon sendiri.

## Pasang
1. Di proyek SimpelHR, redeploy web app (versi terbaru). `doGet` sudah mengizinkan tampil di bingkai (`ALLOWALL`).
2. Edit `config.js`: isi `url` dengan URL web app berakhiran `/exec`.
3. Taruh seluruh isi folder ini di hosting statis HTTPS (Netlify, Vercel, GitHub Pages, Firebase Hosting, atau hosting perusahaan). Harus HTTPS agar bisa dipasang.
4. Buka alamat hosting di HP:
   - Android (Chrome): menu ⋮ > Instal aplikasi.
   - iPhone (Safari): Bagikan > Tambah ke Layar Utama.
   - Komputer (Chrome/Edge): ikon pasang di bilah alamat.

## Ganti ikon
Buka `make-icons.html` di browser, pilih logo, lalu unduh tiga ikon dan timpa isi folder `icons/`.

## Catatan
- Aplikasi tetap butuh internet. Service worker hanya menyimpan cangkang pembungkus.
- Kamera dan GPS (absen) bergantung izin browser untuk bingkai. Uji di HP sebelum dibagikan ke karyawan.
- Notifikasi suara bekerja saat aplikasi terbuka. Pemberitahuan saat aplikasi tertutup (push) tidak tersedia.
- Mengizinkan bingkai berarti halaman Anda bisa dipasang di situs lain. Data tetap dilindungi login SimpelHR.
