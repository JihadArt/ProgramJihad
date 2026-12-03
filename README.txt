PROGRAM JIHAD PWA V5

Perubahan V5:
- Tombol header sekarang selalu tampil dengan tulisan "＋ Install App".
- Jika browser mendukung beforeinstallprompt, tombol membuka dialog instalasi asli.
- Jika browser belum menyediakan dialog, tombol menjelaskan langkah alternatif.
- Cache service worker dinaikkan ke V5.

Update:
1. Extract ZIP.
2. Upload seluruh isi folder ke root repository https://github.com/jihadart/ProgramJihad
3. Timpa file dengan nama sama dan Commit changes.
4. Tunggu GitHub Pages selesai deploy.
5. Buka https://jihadart.github.io/ProgramJihad/ di Chrome Android.

Catatan penting:
Tombol selalu terlihat, tetapi dialog instalasi native hanya bisa dipanggil jika Chrome menganggap website memenuhi syarat instalasi PWA dan mengirim event beforeinstallprompt. Tombol website tidak dapat memaksa Chrome melewati syarat tersebut. Jika prompt tidak muncul, tombol akan memberi petunjuk menu Chrome.
