PROGRAM JIHAD PWA V6 — FIX PATH ICON

PENYEBAB YANG DITEMUKAN:
Repository GitHub Anda menyimpan icon-192.png dan icon-512.png langsung di ROOT.
Namun index.html, manifest.json, dan service-worker.js versi sebelumnya mencari ikon di folder icons/.
Akibatnya file ikon yang diminta tidak ditemukan (404), dan proses precache service worker dapat gagal.
V6 memperbaiki semua alamat agar sesuai dengan struktur repository Anda.

CARA UPDATE:
1. Ekstrak ZIP.
2. Buka https://github.com/jihadart/ProgramJihad
3. Klik Add file > Upload files.
4. Upload file berikut langsung ke ROOT repository:
   index.html
   manifest.json
   service-worker.js
   icon-192.png
   icon-512.png
   README.txt (opsional)
5. Timpa file dengan nama sama, lalu Commit changes.
6. Tunggu GitHub Pages selesai deploy.

CEK URL:
https://jihadart.github.io/ProgramJihad/
https://jihadart.github.io/ProgramJihad/manifest.json
https://jihadart.github.io/ProgramJihad/service-worker.js
https://jihadart.github.io/ProgramJihad/icon-192.png
https://jihadart.github.io/ProgramJihad/icon-512.png

SETELAH UPDATE:
1. Hapus instalasi/shortcut lama jika pernah dibuat.
2. Di Chrome Android buka Setelan > Setelan situs > Semua situs > jihadart.github.io > Hapus & reset.
3. Tutup tab lama, buka kembali https://jihadart.github.io/ProgramJihad/ di Chrome.
4. Tunggu beberapa detik agar service worker V6 terdaftar.
5. Tekan tombol Install App di header atau menu Chrome > Install app.

CATATAN:
Tombol Install App akan memunculkan dialog asli jika Chrome telah menilai situs memenuhi syarat.
Google Apps Script tetap menjadi backend dan aplikasi memerlukan internet untuk mengambil data.
