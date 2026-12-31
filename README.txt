MY PROJECT SPACE — PWA PACKAGE

Isi:
- index.html: aplikasi My Project Space
- manifest.webmanifest: identitas aplikasi agar bisa dipasang
- sw.js: cache dasar agar aplikasi dapat dibuka kembali saat offline
- icons/: ikon aplikasi

PENTING SEBELUM PINDAH:
1. Buka aplikasi My Project Space versi lama di HP.
2. Tekan tombol Backup dan simpan file JSON.
3. Setelah versi online terbuka, tekan Pulihkan backup dan pilih file JSON tadi.
Data browser versi file lokal tidak otomatis pindah ke alamat website baru.

DEPLOY:
Unggah seluruh isi folder ini ke root repository GitHub, lalu aktifkan GitHub Pages:
Settings > Pages > Deploy from a branch > main > /(root) > Save.
Tunggu sampai GitHub memberi alamat website HTTPS.
Buka alamat tersebut di Chrome Android > menu ⋮ > Install app / Tambahkan ke layar utama.

Catatan privasi:
GitHub Pages membuat file website dapat diakses publik. Jangan menaruh backup JSON atau data pribadi di repository.
Aplikasi menyimpan data proyek di penyimpanan browser perangkat, bukan di akun cloud.
