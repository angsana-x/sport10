# SPORT10 · Aplikasi Turnamen & Pesta Olahraga

Jadwal, hasil langsung, klasemen, bagan, dan juara untuk **catur beregu, bola voli, tenis meja beregu, dan futsal**.
Bisa dipakai untuk event apa saja: RT/RW, kantor, sekolah, komunitas. Nama aplikasi, penyelenggara, logo, dan warna diatur dari menu **Kelola › Identitas** tanpa mengubah kode.

## Cara kerja (kenapa cepat)

| Lapisan | Isi | Waktu tampil |
|---|---|---|
| 1. Data terakhir di HP | Disimpan otomatis setiap kali aplikasi dibuka | ± 0,5 detik |
| 2. `data.json` (snapshot) | Diterbitkan Apps Script ke repo ini tiap 10 menit bila data berubah | ± 1 detik |
| 3. Server Apps Script | Data langsung, menyusul di latar | 2–6 detik |

Label di kanan atas: **Data 14.20** (data pukul 14.20, versi terbaru sedang dimuat) · **Live** (tersambung) · **Terputus** (ketuk untuk mencoba lagi).

## Fitur utama

- Format **babak grup + gugur** (grup penuh atau partial), **liga**, atau **sistem gugur langsung** (bagan dua sisi, bye otomatis).
- **Ketersediaan papan/lapangan fleksibel**: isi jumlah set papan catur (atau lapangan/meja) yang tersedia, aplikasi menghitung berapa laga bisa berjalan bersamaan, menjadwalkan grup secara paralel, dan memberi tahu berapa slot jam yang dibutuhkan.
- Laga gugur catur seri: **Papan 1 → kilat** atau **Armageddon** (Putih 5′ vs Hitam 4′, remis = Hitam menang).
- Pengecek bentrok: tim main dua kali, meja dipakai bersamaan, babak gugur terjadwal sebelum grup selesai.
- **Identitas aplikasi & per lomba**: nama, penyelenggara, logo, warna tema.
- **Mode layar besar / proyektor**: jadwal, klasemen, dan bagan bergantian otomatis + QR. Buka lewat tombol 📺 atau tambahkan `&layar=1` di link.
- **QR bawaan** (tanpa layanan luar), **ekspor CSV** (jadwal & hasil, klasemen, statistik pemain), 7 jenis dokumen cetak.
- Akun per orang (nama + PIN) dengan peran Admin utama / PIC cabang / Pencatat, akses per lomba, log aktivitas.

## Isi repo

| File | Fungsi |
|---|---|
| `index.html` | Aplikasi lengkap. Membaca dan menyimpan data lewat API Apps Script. |
| `404.html` | Salinan `index.html`, supaya link yang salah ketik tetap membuka aplikasi. |
| `sw.js` | Service worker: kunjungan ulang langsung terbuka walau sinyal lemah. |
| `data.json` | Snapshot data publik. **Jangan diedit manual**, karena isinya ditimpa otomatis. |
| `logo.webp`, `icon-*.png`, `og-image.jpg`, `manifest.webmanifest` | Logo bawaan, ikon aplikasi, gambar pratinjau link WhatsApp. |
| `.nojekyll` | Supaya GitHub Pages menyajikan file apa adanya. |

## Pasang baru (untuk event / organisasi lain)

1. **Spreadsheet + Apps Script**: buat Google Spreadsheet baru → Ekstensi → Apps Script. Tempel `Code.gs`, buat file HTML bernama **Index** lalu tempel `Index.html`.
2. **Deploy** → Deployment baru → Aplikasi web (Jalankan sebagai: *Saya* · Akses: *Siapa saja*). Salin URL `…/exec`.
3. Buka URL itu → buat akun **Admin utama** → **Kelola › Identitas**: isi nama aplikasi, penyelenggara, logo, warna.
4. (Opsional, tampilan instan & link pendek) **GitHub Pages**: buat repo publik, unggah isi folder ini, aktifkan Pages (branch `main`). Di `index.html` ganti nilai `url:` di baris `var BOOT = …` dengan URL `…/exec` milik Anda, dan `publik:` dengan alamat Pages Anda.
5. Apps Script → Setelan proyek → **Properti skrip**: `GH_REPO` = `namaakun/namarepo`, `GH_TOKEN` = fine-grained token (hanya repo itu, izin **Contents: Read and write**). Lalu jalankan fungsi **`pasangOtomatis`** sekali dari editor.

## Memperbarui versi

1. Apps Script: ganti isi `Code.gs` dan file `Index`, lalu **Deploy → Kelola deployment → Edit (ikon pensil) → Versi: Versi baru → Deploy**. Jangan pilih "Deployment baru", karena URL `…/exec` akan berubah dan versi GitHub terputus.
2. GitHub: unggah semua file folder ini, timpa yang lama (`data.json` placeholder akan ditimpa otomatis ≤10 menit).
3. HP pengguna: ketuk **Muat ulang** pada bar versi baru.

## Privasi

`data.json` bersifat publik dan tersimpan di riwayat repo. Isinya hanya nama tim, nama pemain, jadwal, hasil, dan identitas aplikasi.
Yang tidak pernah ikut ke `data.json`: nomor HP, nama pendamping, kelas/sekolah, akun & PIN, log aktivitas.
Bila nama peserta tidak boleh tampil publik, cukup gunakan URL Apps Script (tanpa GitHub Pages), atau pakai nama tim saja.

## Pengaturan di Apps Script (Properti skrip)

| Kunci | Isi |
|---|---|
| `GH_TOKEN` | Fine-grained token GitHub: hanya repo aplikasi, izin **Contents: Read and write**. |
| `GH_REPO` | `namaakun/namarepo` |
| `GH_BRANCH` | `main` (terisi otomatis) |
| `PUBLIC_URL` | Alamat GitHub Pages (terisi otomatis dari `GH_REPO`) |

Lupa PIN Admin utama? Jalankan fungsi **`resetPin`** dari editor Apps Script (PIN menjadi 123456, segera ganti).
