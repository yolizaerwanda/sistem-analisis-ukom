# **Alur Proses Sistem**

Proses analisis melibatkan beberapa komponen, yaitu browser, JavaScript, handler, service, Google Sheets API, dan MySQL.

Secara umum, proses terdiri dari beberapa tahapan:

1. Pengguna menekan tombol Proses Analisis.
2. Sistem menampilkan modal konfirmasi.
3. Browser mengirim request ke server setelah pengguna menyetujui proses.
4. Server mengambil data dari Google Spreadsheet.
5. Sistem melakukan perhitungan analisis untuk setiap laporan.
6. Hasil analisis disimpan ke MySQL.
7. Server mengembalikan response kepada browser.
8. Browser menampilkan notifikasi keberhasilan atau kesalahan.

## 1. Alur Interaksi Tombol Proses Analisis

### 1.1 Konfirmasi Pengguna

Ketika pengguna menekan tombol **Proses Analisis**, JavaScript pada `interaksi-sistem.js` akan menampilkan modal konfirmasi dengan pesan:

> Apakah yakin ingin memproses seluruh data?

Modal menyediakan dua pilihan:

- **Batal:** proses analisis dihentikan dan tidak ada request pemrosesan yang dikirimkan.
- **Ya:** sistem melanjutkan proses analisis dengan mengirimkan request ke server.

### 1.2 Pengiriman Request

Jika pengguna memilih Ya, sistem akan:

1. Menonaktifkan tombol Proses Analisis.
2. Menambahkan indikator loading.
3. Mengubah teks tombol menjadi `Memproses...`.
4. Mengirim request HTTP POST ke endpoint `/analisis/process`.
Request tersebut diproses oleh handler `ProcessAnalysis()`.

## 2. Sequence Diagram Proses Analisis

Diagram berikut menggambarkan interaksi antara pengguna, browser, JavaScript, handler, service, Google Sheets API, dan database.

```mermaid
sequenceDiagram
    actor User as Head of UKOM
    participant Browser
    participant JS1 as interaksi-sistem.js
    participant JS2 as hasil-analisis.js
    participant Handler as ProcessAnalysis
    participant Service as Services
    participant Sheets as Google Sheets API
    participant DB as MySQL

    User->>Browser: Klik tombol Proses Analisis
    Browser->>JS1: Event click
    JS1->>Browser: Tampilkan modal konfirmasi

    alt Pengguna memilih Batal
        User->>Browser: Klik Batal
        JS1->>JS1: Hentikan proses
    else Pengguna memilih Ya
        User->>Browser: Klik Ya
        JS1->>Browser: Nonaktifkan tombol dan tampilkan Memproses...
        JS1->>Handler: POST /analisis/process

        Handler->>Service: GetSpreadsheetData()
        Service->>Sheets: Ambil data seluruh spreadsheet
        Sheets-->>Service: Data seluruh sheet
        Service-->>Handler: allData

        loop Setiap data laporan
            Handler->>Service: SaveAnalysis(db, data)
            Service->>Service: AnalyzeAllBatches()
            Service->>Service: ParseMetadata()
            Service->>DB: BEGIN TRANSACTION

            loop Setiap batch
                Service->>DB: Cari atau buat data analisis
                Service->>DB: Hapus detail analisis sebelumnya
                Service->>DB: Simpan peserta
                Service->>DB: Simpan absensi
                Service->>DB: Simpan pengerjaan TO
                Service->>DB: Simpan zona
            end

            Service->>DB: COMMIT
            DB-->>Service: Status transaksi
            Service-->>Handler: Hasil penyimpanan
        end

        alt Semua data berhasil diproses
            Handler-->>JS1: Response JSON berhasil
            JS1->>JS2: Dispatch event analisis:processed
            JS2->>Browser: Simpan pesan ke sessionStorage
            JS2->>Browser: Reload halaman
            Browser->>JS1: DOMContentLoaded
            JS1->>JS1: Baca dan hapus pendingToast
            JS1->>Browser: Tampilkan toast keberhasilan
        else Terjadi kesalahan
            Handler-->>JS1: Response JSON gagal
            JS1->>JS1: Tangkap error
            JS1->>Browser: Tampilkan toast error
        end

        JS1->>Browser: Aktifkan kembali tombol
    end
```

