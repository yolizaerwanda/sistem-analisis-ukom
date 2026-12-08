
# **Konfigurasi Sistem**

Halaman ini menjelaskan konfigurasi yang diperlukan agar Sistem Analisis UKOM dapat terhubung dengan database MySQL dan Google Spreadsheet sebagai sumber data.

## 1. Konfigurasi Environment Variables

Sistem menggunakan file `.env` untuk menyimpan beberapa konfigurasi aplikasi. File ini dibaca menggunakan package `godotenv` melalui fungsi `godotenv.Load()` pada `main.go`.

Buat file `.env` pada direktori utama project dengan variabel berikut:

| Variabel | Fungsi |
|---|---|
| `SESSION_SECRET` | Digunakan sebagai secret key untuk mengelola session pengguna. |
| `GOOGLE_SPREADSHEET_ID` | Menyimpan ID Google Spreadsheet yang menjadi sumber data peserta. |
| `GOOGLE_CREDENTIALS_FILE` | Menentukan lokasi file JSON kredensial Google Service Account. |

**Catatan:**

- Pastikan file `.env` tersedia sebelum menjalankan aplikasi.
- Jika file `.env` tidak dapat dibaca, aplikasi akan menghentikan proses startup.
- Jangan membagikan isi `.env` kepada pihak yang tidak berwenang atau mengunggahnya ke repository publik.

## 2. Integrasi Google Spreadsheet

Sistem menggunakan Google Sheets API untuk mengambil data peserta dari Google Spreadsheet. Autentikasi dilakukan menggunakan Google Service Account dengan akses baca (*read-only*).

### 2.1. Membuat Google Cloud Project

1. Buka [Google Cloud Console](https://console.cloud.google.com/).
2. Buat project baru atau gunakan project yang sudah tersedia.
3. Pilih project yang akan digunakan.
4. Buka menu API & Services.
5. Aktifkan **Google Sheets API**.

### 2.2. Membuat Google Service Account

1. Buka menu IAM & Admin.
2. Pilih Service Accounts.
3. Buat Service Account baru.
4. Isi nama dan informasi yang diperlukan.
5. Selesaikan proses pembuatan Service Account.

### 2.3. Membuat File Kredensial

1. Buka Service Account yang telah dibuat.
2. Pilih bagian Keys.
3. Buat key baru dengan format JSON.
4. Unduh file kredensial tersebut.
5. Simpan file JSON pada direktori project atau lokasi lain yang sesuai.
6. Sesuaikan variabel `GOOGLE_CREDENTIALS_FILE` pada `.env` dengan lokasi file tersebut.

File kredensial digunakan oleh sistem untuk melakukan autentikasi ke Google Sheets API.

**Penting:** File JSON kredensial bersifat rahasia. Jangan mengunggahnya ke repository publik atau membagikannya kepada pihak yang tidak berwenang.

### 2.4. Memberikan Akses Google Spreadsheet

Agar sistem dapat membaca spreadsheet:

1. Buka file Google Spreadsheet yang digunakan sebagai sumber data.
2. Salin alamat email Service Account dari informasi kredensial.
3. Bagikan spreadsheet kepada email Service Account tersebut.
4. Berikan izin akses minimal **Viewer**.
5. Pastikan ID spreadsheet yang digunakan sudah sesuai dengan variabel `GOOGLE_SPREADSHEET_ID`.

### 2.5. Mekanisme Koneksi

Pada implementasinya, sistem menjalankan beberapa proses berikut:

1. Membaca lokasi file kredensial dari `GOOGLE_CREDENTIALS_FILE`.
2. Membaca ID spreadsheet dari `GOOGLE_SPREADSHEET_ID`.
3. Membaca file JSON kredensial.
4. Membuat konfigurasi autentikasi menggunakan Google Service Account.
5. Membuat koneksi ke Google Sheets API.
6. Mengambil informasi spreadsheet dan data dari setiap sheet.

Sistem menggunakan scope:

`https://www.googleapis.com/auth/spreadsheets.readonly`

Scope tersebut memberikan akses baca terhadap spreadsheet tanpa memberikan izin untuk mengubah isinya.

## 3. Konfigurasi Koneksi Database

Sistem menggunakan MySQL sebagai database untuk menyimpan data peserta dan hasil analisis.

Konfigurasi koneksi database terdapat pada file:

`config/database.go`

### 3.1. Parameter Koneksi

Konfigurasi koneksi database saat ini menggunakan format DSN (*Data Source Name*):

`username:password@tcp(host:port)/database`

Berikut parameter koneksi yang digunakan dalam implementasi:

| Parameter | Nilai Implementasi |
|---|---|
| Driver | MySQL |
| Username | root |
| Password | Kosong |
| Host | 127.0.0.1 |
| Port | 3306 |
| Database | db-sistem-analisis-ukom |

### 3.2. Mengubah Koneksi Database

Untuk menggunakan database dengan konfigurasi berbeda:

1. Buka file `config/database.go`.
2. Cari variabel `dsn` pada fungsi `ConnectDatabase()`.
3. Sesuaikan username, password, host, port, dan nama database.
4. Simpan perubahan.
5. Jalankan kembali aplikasi untuk menguji koneksi.

**Catatan:** Konfigurasi DSN saat ini masih ditulis langsung (*hardcoded*) pada source code dan belum menggunakan environment variables.

### 3.3. Pemeriksaan Koneksi

Pada fungsi `ConnectDatabase()`, sistem menggunakan `sql.Open()` untuk menyiapkan koneksi database dan `db.Ping()` untuk memeriksa apakah database dapat dijangkau.

Jika koneksi gagal, aplikasi akan menghentikan proses startup dan menampilkan error.

## 4. Konfigurasi Session

Sistem menggunakan package Gin Sessions dengan penyimpanan session berbasis cookie.

Konfigurasi session terdapat pada `main.go` dan menggunakan variabel `SESSION_SECRET` sebagai secret key.

Pengaturan cookie yang diterapkan:

| Pengaturan | Nilai | Keterangan |
|---|---|---|
| HttpOnly | true | Cookie tidak dapat diakses melalui JavaScript pada browser. |
| Secure | false | Cookie belum dibatasi hanya untuk koneksi HTTPS. |
| SameSite | Lax | Membatasi pengiriman cookie pada sebagian konteks lintas situs. |

**Catatan keamanan:** Untuk penerapan pada lingkungan produksi yang menggunakan HTTPS, pengaturan `Secure` perlu diubah menjadi `true` agar cookie hanya dikirim melalui koneksi HTTPS.

## 5. Konfigurasi Port Aplikasi

Aplikasi berjalan menggunakan web server Gin pada port `8080`.

Pengaturan port terdapat pada `main.go` melalui pemanggilan:

`router.Run(":8080")`

Apabila port perlu diubah, sesuaikan nilai tersebut pada source code dan jalankan kembali aplikasi.

## 6. Keamanan Konfigurasi

Beberapa hal yang perlu diperhatikan dalam menjaga keamanan konfigurasi sistem:

- Jangan mengunggah file `.env` ke repository publik.
- Jangan mengunggah file JSON kredensial Google Service Account.
- Gunakan `SESSION_SECRET` yang kuat dan tidak mudah ditebak.
- Batasi akses terhadap file konfigurasi dan kredensial.
- Gunakan password database yang kuat, terutama pada lingkungan produksi.
- Pertimbangkan untuk memindahkan konfigurasi koneksi database dari source code ke environment variables.
- Aktifkan pengaturan cookie `Secure` ketika aplikasi diterapkan menggunakan HTTPS.

