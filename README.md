# Learnify

Learnify is an e-learning website for Indonesian high schools (SMA/SMK, classes X, XI and XII). Teachers upload video lessons, and students watch them by class and subject. It was built in 2020 for remote learning during the pandemic.

Bahasa Indonesia: lihat [ringkasan di bawah](#ringkasan-bahasa-indonesia).

![learnify-preview](https://user-images.githubusercontent.com/46257169/173141000-0a2346bf-adbc-41cb-9699-e7ffff1cba8e.png)

## Status

December 2026: kept online as a reference, not actively developed, and may be reworked later.

The code is from 2020, with small updates in 2022. **Do not put it online as it is.** Access checks are missing in places, some database code is unsafe, and the framework version is old. Use it on your own computer to learn from.

## What it does

The pages are in Indonesian.

- **Students** register, log in, choose a class and a subject, watch the lesson video, read the description and comment through Disqus.
- **Teachers** log in and upload a video lesson (mp4 or mkv) with a description, for their own subject.
- **Admins** see totals, manage students, teachers and lessons, and create teacher accounts.
- **Subjects:** Matematika, IPA, Bahasa Indonesia, Bahasa Inggris and Pendidikan Agama Islam.

There is no exam or quiz feature. Older descriptions of this project mentioned one, but it was never built.

## Built with

- PHP with CodeIgniter 3.1.11 (included in the `system` folder, no Composer needed)
- MySQL or MariaDB
- Bootstrap 4 (4.1 to 4.4, depending on the page), jQuery 3.3.1 and SweetAlert2 9.10
- Stisla 2.3.0 for the admin pages and the admin and teacher login pages, Metronic for the teacher dashboard, and a Colorlib template for the public and student pages

## Run it locally

The code was written for PHP 7. The SQL file was exported with PHP 7.4 and MariaDB 10.4, so a XAMPP version with PHP 7.4 is the closest match. PHP 7.4 no longer gets security updates, so use it only on your own computer.

1. Open a terminal in your web server folder (`htdocs` in XAMPP) and clone the project. It is about 440 MB because sample videos and theme files are included.

   ```bash
   git clone --depth 1 https://github.com/syauqi/learnify.git
   ```

2. Start Apache and MySQL. Create a database named `learnify` and import `database/learnify.sql`. You can do this in phpMyAdmin or in a terminal (not PowerShell):

   ```bash
   cd learnify
   mysql -u root -e "CREATE DATABASE learnify"
   mysql -u root learnify < database/learnify.sql
   ```

3. The default database login is user `root` with an empty password. If yours is different, change it in all three files:

   - `application/config/database.php`
   - `koneksi.php`
   - `application/views/admin/koneksi.php`

4. Make sure Apache has `mod_rewrite` on and allows `.htaccess` files. XAMPP normally has both. Without them, every page except the home page gives a 404.

5. To upload lessons, raise these two values in `php.ini` above the size of your videos, then restart Apache. On Linux and macOS, the web server also needs write access to `assets/materi_video`.

   ```ini
   upload_max_filesize = 64M
   post_max_size = 64M
   ```

6. Open `http://localhost/learnify/`. Keep the internet on, because many scripts and fonts load from a CDN.

### Accounts

| Role    | Login page                                | How to get an account                                 |
| ------- | ----------------------------------------- | ----------------------------------------------------- |
| Student | "Masuk" on the home page                  | Register at `http://localhost/learnify/user/registration` |
| Admin   | `http://localhost/learnify/welcome/admin` | Use the sample row in the `admin` table               |
| Teacher | `http://localhost/learnify/welcome/guru`  | An admin adds it under "Tambah Data Guru"             |

The sample accounts are in the SQL file, and their passwords must be changed. Passwords are stored as hashes, so make a new hash first:

```bash
php -r "echo password_hash('your-new-password', PASSWORD_DEFAULT), PHP_EOL;"
```

On Windows with XAMPP, use `C:\xampp\php\php.exe` if the `php` command is not found. Then paste the result into the `password` column of the account in phpMyAdmin.

## Known limits

- PHP 8.2 and newer can show "deprecated" messages, because this CodeIgniter version is from 2019.
- New accounts are active right away. The email verification code is switched off, and there is no password reset.
- If a video upload fails, the form does not explain why. Check the `php.ini` values first.
- Use a teacher number (NIP) of 4 to 9 digits. A full 18 digit NIP does not fit in the database column.
- Comments go to the Disqus forum named in `application/config/disqus.php`. Change `disqus_shortname` to your own.
- There are no automated tests.

## Credits

- Made by [Syauqizaidan Khairan Khalaf](https://github.com/syauqi).
- Contributors: [arsandev](https://github.com/arsandev), [msazzuhair](https://github.com/msazzuhair), [nanto88](https://github.com/nanto88) and [tegarsantosa](https://github.com/tegarsantosa).
- Themes: [Stisla](https://github.com/stisla/stisla) by Muhamad Nauval Azhar, Metronic by [Keenthemes](https://keenthemes.com), and a [Colorlib](https://colorlib.com) template (CC BY 3.0) with styles by Rocky Ahmed.
- If this project helped you, you can support the author on [Trakteer](https://trakteer.id/syaufy).

## License

The [MIT licence](LICENSE) covers the author's own code. The bundled themes, images, videos and libraries keep their own licences. Metronic is a commercial theme, so check its licence before you reuse those files.

## Ringkasan (Bahasa Indonesia)

Learnify adalah website e-learning untuk SMA/SMK kelas X, XI dan XII. Guru mengunggah video materi, siswa menonton sesuai kelas dan mata pelajaran, dan admin mengelola data siswa, guru dan materi. Fitur ujian tidak ada.

**Status (Desember 2026):** disimpan sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti. Jangan dipasang di internet apa adanya, karena keamanannya belum cukup.

Cara menjalankan:

1. Pasang XAMPP dengan PHP 7.4, lalu clone project ini ke folder `htdocs` (sekitar 440 MB).
2. Buat database `learnify`, lalu import `database/learnify.sql` lewat phpMyAdmin.
3. Jika user atau password MySQL kamu berbeda, ubah di tiga file pada langkah 3 di atas.
4. Untuk mengunggah video, naikkan `upload_max_filesize` dan `post_max_size` di `php.ini`, lalu restart Apache.
5. Buka `http://localhost/learnify/` dan daftar sebagai siswa. Akun contoh ada di file SQL, dan password-nya harus diganti (lihat bagian Accounts).
