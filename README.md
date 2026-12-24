# Learnify

Learnify adalah website e-learning untuk SMA/SMK di Indonesia (kelas X, XI, dan XII). Guru mengupload video materi, lalu siswa menontonnya sesuai kelas dan mata pelajaran. Website ini dibuat pada tahun 2020 untuk pembelajaran jarak jauh di masa pandemi.

![learnify-preview](https://user-images.githubusercontent.com/46257169/173141000-0a2346bf-adbc-41cb-9699-e7ffff1cba8e.png)

## Status

Desember 2026: disimpan online sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti.

Kodenya dari tahun 2020, dengan sedikit update di tahun 2022. **Jangan dipasang di internet apa adanya.** Di beberapa bagian belum ada pengecekan akses, sebagian kode database-nya belum aman, dan versi framework-nya sudah lama. Pakai di komputer sendiri saja untuk belajar.

## Fitur Tersedia

Tampilan website ini berbahasa Indonesia.

- **Siswa** bisa daftar, login, memilih kelas dan mata pelajaran, menonton video materi, membaca deskripsinya, dan berkomentar lewat Disqus.
- **Guru** bisa login dan mengupload video materi (mp4 atau mkv) beserta deskripsinya, untuk mata pelajaran yang diajarnya.
- **Admin** bisa melihat jumlah data, mengatur data siswa, guru, dan materi, serta membuat akun guru.
- **Mata pelajaran:** Matematika, IPA, Bahasa Indonesia, Bahasa Inggris, dan Pendidikan Agama Islam.

Tidak ada fitur ujian atau kuis. Deskripsi lama project ini pernah menyebutkannya, tapi fitur itu tidak pernah dibuat.

## Dibuat Dengan

- PHP dengan CodeIgniter 3.1.11 (sudah ada di folder `system`, tidak perlu Composer)
- MySQL atau MariaDB
- Bootstrap 4 (4.1 sampai 4.4, tergantung halamannya), jQuery 3.3.1, dan SweetAlert2 9.10
- Stisla 2.3.0 untuk halaman admin serta halaman login admin dan guru, Metronic untuk dashboard guru, dan template Colorlib untuk halaman publik dan halaman siswa

## Cara Menjalankan di Komputer Sendiri

Kodenya ditulis untuk PHP 7. File SQL-nya diekspor dengan PHP 7.4 dan MariaDB 10.4, jadi versi XAMPP yang paling cocok adalah yang memakai PHP 7.4. PHP 7.4 sudah tidak mendapat update keamanan, jadi pakai hanya di komputer sendiri.

1. Buka terminal di folder web server kamu (`htdocs` di XAMPP), lalu clone project ini. Ukurannya sekitar 440 MB karena contoh video dan file tema ikut disertakan.

   ```bash
   git clone --depth 1 https://github.com/syauqi/learnify.git
   ```

2. Jalankan Apache dan MySQL. Buat database dengan nama `learnify`, lalu import `database/learnify.sql`. Kamu bisa melakukannya di phpMyAdmin atau di terminal (jangan pakai PowerShell):

   ```bash
   cd learnify
   mysql -u root -e "CREATE DATABASE learnify"
   mysql -u root learnify < database/learnify.sql
   ```

3. Login database bawaannya adalah user `root` dengan password kosong. Kalau punyamu berbeda, ubah di ketiga file ini:

   - `application/config/database.php`
   - `koneksi.php`
   - `application/views/admin/koneksi.php`

4. Pastikan `mod_rewrite` di Apache aktif dan file `.htaccess` diizinkan. Di XAMPP biasanya keduanya sudah aktif. Tanpa itu, semua halaman selain beranda akan menampilkan error 404.

5. Supaya bisa mengupload materi, naikkan dua nilai ini di `php.ini` sampai lebih besar dari ukuran video kamu, lalu restart Apache. Di Linux dan macOS, web server juga perlu izin tulis ke folder `assets/materi_video`.

   ```ini
   upload_max_filesize = 64M
   post_max_size = 64M
   ```

6. Buka `http://localhost/learnify/`. Pastikan internet tetap menyala, karena banyak script dan font yang dimuat dari CDN.

### Akun

| Role  | Halaman login                             | Cara mendapatkan akun                                     |
| ----- | ----------------------------------------- | --------------------------------------------------------- |
| Siswa | "Masuk" di halaman beranda                | Daftar di `http://localhost/learnify/user/registration`   |
| Admin | `http://localhost/learnify/welcome/admin` | Pakai baris contoh di tabel `admin`                       |
| Guru  | `http://localhost/learnify/welcome/guru`  | Ditambahkan oleh admin lewat menu "Tambah Data Guru"      |

Akun contoh ada di file SQL, dan password-nya harus diganti. Password disimpan dalam bentuk hash, jadi buat hash baru dulu (ganti `your-new-password` dengan password pilihanmu):

```bash
php -r "echo password_hash('your-new-password', PASSWORD_DEFAULT), PHP_EOL;"
```

Di Windows dengan XAMPP, pakai `C:\xampp\php\php.exe` kalau perintah `php` tidak ditemukan. Setelah itu, paste hasilnya ke kolom `password` milik akun tersebut di phpMyAdmin.

## Keterbatasan

- PHP 8.2 ke atas bisa menampilkan pesan "deprecated", karena versi CodeIgniter ini dari tahun 2019.
- Akun baru langsung aktif. Verifikasi email dimatikan di kodenya, dan tidak ada fitur reset password.
- Kalau upload video gagal, form-nya tidak menjelaskan penyebabnya. Cek dulu nilai di `php.ini`.
- Isi NIP guru dengan 4 sampai 9 digit. NIP lengkap 18 digit tidak muat di kolom database.
- Komentar masuk ke forum Disqus yang tertulis di `application/config/disqus.php`. Ganti `disqus_shortname` dengan milikmu sendiri.
- Tidak ada automated test.

## Kredit

- Dibuat oleh [Syauqizaidan Khairan Khalaf](https://github.com/syauqi).
- Kontributor: [arsandev](https://github.com/arsandev), [msazzuhair](https://github.com/msazzuhair), [nanto88](https://github.com/nanto88), dan [tegarsantosa](https://github.com/tegarsantosa).
- Tema: [Stisla](https://github.com/stisla/stisla) oleh Muhamad Nauval Azhar, Metronic oleh [Keenthemes](https://keenthemes.com), dan template [Colorlib](https://colorlib.com) (CC BY 3.0) dengan style dari Rocky Ahmed.
- Kalau project ini membantu kamu, kamu bisa mendukung saya di [Trakteer](https://trakteer.id/syaufy).

## Lisensi

[Lisensi MIT](LICENSE) berlaku untuk kode yang saya tulis sendiri. Tema, gambar, video, dan library yang disertakan tetap mengikuti lisensinya masing-masing. Metronic adalah tema komersial, jadi cek dulu lisensinya sebelum kamu memakai ulang file-file tersebut.
