# Sistem Manajemen Inventaris Barang

**Nama:** M. Mardiansyah  
**NIM:** 2511102441329  
**Matakuliah:** Pemrograman Web Dasar

## Tentang Aplikasi

Sistem Manajemen Inventaris Barang adalah aplikasi web sederhana yang dibuat menggunakan **PHP Native** dan **MySQL/MariaDB**. Aplikasi ini digunakan untuk mengelola data barang, kategori, stok masuk dan stok keluar, serta riwayat transaksi persediaan.

Aplikasi ini menggunakan `PDO` untuk koneksi database, `password_hash()` dan `password_verify()` untuk keamanan kata sandi, serta token CSRF untuk memvalidasi form POST.

## Fitur Aplikasi

- Registrasi dan login pengguna.
- Logout pengguna.
- Melihat daftar barang beserta stok dan kategorinya.
- Mencari barang berdasarkan nama.
- Memfilter barang berdasarkan kategori.
- Menambah, mengubah, dan menghapus barang.
- Mengunggah foto barang dalam format JPG atau PNG.
- Menambah dan mengubah kategori barang.
- Mencegah penghapusan kategori yang masih digunakan oleh barang.
- Mencatat stok barang masuk.
- Mencatat stok barang keluar.
- Mencegah stok barang menjadi negatif.
- Menampilkan riwayat transaksi stok terbaru.

## Teknologi yang Digunakan

- PHP 7.4 atau lebih baru.
- MySQL atau MariaDB.
- PDO MySQL.
- HTML5 dan CSS3.
- XAMPP atau Laragon.
- phpMyAdmin.

## Struktur Folder

```text
project-web/
├── assets/
│   ├── css/style.css
│   └── uploads/
├── auth/
│   ├── login.php
│   ├── logout.php
│   └── register.php
├── config/
│   ├── koneksi.php
│   └── layout.php
├── pages/
│   ├── dashboard.php
│   ├── edit.php
│   ├── form_barang.php
│   ├── hapus.php
│   ├── kategori.php
│   ├── stok.php
│   └── tambah.php
├── database.sql
├── index.php
└── README.md
```

## Kebutuhan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat sudah memiliki:

1. XAMPP atau Laragon.
2. Apache Web Server.
3. MySQL atau MariaDB.
4. PHP dengan ekstensi `PDO MySQL` aktif.
5. Browser web seperti Google Chrome atau Microsoft Edge.

## Cara Instalasi

### 1. Menyiapkan Folder Proyek

Salin folder `project-web` ke direktori web server:

- XAMPP: `C:\xampp\htdocs\project-web`
- Laragon: `C:\laragon\www\project-web`

### 2. Menyalakan Layanan

Nyalakan **Apache** dan **MySQL** melalui XAMPP Control Panel atau Laragon.

Pastikan kedua layanan berstatus berjalan.

### 3. Membuat Database

1. Buka `http://localhost/phpmyadmin`.
2. Pilih menu **SQL** atau **Import**.
3. Pilih file `database.sql` pada folder proyek.
4. Jalankan proses import.

File `database.sql` akan membuat:

- Database `db_inventaris`.
- Tabel `users`, `kategori`, `barang`, dan `transaksi`.
- Dua data kategori contoh.
- Dua data barang contoh.
- Satu akun pengguna demo.

### 4. Mengatur Koneksi Database

Pengaturan database terdapat pada `config/koneksi.php`:

```php
$db = new PDO(
    'mysql:host=localhost;dbname=db_inventaris;charset=utf8mb4',
    'root',
    ''
);
```

Jika konfigurasi MySQL berbeda, ubah nilai `host`, `dbname`, `username`, dan `password` sesuai pengaturan server.

Jika MySQL memakai password, isi password pada parameter kedua data akun:

```php
$db = new PDO(
    'mysql:host=localhost;dbname=db_inventaris;charset=utf8mb4',
    'root',
    'password_mysql_anda'
);
```

### 5. Menjalankan Aplikasi

Buka alamat berikut di browser:

```text
http://localhost/project-web/
```

