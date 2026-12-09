# **Daftar Rute**

Sistem Analisis UKOM menggunakan HTTP routing dari framework Gin untuk menangani request dari browser.

Setiap route memiliki URL, HTTP method, handler, dan fungsi yang berbeda.

Route aplikasi dikelompokkan menjadi:

1. Route autentikasi.
2. Route halaman analisis.
3. Route proses analisis.
4. Route API filter.
5. Route pengambilan hasil analisis.
6. Route file statis.

## 1. Daftar Route

### 1.1 Route Autentikasi

| URL | Method | Handler | Middleware | Fungsi |
|---|---|---|---|---|
| `/login` | GET | `ShowLogin` | Session dan Database | Menampilkan halaman login. |
| `/login` | POST | `ProcessLogin` | Session dan Database | Memproses username dan password pengguna. |
| `/logout` | GET | `Logout` | Session dan Database | Menghapus session pengguna dan mengarahkan kembali ke halaman login. |

### 1.2 Route Halaman Analisis

| URL | Method | Handler | Middleware | Fungsi |
|---|---|---|---|---|
| `/analisis` | GET | Handler inline pada `main.go` | `AuthRequired` | Menampilkan halaman hasil analisis melalui template `hasil-analisis.html`. |

### 1.3 Route Proses Analisis

| URL | Method | Handler | Middleware | Fungsi |
|---|---|---|---|---|
| `/analisis/process` | POST | `ProcessAnalysis` | `AuthRequired` | Mengambil data Google Spreadsheet, memproses analisis, dan menyimpan hasilnya ke database. |

### 1.4 Route API Filter

| URL | Method | Handler | Middleware | Fungsi |
|---|---|---|---|---|
| `/api/filter/tahun` | GET | `GetFilterTahun` | `AuthRequired` | Mengambil daftar tahun yang tersedia. |
| `/api/filter/periode` | GET | `GetFilterPeriode` | `AuthRequired` | Mengambil daftar periode berdasarkan tahun yang dipilih. |
| `/api/filter/institusi` | GET | `GetFilterInstitusi` | `AuthRequired` | Mengambil daftar institusi berdasarkan tahun dan periode yang dipilih. |
| `/api/filter/batch` | GET | `GetFilterBatch` | `AuthRequired` | Mengambil daftar batch berdasarkan tahun, periode, dan institusi yang dipilih. |

### 1.5 Route Hasil Analisis

| URL | Method | Handler | Middleware | Fungsi |
|---|---|---|---|---|
| `/analisis/result` | GET | `ShowResultAnalisis` | `AuthRequired` | Mengambil dan menampilkan hasil analisis berdasarkan parameter tahun, periode, institusi, dan batch. |

## 2. Detail Parameter Route

### 2.1 `/login`

**GET**

Digunakan untuk menampilkan halaman login.

**POST**

Digunakan untuk mengirimkan data autentikasi pengguna.

Parameter form:

| Parameter | Keterangan |
|---|---|
| `username` | Username akun pengguna. |
| `password` | Password akun pengguna. |

Jika autentikasi berhasil, sistem menyimpan `user_id` ke dalam session dan mengarahkan pengguna ke `/analisis`.

Jika autentikasi gagal, pengguna diarahkan kembali ke `/login` dengan pesan kesalahan.

### 2.2 `/analisis/process`

**POST**

Digunakan untuk menjalankan seluruh proses analisis.

Tahapan proses:

1. Mengambil data spreadsheet melalui `GetSpreadsheetData()`.
2. Memproses setiap data laporan menggunakan `SaveAnalysis()`.
3. Menyimpan hasil analisis ke database.
4. Mengembalikan response dalam format JSON.

Contoh response berhasil:

```json
{
  "success": true,
  "message": "Analisis semua data berhasil diproses"
}
```

Contoh response gagal:

```json
{
  "success": false,
  "message": "Gagal memproses analisis: ..."
}
```

