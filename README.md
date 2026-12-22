# rekapkdmpkrj — Website Terintegrasi Google Sheets

Aplikasi web single-file untuk pendataan kuota & pembelian harian **Koperasi Desa/Kelurahan Merah Putih Desa Karangrejo** dengan dukungan multi-toko, kebijakan kuota fleksibel, dan sinkronisasi database Google Sheets lintas perangkat.

## Struktur Folder
- `index.html` — Aplikasi web utama (UI, logika kuota, multi-toko, dan Google Sheets sync).
- `.nojekyll` — Menonaktifkan pemrosesan Jekyll di GitHub Pages.

## Deploy ke Website (GitHub Pages)
1. Buat repository baru di GitHub (misal: `rekapkdmpkrj`).
2. Upload `index.html` dan `.nojekyll` ke branch `main`.
3. Buka **Settings → Pages**, pilih **Deploy from a branch** → `main` / `/ (root)` → **Save**.

## Integrasi Database Google Sheets (Multi-Perangkat)
1. Buat Google Spreadsheet baru → **Ekstensi → Apps Script**.
2. Di aplikasi, masuk sebagai Admin → **Pengaturan & User** → klik **Salin Kode Apps Script**, tempel ke Apps Script, lalu simpan.
3. Deploy sebagai **Web App** (*Execute as: Me*, *Who has access: Anyone*), salin URL `/exec`.
4. Tempel URL di **Pengaturan & User**, klik **Simpan URL**, lalu klik **Salin Link Terintegrasi** (`?gs=...`) agar perangkat lain otomatis terhubung.
