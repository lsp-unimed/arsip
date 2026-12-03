# Backend Arsip Dokumen LSP UNIMED

Backend: **1 Spreadsheet (database) + 1 Apps Script (API JSON) + 1 folder Drive (file PDF)**.
Repo: `lsp-unimed/arsip`.

## File

- `Code.gs` — backend API, tempel ke Apps Script (Extensions > Apps Script).
- `appsscript.json` — manifest (timezone Asia/Jakarta, Web App anonim).
- `Database-Arsip-LSP-UNIMED.xlsx` — template database, upload ke Google Sheets.

## Tabel (nama tab = kontrak API, JANGAN diganti)

Dokumen, Revisi, SuratMasuk, Disposisi, Nomor, Agenda, AgendaButir,
Templat, TemplatKustom, Kop, Jenis, Pengguna, Log + Petunjuk.

## Deploy manual (5 langkah)

1. Upload `Database-Arsip-LSP-UNIMED.xlsx` ke Drive → buka → Save as Google Sheets
   (atau buat spreadsheet kosong; tab dibuat otomatis oleh `siapkanSheet()`).
2. Di spreadsheet: Extensions > Apps Script → hapus `Code.gs` bawaan → tempel isi
   `backend/Code.gs` → simpan.
3. Project Settings > Script Properties > tambah `ADMIN_PASS` (kata sandi admin/petugas).
4. Di editor: pilih fungsi `siapkanSheet()` → Run (setujui izin Google).
   Ini membuat/menyesuaikan semua tab + header.
5. Deploy > New deployment > Web app → Execute as: **Me** → Access: **Anyone** →
   salin URL `/exec` → simpan sebagai `API_URL` frontend.

## Login (seperti SIPINTAR: username + password)

- Akun tersimpan di tab `Pengguna` (kolom `username, nama, peran, salt,
  password_hash, aktif`). Password tidak pernah tersimpan polos.
- Sesi memakai token (6 jam; "ingat saya" 7 hari), diperiksa ulang setiap
  permintaan: akun dinonaktifkan / peran diubah / sandi diganti langsung berlaku.
- Akun pertama: di editor Apps Script jalankan sekali
  `buatAdminAwal('admin', 'Ganti-Sandi-Ini', 'Nama Admin')`, lalu Deploy ulang
  (Manage deployments > pensil > New version). Setelah bisa login, buat akun
  lain dari menu Pengguna (hanya Admin/Ketua) dan catat password awal di luar repo.
- Di frontend `arsip/index.html`: `API_URL` sudah diisi URL `/exec` deployment ini.
  Buka halaman arsip, masuk dengan username + password.

## API

- GET (tanpa login): `?aksi=ping`
- POST (login): `{aksi:'login', data:{username, password, ingat}}`
- POST (sesudah login, sertakan `token`): `saya`, `logout`, `gantiPassword`,
  `daftarPengguna`, `buatPengguna`, `aturSandi`,
  `{aksi:'list'|'ambil'|'tambah'|'ubah'|'hapus', tabel, id, data, opsi, token}`
- Khusus (butuh login): `cekNomor {nomor}`, `saranNomor {jenis,bulan,tahun}`, `ringkasan {}`


## Pembaruan Desember 2026: Arsip berdiri sendiri

SIPINTAR dan pendaftaran sertifikasi kini ditangani UPA TIK UNIMED, jadi Arsip tidak lagi memakai akun SIPINTAR.
Akun petugas disimpan di tab `Pengguna` spreadsheet Arsip dan dikelola dari menu **Pengguna** (Admin dan Ketua LSP).

Langkah memperbarui (sekali saja):

1. Buka Apps Script Arsip, ganti seluruh isi `Code.gs` dengan versi terbaru, lalu Simpan.
2. Deploy > Manage deployments > ikon pensil > Version: **New version** > Deploy. Alamat `/exec` tetap sama.
3. Pindahkan akun petugas dari SIPINTAR lama (lewati bila tab `Pengguna` Arsip sudah berisi akun yang dipakai):
   - Project Settings > Script Properties: pastikan `SIPINTAR_SHEET_ID` berisi ID spreadsheet SIPINTAR lama.
   - Di editor pilih fungsi `salinAkunDariSipintar` > Run. Hasilnya tampil di Log eksekusi.
     Password tetap sama; username yang sudah ada di Arsip tidak ditimpa.
   - Setelah berhasil, hapus property `SIPINTAR_SHEET_ID`.
4. Bila tidak ada akun sama sekali, jalankan `buatAdminAwal('admin', 'Sandi-Kuat-Anda', 'Nama Admin')` sekali.

Tab `Jenis` (kode jenis dokumen untuk penomoran) dibuat otomatis dan diisi 17 kode bawaan saat dasbor pertama kali dibuka.
Kode jenis dapat ditambah, diubah, dan dihapus dari tab **Pedoman penomoran** oleh Admin, Sekretariat, dan Ketua LSP;
kode ganda ditolak. Peran lain hanya dapat melihat.

## Pembaruan 10 Oktober 2026 — kecepatan & keamanan

Setelah menempel `Code.gs` versi ini:

1. **Deploy > Manage deployments > pensil > Version: New version > Deploy** (URL `/exec` tetap).
2. Jalankan **sekali** fungsi `privatkanBerkas()` dari editor (Run). Ini mencabut akses
   "siapa saja yang memiliki link" dari berkas arsip lama. Log eksekusi menampilkan jumlahnya.
3. Tidak perlu menjalankan `siapkanSheet()` lagi: struktur tab otomatis disesuaikan bila SKEMA berubah.

Yang berubah:

- **Hak akses dijaga di server** (`izinTabel_`, `saringBaca_`), sama dengan aturan tampilan:
  Ketua/Admin/Sekretariat penuh; bidang hanya kategorinya; kategori ASR/ASM tidak terkirim ke peran
  yang tidak berhak; hanya Ketua yang dapat mengesahkan surat; bidang tujuan disposisi hanya dapat
  menandai surat selesai; tab Log tidak dapat diubah/dihapus; tab Pengguna hanya lewat menu Pengguna
  (salt/hash tidak pernah dikirim).
- **Berkas privat**: `unggahBerkas` tidak lagi membagikan tautan publik. Berkas dibuka lewat aksi
  `lihatBerkas` setelah hak akses diperiksa, dan setiap pembukaan tercatat di Log.
- **Lebih cepat**: data akun di-cache 60 detik (dihapus otomatis saat akun diubah), struktur tab tidak
  lagi diperiksa di setiap permintaan, login langsung membawa data dasbor, dan catatan aktivitas ikut
  dalam panggilan simpan (tidak ada panggilan Log terpisah). Disposisi dan revisi memakai aksi `batch`
  (satu panggilan).
- Aksi baru: `lihatBerkas {file_id}`, `catat {pesan}`, `batch {ops:[...]}`; `login` menerima `awal:true`.

## Catatan

- Nomor surat **diketik manual** sesuai buku agenda; `cekNomor` menolak duplikat,
  `saranNomor` memberi saran urutan (075, 076, …) + 5 nomor terakhir.
- File PDF disimpan di Drive `ARSIP_LSP/<kategori>/`; cukup simpan `file_id`.