Aplikasi akan diarahkan ke halaman login jika belum ada pengguna yang masuk.

## Akun Demo

Gunakan akun berikut untuk login:

| Username | Password |
|---|---|
| `admin` | `admin123` |

Akun dapat juga dibuat sendiri melalui halaman registrasi.

## Alur Penggunaan

1. Login menggunakan akun demo atau akun yang telah didaftarkan.
2. Gunakan menu **Barang** untuk melihat daftar barang.
3. Gunakan tombol **Tambah barang** untuk menambah data barang.
4. Pilih kategori, isi nama, stok awal, dan unggah foto jika diperlukan.
5. Gunakan menu **Kategori** untuk menambah atau mengubah kategori.
6. Gunakan menu **Stok masuk/keluar** untuk mencatat perubahan stok.
7. Perhatikan bahwa stok keluar tidak dapat diproses jika jumlahnya melebihi stok tersedia.
8. Gunakan menu **Logout** untuk keluar dari aplikasi.

## Struktur Database

### Tabel `users`

Digunakan untuk menyimpan data pengguna:

- `id` sebagai primary key.
- `username` sebagai nama pengguna unik.
- `password` sebagai kata sandi yang disimpan dalam bentuk hash.

### Tabel `kategori`

Digunakan untuk menyimpan kategori barang:

- `id` sebagai primary key.
- `nama` sebagai nama kategori.

### Tabel `barang`

Digunakan untuk menyimpan data barang:

- `id` sebagai primary key.
- `kategori_id` sebagai relasi ke tabel kategori.
- `nama` sebagai nama barang.
- `stok` sebagai jumlah persediaan.
- `foto` sebagai nama file foto barang.

### Tabel `transaksi`

Digunakan untuk menyimpan riwayat stok:

- `id` sebagai primary key.
- `barang_id` sebagai relasi ke tabel barang.
- `jenis` berisi `masuk` atau `keluar`.
- `jumlah` sebagai jumlah barang yang dipindahkan.
- `waktu` sebagai waktu pencatatan transaksi.

## Keamanan

Aplikasi ini memiliki beberapa mekanisme dasar keamanan:

- Kata sandi pengguna disimpan menggunakan password hash, bukan teks biasa.
- Input ditampilkan dengan `htmlspecialchars` untuk mengurangi risiko XSS.
- Prepared statement PDO digunakan untuk mengurangi risiko SQL injection.
- Form POST dilindungi menggunakan token CSRF.
- Upload foto dibatasi maksimal 2 MB.
- Upload foto hanya menerima format JPG/JPEG dan PNG.
- Semua proses perubahan stok dilakukan menggunakan transaksi database.

## Pemecahan Masalah

### Pesan "Koneksi database gagal"

Periksa hal berikut:

1. Pastikan layanan MySQL sudah berjalan.
2. Pastikan database `db_inventaris` sudah diimpor.
3. Pastikan nama database pada `config/koneksi.php` benar.
4. Jika MySQL memakai password, pastikan password pada `config/koneksi.php` sudah diisi dengan benar.

### Halaman Tidak Ditemukan atau Error 404

Pastikan folder proyek berada langsung di dalam folder `htdocs` dan nama foldernya adalah `project-web`.

Kemudian buka:

```text
http://localhost/project-web/
```

### Foto Tidak Tersimpan

Periksa hal berikut:

1. Format file adalah JPG, JPEG, atau PNG.
2. Ukuran file tidak lebih dari 2 MB.
3. Folder `assets/uploads` dapat ditulis oleh server web.

### Login Selalu Gagal

Periksa akun demo pada tabel `users` melalui phpMyAdmin. Jika diperlukan, daftar akun baru melalui halaman registrasi.

## Pengembangan Lebih Lanjut

Pengembangan lanjutan yang dapat ditambahkan antara lain:

- Pembatasan hak akses admin dan staf.
- Laporan stok dalam format PDF atau Excel.
- Grafik perubahan stok.
- Pencarian dan filter transaksi berdasarkan tanggal.
- Paginasi untuk daftar barang dan transaksi.
- Notifikasi ketika stok barang mencapai batas minimum.
