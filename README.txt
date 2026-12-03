# PWA Program Jihad PJ Pemuda Persis GG Laksana

PWA ini adalah pembungkus (launcher) untuk aplikasi Google Apps Script yang sudah ada.
Google Apps Script tetap menjadi backend dan sumber data. File GitHub Pages tidak menggantikan Code.gs atau Index.html Apps Script.

## Isi folder
- `index.html` : tampilan PWA dan iframe ke Apps Script
- `manifest.json` : nama, warna, ikon, dan pengaturan instalasi
- `service-worker.js` : cache file statis PWA dan fallback saat offline
- `icons/` : ikon aplikasi 192px dan 512px

## Cara pasang di GitHub dari nol
1. Masuk ke https://github.com dan login.
2. Klik tombol **New repository**.
3. Isi nama repository: `program-jihad-pwa`.
4. Pilih **Public**, lalu klik **Create repository**.
5. Di halaman repository, klik **Add file** > **Upload files**.
6. Ekstrak ZIP ini di komputer. Buka folder `program-jihad-pwa`, lalu unggah semua ISI folder (index.html, manifest.json, service-worker.js, dan folder icons), bukan ZIP-nya.
7. Klik **Commit changes**.
8. Buka tab **Settings** repository.
9. Pilih **Pages** di menu kiri.
10. Pada **Build and deployment**, pilih **Deploy from a branch**.
11. Branch pilih **main**, folder pilih **/(root)**, lalu klik **Save**.
12. Tunggu proses publikasi. Alamat PWA biasanya:
    `https://USERNAME.github.io/program-jihad-pwa/`
    Ganti `USERNAME` dengan username GitHub milik Anda.

## Cara install
- Buka alamat GitHub Pages tersebut di Chrome Android.
- Tunggu halaman selesai dibuka.
- Gunakan menu Chrome (titik tiga) > **Install app** atau **Tambahkan ke layar utama**.
- Di komputer, Chrome/Edge biasanya menampilkan ikon install di address bar atau menu browser.

## Penting
- Deployment Apps Script harus aktif dan dapat diakses oleh pengguna yang dituju. Jika Apps Script meminta login Google, pengguna harus login sesuai pengaturan akses deployment.
- PWA ini membutuhkan internet untuk memuat data Apps Script. Service worker hanya menyimpan shell PWA, bukan data, login, atau halaman Google Apps Script.
- Jangan menyimpan password, token, atau data rahasia di repository GitHub. GitHub Pages adalah situs publik.
- Jika aplikasi Apps Script menolak tampil di dalam iframe, buka lewat tombol **Buka langsung**. Deployment Apps Script perlu mengizinkan embedding (pada proyek Anda sebelumnya menggunakan `XFrameOptionsMode.ALLOWALL`).
- Jika URL deployment Apps Script berubah, ubah URL pada `src` iframe dan konstanta `APP_URL` di `index.html`.
