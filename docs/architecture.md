# **Arsitektur Sistem**

Sistem Analisis UKOM merupakan aplikasi berbasis web yang dibangun menggunakan bahasa pemrograman Go dan framework Gin. Sistem ini menggunakan MySQL sebagai database untuk menyimpan data pengguna dan hasil analisis, serta Google Spreadsheet sebagai sumber data peserta bimbingan belajar UKOM.

Arsitektur sistem terdiri dari beberapa komponen utama, yaitu browser, server Go, middleware, handler, konfigurasi, service, database, dan Google Sheets API.

Browser digunakan oleh pengguna untuk mengakses aplikasi. Request dari browser diterima oleh Gin Router, kemudian diteruskan ke handler sesuai endpoint yang diakses. Handler berkomunikasi dengan service atau fungsi konfigurasi untuk menjalankan proses aplikasi.

## 1. Diagram Komponen

Diagram berikut menggambarkan hubungan antar-komponen dalam Sistem Analisis UKOM.

```mermaid
flowchart TB
    B["Browser<br/>Pengguna"]

    subgraph APP["Go Application - Gin"]
        R["Gin Router<br/>Port 8080"]
        GM["Global Middleware<br/>Sessions dan Database Middleware"]
        AUTH["AuthRequired Middleware"]

        H1["Handler Auth"]
        H2["Handler Analisis"]

        C["Config<br/>Database dan User"]
        S["Services"]

        T["HTML Templates"]
        ST["Static Files<br/>CSS dan JavaScript"]
    end

    DB[("MySQL Database")]
    API["Google Sheets API"]
    GS["Google Spreadsheet"]

    B --> R
    R --> GM

    GM --> H1
    GM --> AUTH
    AUTH --> H2

    H1 --> C
    C --> DB

    H2 --> S
    S --> DB
    S --> API
    API <--> GS

    H1 --> T
    H2 --> T

    R --> ST
    T --> B
    ST --> B
```

### Penjelasan Komponen

| Komponen | Fungsi |
|---|---|
| Browser | Digunakan pengguna untuk mengakses halaman login dan analisis. |
| Gin Router | Menerima dan mengarahkan HTTP request berdasarkan endpoint yang didaftarkan pada `main.go`. |
| Global Middleware | Menyediakan session dan koneksi database melalui Gin Context. |
| AuthRequired Middleware | Memeriksa keberadaan `user_id` pada session sebelum pengguna mengakses route yang dilindungi. |
| Handler Auth | Menangani tampilan login, validasi proses login, dan logout. |
| Handler Analisis | Menangani proses analisis, pengambilan data filter, dan penampilan hasil analisis. |
| Config | Menyediakan fungsi koneksi database, validasi akun, dan pengelolaan password. |
| Services | Menangani pengambilan spreadsheet, perhitungan analisis, penyimpanan, dan pengambilan hasil analisis. |
| MySQL | Menyimpan data pengguna, data analisis, peserta, zona, absensi, dan pengerjaan TO. |
| Google Sheets API | Menjadi perantara aplikasi dalam mengambil data dari Google Spreadsheet. |
| HTML Templates | Menyediakan halaman antarmuka aplikasi. |
| Static Files | Menyediakan file CSS dan JavaScript untuk tampilan serta interaksi aplikasi. |

## 2. Middleware Aplikasi

Aplikasi menggunakan middleware untuk menangani session, menyediakan koneksi database, dan membatasi akses halaman tertentu.

### 2.1 Global Middleware

Global middleware didaftarkan pada `main.go` menggunakan `router.Use()`.

Terdapat dua middleware yang digunakan:

1. **Session Middleware**

    Menggunakan `gin-contrib/sessions` dengan cookie store untuk mengelola session pengguna.

2. **Database Middleware**

    Menyimpan koneksi database ke dalam Gin Context menggunakan key `db`, sehingga handler dapat mengambil koneksi tersebut melalui `c.MustGet("db")`.

Selain itu, `gin.Default()` menyediakan middleware bawaan Gin, yaitu Logger dan Recovery.

### 2.2 Authentication Middleware

Authentication middleware berada pada file `middleware/auth.go`.

Fungsi `AuthRequired()` memeriksa nilai `user_id` pada session.

- Jika `user_id` tidak ditemukan, pengguna diarahkan ke halaman `/login`.
- Jika `user_id` ditemukan, request dilanjutkan menggunakan `c.Next()`.

Middleware ini diterapkan pada route analisis dan endpoint filter, bukan pada route login dan logout.

## 3. Alur Autentikasi

Proses autentikasi melibatkan browser, handler, konfigurasi akun, MySQL, dan session.

```mermaid
sequenceDiagram
    actor User as Head of UKOM
    participant Browser
    participant Handler as Auth Handler
    participant Config
    participant DB as MySQL
    participant Session
    participant Middleware

    User->>Browser: Mengisi username dan password
    Browser->>Handler: POST /login
    Handler->>Handler: Memeriksa input kosong
    Handler->>Config: CheckLogin(username, password)
    Config->>DB: SELECT id dan password berdasarkan username
    DB-->>Config: User ID dan password hash
    Config->>Config: bcrypt.CompareHashAndPassword()
    Config-->>Handler: User ID dan status validasi

    alt Login berhasil
        Handler->>Session: Simpan user_id
        Handler-->>Browser: Redirect /analisis
        Browser->>Middleware: GET /analisis
        Middleware->>Session: Periksa user_id
        Session-->>Middleware: user_id ditemukan
        Middleware-->>Browser: Request dilanjutkan
    else Login gagal
        Handler-->>Browser: Redirect /login dengan pesan error
    end
```