## 3. Proses Pengambilan Data Spreadsheet

Pengambilan data spreadsheet dilakukan melalui fungsi `GetSpreadsheetData()` pada folder `services/`.

Proses ini menggunakan Google Sheets API untuk mengambil data dari spreadsheet yang telah dikonfigurasi pada aplikasi.

Data yang diperoleh kemudian dikembalikan kepada handler `ProcessAnalysis()` dalam bentuk kumpulan data laporan.

Handler melakukan perulangan terhadap seluruh data laporan tersebut dan memanggil `SaveAnalysis()` untuk setiap laporan.

Jika pengambilan data spreadsheet gagal, server mengembalikan response HTTP 500 dan proses analisis dihentikan.

## 4. Proses Penyimpanan dan Analisis Data

Proses penyimpanan hasil analisis dilakukan melalui fungsi `SaveAnalysis()` pada file `services/database-analisis.go`.

### 4.1 Analisis Data

Sebelum memulai transaksi database, sistem menjalankan:

- `AnalyzeAllBatches()` untuk melakukan analisis seluruh batch dalam data laporan.
- `ParseMetadata()` untuk mengambil informasi periode, tahun, dan institusi dari judul spreadsheet.

Jika salah satu proses tersebut mengalami kesalahan, fungsi akan mengembalikan error.

### 4.2 Memulai Transaksi Database

Setelah proses analisis dan pembacaan metadata berhasil, sistem memulai transaksi menggunakan:

```go
tx, err := db.Begin()
```

Transaksi digunakan untuk memastikan perubahan data dalam satu pemanggilan `SaveAnalysis()` dapat di-commit atau di-rollback secara keseluruhan.

### 4.3 Memeriksa Data Analisis

Untuk setiap batch, sistem menjalankan `getOrCreateAnalisisTx()`.

Pemeriksaan dilakukan berdasarkan kombinasi:

- Periode.
- Tahun.
- Institusi.
- Batch.

Jika data analisis sudah tersedia, sistem menggunakan `id_analisis` yang sudah ada.

Jika belum tersedia, sistem membuat data analisis baru dan memperoleh ID yang baru dibuat.

### 4.4 Menghapus Detail Analisis Sebelumnya

Setelah memperoleh `id_analisis`, sistem menjalankan `deleteAnalysisDetail()`.

Penghapusan dilakukan terhadap data yang memiliki `id_analisis` tersebut dengan urutan:

1. `pengerjaan_to`
2. `absensi`
3. `zona`
4. `peserta`

Data utama pada tabel `analisis` tidak dihapus.

### 4.5 Menyimpan Hasil Analisis Terbaru

Setelah detail lama dihapus, sistem menyimpan kembali hasil analisis.

Penyimpanan dilakukan melalui beberapa fungsi:

| Fungsi | Data yang Disimpan |
|---|---|
| `createPeserta()` | Data peserta, batch, persentase kehadiran, dan rata-rata TO. |
| `createAbsensi()` | Persentase kehadiran dan status kehadiran kurang dari 40%. |
| `createTO()` | Jumlah pengerjaan TO, jumlah TO yang belum dikerjakan, dan total TO. |
| `createZona()` | Jumlah peserta zona merah, kuning, hijau, dan total peserta. |

Data peserta dibuat terlebih dahulu agar ID peserta dapat digunakan ketika menyimpan hasil absensi dan pengerjaan TO.

### 4.6 Menyelesaikan Transaksi

Jika seluruh batch berhasil disimpan, sistem menjalankan:

```go
tx.Commit()
```

