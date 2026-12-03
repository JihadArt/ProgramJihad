PWA PROGRAM JIHAD PJ PEMUDA PERSIS GG LAKSANA — VERSI 2

CARA UPLOAD / UPDATE
1. Ekstrak ZIP.
2. Buka repository GitHub yang digunakan.
3. Upload seluruh isi folder program-jihad-pwa ke ROOT repository (bukan folder bersarang).
4. Jika diminta, pilih Replace files / Commit changes.
5. Pastikan Settings > Pages menggunakan Deploy from a branch, branch main, folder /(root).
6. Tunggu deployment selesai dan buka URL GitHub Pages melalui HTTPS.

PENTING UNTUK INSTALASI
- Chrome Android: buka URL GitHub Pages, lalu menu ⋮ > Install app atau Tambahkan ke layar utama.
- Desktop Chrome/Edge: gunakan ikon Install di address bar atau menu browser.
- iPhone: buka dengan Safari > Share > Add to Home Screen.
- Tombol Install di halaman hanya tampil jika browser mendukung event instalasi otomatis. Jika tidak muncul, gunakan menu browser di atas.
- Website harus benar-benar terbit di GitHub Pages. Bukan halaman repository atau preview file.
- Pastikan file dapat dibuka:
  /manifest.json
  /service-worker.js
  /icons/icon-192.png
  /icons/icon-512.png
- PWA memerlukan internet untuk mengambil data dari Google Apps Script.
- Apps Script tetap menjadi backend. Jangan masukkan password atau rahasia ke repository publik.

JIKA IKON MASIH LAMA
1. Update semua file dari ZIP ini, termasuk manifest.json, service-worker.js, dan kedua ikon.
2. Buka website GitHub Pages di Chrome.
3. Lakukan hard refresh (Ctrl+Shift+R di desktop).
4. Jika sudah terpasang sebagai aplikasi, uninstall aplikasi lama lalu install ulang.
5. Android dapat menyimpan ikon shortcut lama; hapus shortcut lama dari layar utama sebelum memasang ulang.

URL BACKEND APPS SCRIPT sudah diatur pada index.html.
