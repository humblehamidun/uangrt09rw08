# Panduan Deploy ke Domain & Hosting Rumahweb

Aplikasi **KEUANGAN RT 09 RW 08** sudah dikonfigurasi agar siap di-upload langsung ke **hosting cPanel Rumahweb** (Apache / LiteSpeed) baik di **domain utama**, **subdomain**, maupun **subfolder**.

---

## Ringkasan Konfigurasi yang Sudah Diterapkan

1. **`vite.config.ts`** — Menggunakan `base: process.env.VITE_BASE_PATH || './'` sehingga seluruh file CSS/JS berjalan normal di domain utama (`domainanda.com`), subdomain (`keuangan.domainanda.com`), maupun subfolder (`domainanda.com/keuangan`).
2. **`public/.htaccess`** — Otomatis ikut masuk ke folder `dist/` saat build, sudah berisi:
   - Redirect otomatis ke **HTTPS** (aman untuk **AutoSSL / Let's Encrypt** cPanel karena mengecualikan folder `.well-known/`).
   - Fallback SPA ke `index.html`.
   - MIME type modern untuk modul JavaScript (`.js`, `.mjs`), CSS, SVG, JSON, dan font.
   - Proteksi akses file sensitif dan *directory listing* (`Options -Indexes`).
   - Kompresi Gzip/Deflate dan aturan *caching* (`index.html` tanpa cache agar update langsung tampil, file di `assets/` di-cache 1 tahun).
3. **`.env.example`** — Sudah mencantumkan variabel opsional `VITE_SITE_URL` dan `VITE_BASE_PATH`.

---

## Langkah 1: Build Aplikasi

Jalankan di terminal komputer lokal (setelah `npm install`):

```bash
npm run build
```

Hasil build akan berada di dalam folder **`dist/`**, berisi:
- `index.html`
- `.htaccess` *(file tersembunyi — pastikan ikut ter-upload!)*
- `assets/` (seluruh file JS & CSS produksi)

---

## Langkah 2: Upload ke Hosting Rumahweb (cPanel)

1. Login ke **cPanel Rumahweb** (`https://domainanda.com:2083` atau melalui Clientzone Rumahweb).
2. Buka menu **File Manager**.
3. Masuk ke folder tujuan:
   - **Domain utama**: `public_html/`
   - **Subdomain**: folder *Document Root* subdomain tersebut (misal `public_html/keuangan/` atau `keuangan.domainanda.com/`)
   - **Subfolder**: misal `public_html/rt09/`
4. Klik **Settings** (pojok kanan atas File Manager) &rarr; centang **Show Hidden Files (dotfiles)** &rarr; klik **Save** agar file `.htaccess` terlihat.
5. Kompres **isi folder `dist/`** (bukan foldernya, langsung `index.html`, `.htaccess`, dan folder `assets/`) menjadi file `.zip` di komputer Anda.
6. Klik **Upload** di File Manager cPanel, upload file `.zip` tersebut, lalu **Extract** langsung ke folder tujuan.
7. Setelah berhasil diekstrak, hapus file `.zip` dari hosting agar rapi.

---

## Langkah 3: Hubungkan Domain & Aktifkan SSL (HTTPS)

### A. Jika Domain & Hosting Sama-Sama di Rumahweb
- Biasanya domain sudah otomatis terhubung ke hosting.
- Jika domain belum mengarah, cek di Clientzone Rumahweb &rarr; **Domains** &rarr; **Nameservers** &rarr; pastikan menggunakan nameserver hosting Rumahweb (sesuai email aktivasi hosting, misalnya `ns1.rumahweb.com`–`ns4.rumahweb.com`).

### B. Jika Domain Dibeli Terpisah / Menggunakan Subdomain
- Tambahkan **A Record** di menu **Zone Editor** (cPanel) atau panel DNS domain Anda:
  - **Name / Host**: `@` (untuk domain utama) atau `keuangan` (untuk subdomain)
  - **Value / Points to**: IP server hosting Rumahweb (bisa dilihat di sidebar kanan cPanel pada bagian *Shared IP Address*)
  - **TTL**: default (misal `14400` atau `3600`)
- Tunggu propagasi DNS (biasanya 15 menit – 24 jam).

### C. Aktifkan SSL Gratis (AutoSSL)
1. Di cPanel Rumahweb, buka menu **SSL/TLS Status**.
2. Centang domain/subdomain Anda &rarr; klik **Run AutoSSL**.
3. Setelah status berubah menjadi hijau (*AutoSSL Domain Validated*), redirect HTTPS di `.htaccess` akan otomatis mengarahkan seluruh pengunjung ke `https://`.

---

## Langkah 4: Pindahkan Data Lama ke Domain Baru (Penting!)

Karena aplikasi ini menyimpan data di **`localStorage` peramban** (terikat pada alamat domain), data di URL lama **tidak otomatis berpindah** ke domain baru Rumahweb:

1. Buka aplikasi di **URL lama** &rarr; masuk ke menu **Pengaturan** &rarr; klik **Download File Backup JSON**.
2. Buka aplikasi di **domain Rumahweb baru** (`https://domainanda.com`) &rarr; masuk ke **Pengaturan** &rarr; klik **Pilih File JSON untuk Dipulihkan** dan pilih file cadangan tadi.

> **Catatan Opsional (Database Online):** Jika nantinya ingin data tersinkronisasi antar perangkat (HP/laptop berbeda), isi variabel `VITE_FIREBASE_*` pada file `.env` sebelum menjalankan `npm run build` dan upload ulang isi `dist/` ke Rumahweb.
