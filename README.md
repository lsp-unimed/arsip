# Arsip Dokumen LSP UNIMED

Aplikasi arsip dokumen dan persuratan LSP UNIMED. Berdiri sendiri dengan akun petugas sendiri (sejak Desember 2026 tidak lagi terhubung ke SIPINTAR).

- Frontend: `index.html` (buka via GitHub Pages)
- Backend: `backend/Code.gs` (Apps Script + Spreadsheet + Drive)
- Panduan deploy backend: `backend/README.md`

Alur: tempel `backend/Code.gs` ke Apps Script > Run `siapkanSheet` + `siapkanDrive` > Deploy New version > isi URL `/exec` ke `API_URL` di `index.html`.

Pembaruan Desember 2026 (akun mandiri dan kode jenis yang dapat dikelola): lihat `backend/README.md` bagian "Pembaruan Desember 2026".
