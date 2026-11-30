# BALANG — Temukan Barang Hilang

BALANG adalah aplikasi web untuk mencatat barang hilang dan barang yang ditemukan. Pengguna dapat membuat dan mengelola laporan, melihat riwayat, serta mengirim permintaan klaim atau menghubungi pelapor. Admin dapat mengelola laporan dan menerima atau menolak permintaan klaim.

## Fitur

- Registrasi, login, logout, dan pengelolaan profil.
- Membuat, mengubah, dan menghapus laporan kehilangan atau temuan, termasuk foto, lokasi, deskripsi, tanggal, dan waktu.
- Melihat daftar laporan, riwayat laporan dan klaim, serta laporan yang telah selesai.
- Mengirim klaim dengan pesan, nomor WhatsApp, dan bukti gambar opsional.
- Panel admin untuk meninjau klaim dan memperbarui statusnya menjadi `accepted` atau `rejected`.
- Penyimpanan data menggunakan Oracle Database.

## Teknologi

- PHP 8.1 atau lebih baru
- Laravel 10
- Oracle Database, Oracle Instant Client, dan ekstensi PHP OCI8 versi 3.0.1 atau lebih baru
- Composer
- Node.js dan npm untuk aset frontend (Vite)

## Persiapan database Oracle

File `balang2.sql` berisi skema awal Oracle dan beberapa data contoh. File tersebut merujuk langsung ke schema `BALANG`, jadi jalankan sebagai pengguna Oracle `BALANG` (atau sesuaikan schema pada file SQL sebelum mengimpornya).

1. Buat atau siapkan koneksi Oracle dengan service name yang dapat diakses dari komputer aplikasi.
2. Hubungkan SQL Developer atau SQL*Plus sebagai `BALANG`.
3. Jalankan `balang2.sql` sebagai script. Di SQL Developer gunakan **Run Script (F5)**; di SQL*Plus jalankan `@balang2.sql` dari direktori file.
4. Pastikan pengguna Oracle tersebut memiliki hak untuk membuat dan mengubah tabel, sequence, serta view. Migrasi aplikasi berikutnya membuat kolom klaim `no_wa` dan `bukti_gambar`, lalu mencoba membuat view `v_report_details`.

Jangan jalankan `php artisan migrate:fresh` pada database yang berisi data penting. Perintah itu menghapus tabel dan sequence milik pengguna Oracle yang dikonfigurasi.

## Instalasi dan konfigurasi

1. Pasang dependensi PHP dan JavaScript dari direktori proyek:

   ```bash
   composer install
   npm install
   ```

2. Siapkan file `.env` di root proyek. Jika repository menyediakan `.env.example`, salin file tersebut terlebih dahulu; jika tidak, buat `.env` dan isi konfigurasi aplikasi serta Oracle. Contoh konfigurasi koneksi:

   ```dotenv
   APP_NAME=BALANG
   APP_ENV=local
   APP_KEY=
   APP_DEBUG=true
   APP_URL=http://127.0.0.1:8000

   DB_CONNECTION=oracle
   DB_HOST=127.0.0.1
   DB_PORT=sesuaikan dengan port kalian
   DB_TNS=isi dan sesuaikan
   DB_DATABASE=sesuaikan dengan konfigurasi kalian
   DB_USERNAME=sesuaikan
   DB_PASSWORD=sesuaikan
   DB_CHARSET=sesuaikan
   ```

   Sesuaikan host, port, service name, nama pengguna, dan kata sandi dengan instalasi Oracle Anda. Jangan commit file `.env` atau membagikan kata sandi database.

3. Buat application key, jalankan migrasi yang belum tercatat di dump, dan siapkan tautan file publik:

   ```bash
   php artisan key:generate
   php artisan migrate
   php artisan storage:link
   ```

   Pastikan koneksi database berhasil sebelum menjalankan migrasi. Migrasi view `v_report_details` dapat dilewati jika akun Oracle tidak memiliki hak `CREATE VIEW`.

4. Bangun aset frontend:

   ```bash
   npm run build
   ```

## Menjalankan aplikasi

Jalankan server Laravel:

```bash
php artisan serve
```

Buka alamat yang ditampilkan oleh Artisan, biasanya <http://127.0.0.1:8000>. Saat mengembangkan tampilan, jalankan Vite di terminal terpisah:

```bash
npm run dev
```

Pengguna dapat mendaftar melalui halaman registrasi dan akan mendapat role `user`. Pembuatan akun admin tidak tersedia melalui registrasi publik; gunakan akun admin yang sudah ada di database atau atur role akun melalui Oracle.

## Struktur data utama

- `users`: akun pengguna dan role (`user` atau `admin`).
- `reports`: laporan kehilangan atau temuan.
- `claims`: permintaan klaim/kontak beserta status dan catatan admin.
- `v_report_details`: view gabungan laporan dan informasi pelapornya (dibuat oleh migrasi Laravel jika hak Oracle mencukupi).

## Catatan

- Foto laporan dan bukti klaim diunggah ke `storage/app/public`; tampilkan melalui tautan `public/storage` yang dibuat oleh `php artisan storage:link`.
- Format foto yang diterima aplikasi adalah JPEG, PNG, atau JPG, dengan batas ukuran 2 MB; bukti klaim juga menerima WebP.
- `database/seeders/DatabaseSeeder.php` berisi data contoh untuk lingkungan yang dibangun melalui migrasi. Dump `balang2.sql` juga membawa beberapa data contoh tersendiri.
