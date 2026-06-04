# Hero Quiz Arena V3.1 - Audio Custom dari GitHub + Tema Suara + Volume Admin

## Fitur Baru V3.1
- Bisa memakai musik sendiri dari folder GitHub, contoh: `assets/audio/hero-theme.mp3`.
- Dashboard admin memiliki input path file musik.
- Pilihan tema suara: `classic`, `arcade`, `space`, `soft`.
- Slider volume musik dan volume efek suara.
- Pengaturan audio tersimpan ke sheet `Settings` melalui Apps Script.
- Jika `musicFile` kosong atau gagal diputar, aplikasi otomatis memakai musik generator Web Audio API.

## Cara Menambahkan Musik Sendiri
1. Di repository GitHub, buat folder: `assets/audio/`.
2. Upload file audio milik Bapak, misalnya: `hero-theme.mp3`.
3. Buka aplikasi > tab Admin.
4. Isi File musik: `assets/audio/hero-theme.mp3`.
5. Pilih tema suara dan atur volume.
6. Klik `Simpan Pengaturan Audio`.

Catatan: gunakan audio yang Bapak punya hak pakainya atau audio bebas royalti.

## Cara Deploy
1. Paste `Code.gs` ke Apps Script.
2. Klik menu `Hero Quiz Arena > Setup Spreadsheet`.
3. Deploy sebagai Web App, akses Anyone.
4. Copy URL Web App ke `script.js` pada `GAS_API_URL`.
5. Upload semua file ke GitHub Pages, termasuk folder `assets/audio`.
