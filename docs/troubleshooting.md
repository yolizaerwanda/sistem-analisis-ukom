# **Troubleshooting**

Halaman ini berisi panduan untuk mengidentifikasi dan menangani masalah yang dapat terjadi ketika menjalankan Sistem Analisis UKOM. Setiap masalah dilengkapi dengan kemungkinan penyebab dan langkah penyelesaian.

## 1. Masalah Koneksi Database

### 1.1 Gagal Terhubung ke Database MySQL

**Gejala:**

Aplikasi tidak dapat dijalankan karena koneksi database gagal.

**Penyebab:**

- MySQL Server belum aktif.
- Konfigurasi koneksi database tidak sesuai.

**Solusi:**

1. Pastikan MySQL Server sedang berjalan.
2. Periksa konfigurasi koneksi pada file `config/database.go`.
3. Jalankan kembali aplikasi.

## 2. Masalah Login dan Sesi Pengguna

### 2.1 Login Selalu Gagal

**Gejala:**

Pengguna sudah memasukkan username dan password, tetapi sistem menampilkan pesan bahwa username atau password salah.

**Penyebab:**

- Username tidak terdaftar pada tabel `users`.
- Password yang dimasukkan tidak sesuai.

**Solusi:**

1. Pastikan username tersedia pada tabel `users`.
2. Periksa apakah akun sudah dibuat melalui proses pembuatan pengguna.
3. Jika diperlukan, buat ulang akun menggunakan perintah:

    ```bash
    go run . create-user
    ```

4. Coba login kembali menggunakan akun yang telah dibuat.

### 2.2 Halaman Analisis Tidak Dapat Diakses

**Gejala:**

Pengguna diarahkan kembali ke halaman login ketika mencoba membuka halaman analisis.

**Penyebab:**

- Sesi pengguna telah berakhir atau cookie sesi tidak terkirim.

**Solusi:**

1. Masukkan username dan password yang valid pada halaman login.
2. Pastikan proses login berhasil.
3. Jika masalah masih terjadi, periksa konfigurasi session middleware dan cookie pada aplikasi.

## 3. Masalah Integrasi Google Sheets

### 3.1 Data Spreadsheet Tidak Sesuai atau Tidak Terbaca

**Gejala:**

Data peserta tidak muncul dalam hasil analisis atau proses analisis mengalami kegagalan.

**Penyebab:**

- Format judul laporan tidak sesuai.
- Nilai pada kolom tidak menggunakan format yang dapat dibaca sistem.
- Struktur spreadsheet mengalami perubahan.

**Solusi:**

1. Periksa format spreadsheet berdasarkan halaman [Format Spreadsheet](spreadsheet-format.md).
2. Periksa kembali format judul laporan yang digunakan.
3. Pastikan kolom nilai, kehadiran, dan pengerjaan TO berisi data yang sesuai.
4. Jalankan kembali proses analisis setelah spreadsheet diperbaiki.

## 4. Masalah Tampilan


### 4.1 Perubahan Kode Tidak Terlihat pada Browser

**Gejala:**

Perubahan kode sudah dilakukan, tetapi tampilan aplikasi belum berubah setelah browser dimuat ulang.

**Penyebab:**

- Browser masih menggunakan file CSS atau JavaScript dari cache.

**Solusi:**

1. Pastikan perubahan kode sudah disimpan.
2. Buka kembali halaman aplikasi pada browser.
3. Tekan kombinasi tombol `Ctrl + Shift + R` untuk melakukan *Hard Refresh*.
4. Browser akan memuat ulang halaman dan mengambil kembali file yang diperlukan dari server.
5. Periksa apakah perubahan sudah ditampilkan.