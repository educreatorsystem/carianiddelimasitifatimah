# PWA Sistem Carian ID DELIMa — SMK Engku Husain

Pakej ini boleh terus dimuat naik ke GitHub Pages dan dipasang sebagai PWA pada Android serta iPhone/iPad.

## Maklumat sistem
- **Sekolah:** SEKOLAH MENENGAH KEBANGSAAN ENGKU HUSAIN
- **URL CSV:** `https://docs.google.com/spreadsheets/d/e/2PACX-1vRqpR3qQR9K5BWuBwZNuxpPbw4wvj4rNmWb86HTOVoq11DNwXTsobb6t41RxM2CtKcTsF5T3G_s_gs3/pub?gid=0&single=true&output=csv`
- **Susunan kolum:** `Emel | Nama | Tahun/Tingkatan | Kelas`
- **Lencana:** `https://iili.io/oTgXBAN.md.png`

Sistem ini menyokong struktur 4 kolum di atas. Kolum No. KP dan Password tidak diperlukan; bahagian pengesahan akan disembunyikan apabila data tersebut tiada.

## Fail utama
- `index.html`
- `manifest.webmanifest`
- `service-worker.js`
- `offline.html`
- `.nojekyll`

## Deploy ke GitHub Pages
1. Ekstrak ZIP.
2. Muat naik semua fail ke root repository GitHub.
3. Settings → Pages → Deploy from a branch.
4. Pilih `main` dan `/ (root)`.

## Android
Buka URL GitHub Pages dalam Chrome/Edge dan pilih **Install app / Pasang**.

## iPhone/iPad
Buka URL dalam Safari → **Share / Kongsi → Add to Home Screen / Tambah ke Skrin Utama**.

## Keselamatan
Service worker tidak cache Google Sheets/CSV murid. Carian memerlukan internet.