Jika terjadi kesalahan selama proses transaksi, fungsi mengembalikan error dan `defer tx.Rollback()` membatalkan transaksi yang belum di-commit.

## 5. Sequence Diagram Analisis Ulang

Sistem menggunakan kombinasi periode, tahun, institusi, dan batch untuk mengidentifikasi data analisis yang sudah tersimpan.

Ketika analisis dijalankan ulang dengan kombinasi metadata yang sama, sistem menggunakan data analisis yang sudah tersedia, menghapus detail hasil sebelumnya, kemudian menyimpan hasil terbaru.

```mermaid
sequenceDiagram
    participant Handler as ProcessAnalysis
    participant Service as SaveAnalysis()
    participant DB as MySQL

    Handler->>Service: SaveAnalysis(db, data)
    Service->>Service: AnalyzeAllBatches()
    Service->>Service: ParseMetadata()
    Service->>DB: BEGIN TRANSACTION

    loop Setiap batch
        Service->>DB: Cari analisis berdasarkan metadata dan batch

        alt Analisis sudah tersedia
            DB-->>Service: ID analisis ditemukan
        else Analisis belum tersedia
            Service->>DB: INSERT analisis baru
            DB-->>Service: ID analisis baru
        end

        Service->>DB: DELETE pengerjaan_to
        Service->>DB: DELETE absensi
        Service->>DB: DELETE zona
        Service->>DB: DELETE peserta

        Service->>DB: INSERT peserta
        Service->>DB: INSERT absensi
        Service->>DB: INSERT pengerjaan_to
        Service->>DB: INSERT zona
    end

    alt Semua batch berhasil
        Service->>DB: COMMIT
        DB-->>Service: Transaksi berhasil
        Service-->>Handler: Return nil
    else Terjadi kesalahan
        Service->>DB: ROLLBACK
        DB-->>Service: Transaksi dibatalkan
        Service-->>Handler: Return error
    end
```

### 5.1 Dampak Analisis Ulang

- Data utama analisis tetap menggunakan ID yang sama jika kombinasi metadata ditemukan.
- Detail hasil analisis sebelumnya dihapus sebelum hasil terbaru disimpan.
- Data peserta dan hasil analisis terkait dibuat kembali berdasarkan data spreadsheet yang diproses.
- Jika penyimpanan seluruh batch dalam satu transaksi berhasil, perubahan disimpan melalui `COMMIT`.
- Jika terjadi kesalahan sebelum transaksi berhasil di-commit, perubahan dalam transaksi tersebut dibatalkan melalui `ROLLBACK`.

### 5.2 Mekanisme Transaksi untuk Seluruh Spreadsheet

Handler `ProcessAnalysis()` melakukan perulangan terhadap seluruh data laporan yang diperoleh dari `GetSpreadsheetData()`.

Setiap data laporan diproses menggunakan satu pemanggilan `SaveAnalysis()`. Setiap pemanggilan tersebut memiliki transaksi database tersendiri yang mencakup seluruh batch dalam laporan tersebut.

Dengan demikian, jika satu laporan berhasil di-commit dan laporan berikutnya mengalami kegagalan, perubahan pada laporan yang sudah berhasil di-commit tidak ikut dibatalkan.

## 6. Penanganan Hasil Proses

Setelah proses analisis selesai, server mengembalikan response dalam format JSON.

### 6.1 Kondisi Berhasil

Jika seluruh data laporan berhasil diproses, server mengembalikan HTTP status `200` dengan response:

```json
{
  "success": true,
  "message": "Analisis semua data berhasil diproses"
}
```

Browser kemudian menjalankan event `analisis:processed`.

Listener pada `hasil-analisis.js` menangkap event tersebut dan melakukan beberapa tindakan:

1. Mencegah event diteruskan ke proses default menggunakan `event.preventDefault()`.
2. Menyimpan pesan keberhasilan pada `sessionStorage` dengan key `pendingToast`.
3. Melakukan reload halaman menggunakan `window.location.reload()`.