### 2.3 `/api/filter/tahun`

**GET**

Mengambil daftar tahun yang tersedia pada database.

### 2.4 `/api/filter/periode`

**GET**

Mengambil daftar periode berdasarkan tahun yang dipilih.

Parameter query:

| Parameter | Keterangan |
|---|---|
| `tahun` | Tahun yang dipilih pengguna. |

### 2.5 `/api/filter/institusi`

**GET**

Mengambil daftar institusi berdasarkan tahun dan periode.

Parameter query:

| Parameter | Keterangan |
|---|---|
| `tahun` | Tahun yang dipilih pengguna. |
| `periode` | Periode yang dipilih pengguna. |

### 2.6 `/api/filter/batch`

**GET**

Mengambil daftar batch berdasarkan tahun, periode, dan institusi.

Parameter query:

| Parameter | Keterangan |
|---|---|
| `tahun` | Tahun yang dipilih pengguna. |
| `periode` | Periode yang dipilih pengguna. |
| `institusi` | Institusi yang dipilih pengguna. |

### 2.7 `/analisis/result`

**GET**

Digunakan untuk mengambil dan menampilkan hasil analisis berdasarkan filter yang dipilih.

Parameter query:

| Parameter | Keterangan |
|---|---|
| `tahun` | Tahun laporan. |
| `periode` | Periode laporan. |
| `institusi` | Institusi peserta. |
| `batch` | Batch bimbingan belajar UKOM. |

Jika parameter belum lengkap, handler mengembalikan HTTP status `400` dan menampilkan halaman dengan pesan kesalahan.

Jika parameter lengkap, sistem mengambil hasil zona, absensi, dan pengerjaan TO dari database.

## 3. Route File Statis

Selain route aplikasi, Gin juga menyediakan akses terhadap file statis melalui konfigurasi:

```go
router.Static("/static", "./static")
```

File statis digunakan untuk menyediakan CSS dan JavaScript kepada browser.

Contoh lokasi file:

| URL | File |
|---|---|
| `/static/css/style.css` | `static/css/style.css` |
| `/static/js/hasil-analisis.js` | `static/js/hasil-analisis.js` |
| `/static/js/interaksi-sistem.js` | `static/js/interaksi-sistem.js` |

## 4. Middleware pada Route

Aplikasi menggunakan middleware global dan middleware autentikasi.

### 4.1 Middleware Global

Middleware berikut diterapkan secara global melalui `router.Use()`:

- Session Middleware untuk mengelola session pengguna.
- Database Middleware untuk menyediakan koneksi database pada Gin Context.
- Logger dan Recovery bawaan dari `gin.Default()`.

### 4.2 Middleware Autentikasi

Middleware `AuthRequired()` diterapkan pada:

- `GET /analisis`
- `POST /analisis/process`
- `GET /api/filter/tahun`
- `GET /api/filter/periode`
- `GET /api/filter/institusi`
- `GET /api/filter/batch`
- `GET /analisis/result`

Route login dan logout tidak menggunakan `AuthRequired()`.

## 5. Ringkasan Route

| No. | URL | Method | Keterangan |
|---:|---|---|---|
| 1 | `/login` | GET | Menampilkan halaman login. |
| 2 | `/login` | POST | Memproses login pengguna. |
| 3 | `/logout` | GET | Menghapus session pengguna. |
| 4 | `/analisis` | GET | Menampilkan halaman analisis. |
| 5 | `/analisis/process` | POST | Memproses seluruh data spreadsheet. |
| 6 | `/api/filter/tahun` | GET | Mengambil pilihan tahun. |
| 7 | `/api/filter/periode` | GET | Mengambil pilihan periode. |
| 8 | `/api/filter/institusi` | GET | Mengambil pilihan institusi. |
| 9 | `/api/filter/batch` | GET | Mengambil pilihan batch. |
| 10 | `/analisis/result` | GET | Mengambil dan menampilkan hasil analisis. |