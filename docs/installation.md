
# **Instalasi Sistem**

Halaman ini menjelaskan langkah-langkah instalasi Sistem Analisis UKOM, mulai dari persiapan perangkat lunak hingga menjalankan aplikasi melalui browser.

## Persyaratan Sistem

Sebelum melakukan instalasi, pastikan perangkat telah memenuhi persyaratan berikut.

### Perangkat Lunak

| Software | Versi / Keterangan |
|---|---|
| Go | 1.26.0 |
| MySQL | Dapat menggunakan XAMPP (MySQL/MariaDB) atau server MySQL lainnya |
| Git | Untuk mengunduh source code dari GitHub |
| Browser | Google Chrome, Mozilla Firefox, Safari, atau browser lainnya |

### Akun dan Akses

- Akun Google untuk membuat Google Cloud Project dan Service Account.
- Akses ke Google Spreadsheet yang digunakan sebagai sumber data.

## 1. Mengunduh Source Code

Source code Sistem Analisis UKOM tersedia melalui repository GitHub.

1. Pastikan Git sudah terpasang pada perangkat.
2. Buka terminal atau Command Prompt.
3. Jalankan perintah berikut:

    ```bash
    git clone https://github.com/yolizaerwanda/sistem-ukom.git
    ```

4. Masuk ke direktori project:

    ```bash
    cd sistem-ukom
    ```

## 2. Memeriksa dan Menginstal Dependency

Sistem dikembangkan menggunakan bahasa pemrograman Go. Daftar dependency yang dibutuhkan tercantum dalam file `go.mod`.

Pastikan Go telah terpasang dengan menjalankan:

```bash
go version
```

Selanjutnya, unduh dependency project menggunakan perintah:

```bash
go mod download
```

Jalankan perintah tersebut dari direktori utama project.

## 3. Persiapan Database MySQL

Sistem menggunakan MySQL untuk menyimpan data pengguna, peserta, dan hasil analisis.

### 3.1. Menjalankan MySQL

1. Buka XAMPP Control Panel atau layanan MySQL yang digunakan.
2. Jalankan layanan MySQL.
3. Pastikan MySQL berhasil berjalan.

### 3.2. Membuat Database

Buka phpMyAdmin atau MySQL client, kemudian jalankan query berikut:

```sql
CREATE DATABASE `db-sistem-analisis-ukom`;
```

Nama database harus sesuai dengan konfigurasi koneksi database pada aplikasi.

### 3.3. Membuat Tabel Database

Setelah database dibuat, jalankan query SQL untuk membentuk tabel dan relasi yang dibutuhkan sistem.

Struktur database dan query pembuatan tabel dapat dilihat pada halaman [Model Data](model.md).

### 3.4. Mengatur Koneksi Database

Konfigurasi koneksi database terdapat pada file:

`config/database.go`

Pastikan konfigurasi DSN sesuai dengan database MySQL yang digunakan.

Format DSN yang digunakan aplikasi:

```go
dsn := "username:password@tcp(host:port)/nama_database"
```

Contoh konfigurasi bawaan:

```go
dsn := "root:@tcp(127.0.0.1:3306)/db-sistem-analisis-ukom"
```

Jika menggunakan konfigurasi MySQL yang berbeda, sesuaikan username, password, host, port, dan nama database pada file tersebut.

Informasi lebih lanjut mengenai konfigurasi koneksi database dapat dilihat pada halaman [Konfigurasi Sistem](configuration.md).

## 4. Konfigurasi Google Spreadsheet

Sistem menggunakan Google Sheets API dengan autentikasi Google Service Account untuk mengambil data dari spreadsheet.

Sebelum menjalankan aplikasi, pastikan:

- Google Sheets API telah diaktifkan pada Google Cloud Project.
- Google Service Account telah dibuat.
- File kredensial JSON telah tersedia.
- Google Spreadsheet telah dibagikan kepada email Service Account dengan akses minimal Viewer.
- ID spreadsheet telah disiapkan.

Langkah lengkap pembuatan Service Account, pengaturan kredensial, dan pemberian akses spreadsheet dijelaskan pada halaman [Konfigurasi Sistem](configuration.md).

## 5. Membuat File Environment

Buat file bernama `.env` pada direktori utama project.

File tersebut digunakan untuk menyimpan konfigurasi environment yang dibutuhkan aplikasi, seperti secret session dan informasi akses Google Spreadsheet.

Daftar variabel beserta fungsi dan cara pengaturannya dijelaskan pada halaman [Konfigurasi Sistem](configuration.md).

Pastikan file `.env` dan file kredensial Google tersedia sebelum menjalankan aplikasi.

## 6. Membuat Akun Pengguna

Setelah persiapan database selesai, buat akun pengguna untuk mengakses aplikasi.

Jalankan perintah berikut dari direktori utama project:

```bash
go run . create-user
```

Ikuti instruksi yang ditampilkan pada terminal untuk memasukkan username dan password.

Pastikan proses pembuatan akun berhasil sebelum melanjutkan.

## 7. Menjalankan Sistem

Setelah seluruh persiapan dan konfigurasi selesai, jalankan aplikasi menggunakan perintah:

```bash
go run .
```

Aplikasi menggunakan port `8080`.

Buka browser dan akses alamat berikut:

[http://localhost:8080](http://localhost:8080)

Halaman login akan ditampilkan apabila aplikasi berhasil berjalan.

Login menggunakan akun yang telah dibuat pada langkah sebelumnya.

## 8. Verifikasi Instalasi

Untuk memastikan sistem telah berjalan dengan baik, lakukan pemeriksaan berikut:

-  Aplikasi berhasil dijalankan tanpa error.
-  Halaman login dapat diakses melalui browser.
-  Pengguna dapat login menggunakan akun yang telah dibuat.
-  Halaman analisis dapat ditampilkan setelah login.
-  Proses Analisis dapat dijalankan.
-  Sistem berhasil mengambil data dari Google Spreadsheet dan menampilkan hasil analisis.

Jika seluruh pemeriksaan berhasil, Sistem Analisis UKOM telah siap digunakan.