### Penjelasan Autentikasi

1. Pengguna memasukkan username dan password pada halaman login.
2. Handler `ProcessLogin()` menerima data melalui HTTP POST.
3. Sistem memeriksa apakah username dan password sudah diisi.
4. Fungsi `CheckLogin()` mencari akun berdasarkan username pada tabel `users`.
5. Password yang dimasukkan dibandingkan dengan password hash menggunakan bcrypt.
6. Jika valid, sistem menyimpan `user_id` ke dalam session.
7. Pengguna diarahkan ke halaman analisis.
8. Middleware `AuthRequired()` memeriksa session sebelum request halaman analisis dilanjutkan.

Jika proses login gagal, pengguna diarahkan kembali ke halaman login dengan pesan kesalahan.

## 4. Struktur Folder dan File

Struktur folder Sistem Analisis UKOM dikelompokkan berdasarkan tanggung jawab masing-masing bagian aplikasi.

### 4.1 Folder `config/`

Folder ini berisi konfigurasi dan fungsi pendukung yang berkaitan dengan database dan akun pengguna.

| File | Fungsi |
|---|---|
| `database.go` | Mengatur koneksi aplikasi ke MySQL. |
| `user.go` | Memvalidasi username dan password pengguna menggunakan bcrypt. |
| `create-password.go` | Menyediakan fungsi untuk membuat password hash. |

### 4.2 Folder `handlers/`

Folder ini berisi fungsi untuk menangani HTTP request dan memberikan response kepada pengguna.

| File | Fungsi |
|---|---|
| `auth.go` | Menangani tampilan login, proses login, dan logout. |
| `analisis.go` | Menangani proses analisis, pengambilan data filter, dan penampilan hasil analisis. |

### 4.3 Folder `middleware/`

Folder ini berisi middleware untuk membatasi akses pengguna.

| File | Fungsi |
|---|---|
| `auth.go` | Memeriksa keberadaan `user_id` pada session sebelum pengguna mengakses route yang dilindungi. |

### 4.4 Folder `models/`

Folder ini berisi struktur data yang digunakan untuk merepresentasikan data dalam aplikasi.

| File | Fungsi |
|---|---|
| `absensi.go` | Struktur data terkait absensi peserta. |
| `analisis.go` | Struktur data terkait informasi dan hasil analisis. |
| `peserta.go` | Struktur data peserta bimbingan belajar UKOM. |
| `to.go` | Struktur data terkait pengerjaan TO. |
| `zona.go` | Struktur data terkait hasil pengelompokan zona. |

### 4.5 Folder `services/`

Folder ini berisi proses utama aplikasi, termasuk integrasi spreadsheet, perhitungan analisis, dan interaksi dengan database.

| File | Fungsi |
|---|---|
| `analisis.go` | Mengolah data peserta dan menghitung hasil analisis zona, absensi, serta pengerjaan TO. |
| `database-analisis.go` | Menyimpan hasil analisis ke MySQL serta mengambil data hasil analisis dan pilihan filter. |
| `google-sheets.go` | Mengambil data dari Google Spreadsheet melalui Google Sheets API. |
| `metadata.go` | Mengolah metadata laporan, seperti periode, tahun, dan institusi. |
| `to.go` | Mengidentifikasi kolom TO aktif berdasarkan data batch. |

### 4.6 Folder `templates/`

Folder ini berisi file HTML yang digunakan untuk menampilkan halaman aplikasi.

| File | Fungsi |
|---|---|
| `login.html` | Menampilkan halaman login pengguna. |
| `hasil-analisis.html` | Menampilkan halaman analisis dan hasil analisis. |

### 4.7 Folder `static/`

Folder ini berisi aset antarmuka yang digunakan pada halaman aplikasi.

| Lokasi | Fungsi |
|---|---|
| `css/style.css` | Mengatur tampilan dan tata letak halaman aplikasi. |
| `js/hasil-analisis.js` | Menangani filter hasil analisis, tab, pagination, penyalinan, pengunduhan, grafik zona, dan pembaruan halaman setelah analisis berhasil. |
| `js/interaksi-sistem.js` | Menangani modal konfirmasi, tombol proses analisis, toast notification, dan interaksi umum sistem. |

### 4.8 File pada Root Project

| File | Fungsi |
|---|---|
| `main.go` | Titik awal aplikasi, memuat konfigurasi, middleware, template, static files, dan route. |
| `create-user.go` | Menyediakan proses pembuatan akun pengguna melalui perintah aplikasi. |
| `go.mod` | Mendefinisikan module dan dependensi Go. |
| `go.sum` | Menyimpan checksum dependensi Go. |
| `README.md` | Berisi informasi umum proyek. |
| `.env` | Menyimpan konfigurasi lingkungan aplikasi. |
| `.gitignore` | Menentukan file atau folder yang tidak disertakan dalam Git. |
| `credentials.json` | Berisi kredensial service account untuk integrasi Google Sheets. |

## 5. Teknologi yang Digunakan

| Teknologi | Penggunaan |
|---|---|
| Go | Bahasa pemrograman backend. |
| Gin | Framework untuk HTTP routing dan handler. |
| MySQL | Database aplikasi. |
| Google Sheets API | Mengambil data dari spreadsheet. |
| HTML | Struktur halaman aplikasi. |
| CSS | Pengaturan tampilan halaman. |
| JavaScript | Menangani interaksi pada browser. |
| bcrypt | Membandingkan password dengan password hash. |
| Cookie Session | Mengelola session autentikasi pengguna. |
