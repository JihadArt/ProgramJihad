PROGRAM JIHAD PWA — VERSI 3

Versi ini memperbaiki:
- Logo JihadArt juga tampil di header halaman (bukan tulisan PJ).
- Ikon launcher PWA memakai logo JihadArt.
- Manifest dan service worker dinaikkan ke versi 3 untuk memaksa pembaruan cache.

CARA UPDATE DI GITHUB
1. Ekstrak ZIP.
2. Masuk ke https://github.com/jihadart/ProgramJihad
3. Add file > Upload files.
4. Upload ISI folder program-jihad-pwa ke root repository, sehingga index.html, manifest.json, service-worker.js, README.txt, dan folder icons berada langsung di root.
5. Jika muncul nama file yang sama, GitHub akan memperbarui file tersebut setelah Commit changes.
6. Pastikan Settings > Pages: Deploy from a branch, branch main, folder /(root).

CEK FILE SETELAH DEPLOY
- https://jihadart.github.io/ProgramJihad/
- https://jihadart.github.io/ProgramJihad/manifest.json
- https://jihadart.github.io/ProgramJihad/service-worker.js
- https://jihadart.github.io/ProgramJihad/icons/icon-192.png
- https://jihadart.github.io/ProgramJihad/icons/icon-512.png

INSTALASI ANDROID
1. Buka URL website di Chrome (bukan browser dalam aplikasi lain).
2. Tekan menu ⋮ > Install app atau Tambahkan ke layar utama.
3. Jika sudah pernah memasang versi lama, uninstall aplikasi/shortcut lama dahulu.
4. Untuk membersihkan cache: Chrome > Setelan > Setelan situs > Semua situs > jihadart.github.io > Hapus & reset, lalu buka kembali situs.
5. Jika menu Install app belum ada, periksa apakah manifest dan service worker dapat diakses lewat alamat cek di atas. Pastikan deployment GitHub Pages sudah selesai.

CATATAN
- Tulisan logo di header sekarang juga menggunakan gambar JihadArt.
- Apps Script tetap menjadi backend.
- Data dan login Apps Script tetap memerlukan internet.
- Jangan mengunggah password atau token rahasia ke repository publik.