Setelah halaman dimuat kembali, `interaksi-sistem.js` membaca pesan `pendingToast`, menghapus pesan dari `sessionStorage`, dan menampilkan notifikasi keberhasilan menggunakan `showToast()`.

### 6.2 Kondisi Gagal

Jika pengambilan data spreadsheet gagal, server mengembalikan HTTP status `500` dengan pesan:

```json
{
  "success": false,
  "message": "Gagal mengambil data spreadsheet: ..."
}
```

Jika proses penyimpanan atau analisis gagal, server mengembalikan HTTP status `500` dengan pesan:

```json
{
  "success": false,
  "message": "Gagal memproses analisis: ..."
}
```

Browser menangkap response yang tidak berhasil dan menampilkan notifikasi kesalahan menggunakan `showToast()` dengan tipe `error`.

Pada jalur penanganan error tersebut, JavaScript tidak menjalankan event `analisis:processed` sehingga tidak melakukan reload melalui mekanisme notifikasi keberhasilan.

### 6.3 Kondisi Tombol Proses

Selama request sedang diproses:

- Tombol Proses Analisis dinonaktifkan.
- Indikator loading ditampilkan.
- Teks tombol berubah menjadi `Memproses...`.

Setelah proses selesai atau mengalami kesalahan:

- Tombol diaktifkan kembali.
- Indikator loading dihapus.
- Teks tombol dikembalikan ke kondisi semula.

## 7. Pengambilan Hasil Analisis

Setelah hasil analisis tersimpan, pengguna dapat melihat hasil berdasarkan parameter yang dipilih melalui filter tahun, periode, institusi, dan batch.

Pengambilan hasil dilakukan melalui endpoint `/analisis/result`.

Proses pengambilan data terdiri dari beberapa tahapan:

1. Browser mengirimkan parameter filter melalui query string.
2. Handler `ShowResultAnalisis()` memeriksa kelengkapan parameter.
3. Fungsi `GetResultAnalisis()` mencari ID analisis berdasarkan kombinasi filter.
4. Sistem mengambil hasil absensi, zona, dan pengerjaan TO berdasarkan ID analisis.
5. Hasil dikembalikan ke handler.
6. Handler menampilkan data melalui template `hasil-analisis.html`.

### 7.1 Filter Data

Pilihan filter diperoleh melalui endpoint berikut:

| Endpoint | Fungsi |
|---|---|
| `/api/filter/tahun` | Mengambil daftar tahun yang tersedia. |
| `/api/filter/periode` | Mengambil periode berdasarkan tahun. |
| `/api/filter/institusi` | Mengambil institusi berdasarkan tahun dan periode. |
| `/api/filter/batch` | Mengambil batch berdasarkan tahun, periode, dan institusi. |

JavaScript mengisi pilihan dropdown secara bertingkat. Jika parameter sebelumnya belum dipilih, dropdown berikutnya dinonaktifkan.

## 8. Ringkasan Proses

Secara keseluruhan, proses Sistem Analisis UKOM dapat dirangkum sebagai berikut:

```mermaid
flowchart TD
    A["Head of UKOM menekan Proses Analisis"]
    B["Modal konfirmasi"]
    C{"Konfirmasi pengguna"}
    D["Proses dihentikan"]
    E["POST /analisis/process"]
    F["Ambil data Google Spreadsheet"]
    G["Analisis seluruh batch"]
    H["Simpan hasil ke MySQL"]
    I{"Proses berhasil?"}
    J["Simpan pesan ke sessionStorage"]
    K["Reload halaman dan tampilkan toast berhasil"]
    L["Tampilkan toast error"]
    M["Tombol kembali aktif"]

    A --> B
    B --> C
    C -->|Batal| D
    C -->|Ya| E
    E --> F
    F --> G
    G --> H
    H --> I
    I -->|Ya| J
    J --> K
    I -->|Tidak| L
    K --> M
    L --> M
```