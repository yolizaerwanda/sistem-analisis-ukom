# **Keterbatasan Sistem**

Sistem Analisis UKOM telah menyediakan fungsi autentikasi pengguna, pengambilan data dari Google Spreadsheet, pemrosesan analisis, penyimpanan hasil ke database, serta penampilan dan pengunduhan hasil analisis.

Namun, masih terdapat beberapa keterbatasan pada implementasi saat ini. Keterbatasan tersebut perlu diperhatikan sebagai bahan evaluasi dan pengembangan sistem selanjutnya.

## 1. Keterbatasan Pengujian Sistem

**Kondisi saat ini:**

Pengujian sistem masih perlu ditingkatkan, terutama dalam bentuk pengujian otomatis (*automated testing*) untuk fungsi-fungsi utama aplikasi.

**Dampak:**

- Kesalahan pada fungsi tertentu berpotensi tidak terdeteksi sebelum aplikasi digunakan.
- Perubahan kode dapat memengaruhi fungsi lain yang sebelumnya berjalan dengan baik.
- Proses pemeriksaan sistem masih membutuhkan pengujian secara manual.

**Rencana perbaikan:**

- Menambahkan unit test untuk fungsi analisis zona, kehadiran, dan pengerjaan TO.
- Menambahkan integration test untuk proses penyimpanan dan pengambilan data dari database.
- Melakukan pengujian pada proses login, filter, dan pengunduhan hasil analisis.
- Menyusun skenario pengujian berdasarkan kebutuhan pengguna.

## 2. Konfigurasi Koneksi Database Masih Ditulis di Kode Program

**Kondisi saat ini:**

Konfigurasi koneksi database masih ditulis secara langsung (*hardcoded*) pada file `config/database.go`, meliputi host, port, username, password, dan nama database.

**Dampak:**

- Perubahan konfigurasi database mengharuskan pengembang mengubah kode program.
- Pengelolaan konfigurasi menjadi kurang fleksibel ketika aplikasi dipindahkan ke lingkungan lain.
- Penggunaan konfigurasi yang tidak aman, seperti password kosong atau akun dengan hak akses terlalu luas, dapat meningkatkan risiko keamanan.

**Rencana perbaikan:**

- Memindahkan konfigurasi koneksi database ke environment variable.
- Menggunakan file `.env` untuk pengaturan lokal dan menyediakan contoh konfigurasi melalui `.env.example`.
- Menggunakan akun database khusus aplikasi dengan hak akses minimum yang diperlukan.
- Menggunakan password database yang kuat dan tidak menyimpan informasi rahasia di repository.

## 3. Pengaturan Cookie Session Belum Menggunakan HTTPS

**Kondisi saat ini:**

Pengaturan cookie session pada aplikasi menggunakan `HttpOnly: true`, `Secure: false`, dan `SameSite: Lax`.

**Dampak:**

- Cookie session belum dibatasi agar hanya dikirim melalui koneksi HTTPS.
- Jika aplikasi diakses melalui jaringan yang tidak aman, risiko penyadapan informasi sesi dapat meningkat.
- Pengaturan ini belum ideal untuk penerapan aplikasi pada lingkungan produksi yang menggunakan HTTPS.

**Rencana perbaikan:**

- Menerapkan HTTPS pada lingkungan produksi.
- Mengaktifkan atribut `Secure` pada cookie session ketika aplikasi sudah berjalan melalui HTTPS.
- Mengevaluasi pengaturan session dan kebijakan keamanan cookie secara berkala.
- Memastikan pengelolaan secret session menggunakan nilai yang kuat dan tidak dibagikan kepada pihak lain.

## 4. Proses Pembaruan Data Masih Dilakukan Secara Manual

**Kondisi saat ini:**

Pembaruan hasil analisis dilakukan melalui tombol **Proses Analisis** oleh pengguna setelah data pada Google Spreadsheet diperbarui.

**Dampak:**

- Hasil analisis pada database tidak otomatis berubah ketika spreadsheet diperbarui.
- Pengguna harus menjalankan proses analisis kembali agar hasil yang ditampilkan menggunakan data terbaru.
- Jika pengguna lupa menjalankan proses pembaruan, hasil analisis yang ditampilkan dapat berasal dari data sebelumnya.

**Rencana perbaikan:**

- Mengembangkan mekanisme pendeteksian perubahan data spreadsheet.
- Menambahkan proses sinkronisasi otomatis sesuai jadwal yang ditentukan.
- Menyediakan informasi waktu terakhir data berhasil diperbarui.
- Mempertahankan opsi pembaruan manual sebagai alternatif ketika diperlukan.

## 5. Ketergantungan pada Google Sheets API

**Kondisi saat ini:**

Sistem mengambil sumber data peserta melalui Google Sheets API dengan menggunakan kredensial service account.

**Dampak:**

- Proses pembaruan analisis bergantung pada ketersediaan koneksi internet dan layanan Google Sheets API.
- Kesalahan konfigurasi kredensial atau perubahan hak akses spreadsheet dapat menyebabkan proses pengambilan data gagal.
- Perubahan struktur spreadsheet dapat memengaruhi keberhasilan pembacaan dan pemrosesan data.

**Rencana perbaikan:**

- Menambahkan validasi terhadap struktur dan format spreadsheet sebelum data diproses.
- Menyediakan pencatatan error untuk membantu proses pemeriksaan ketika integrasi gagal.
- Mengembangkan mekanisme percobaan ulang (*retry*) ketika terjadi kegagalan koneksi sementara.
- Mengevaluasi kebutuhan mekanisme penyimpanan cadangan data sumber.

## 6. Proses Analisis Belum Bersifat Atomik untuk Seluruh Spreadsheet

**Kondisi saat ini:**

Setiap spreadsheet diproses menggunakan transaksi database tersendiri. Jika pemrosesan salah satu spreadsheet gagal, transaksi untuk spreadsheet tersebut dibatalkan. Namun, hasil pemrosesan spreadsheet sebelumnya yang sudah berhasil disimpan tidak otomatis dibatalkan.

**Dampak:**

- Ketika pemrosesan beberapa spreadsheet mengalami kegagalan di tengah proses, sebagian hasil analisis dapat sudah tersimpan sedangkan hasil lainnya belum diperbarui.
- Pengguna perlu menjalankan kembali proses analisis untuk memastikan seluruh data berhasil diperbarui.
- Sistem belum memiliki mekanisme pemulihan proses secara keseluruhan untuk seluruh spreadsheet.

**Rencana perbaikan:**

- Menambahkan pencatatan status pemrosesan setiap spreadsheet.
- Menampilkan informasi spreadsheet yang berhasil dan gagal diproses.
- Mengembangkan mekanisme pemrosesan ulang untuk spreadsheet yang gagal.
- Mengevaluasi kebutuhan mekanisme sinkronisasi yang lebih terkontrol agar konsistensi data tetap terjaga.

## 7. Pengelolaan Hak Akses Masih Terbatas

**Kondisi saat ini:**

Sistem saat ini berfokus pada penggunaan oleh Head of UKOM. Mekanisme autentikasi sudah diterapkan untuk membatasi akses ke halaman dan fitur analisis, tetapi pengelolaan hak akses berdasarkan beberapa tingkatan peran pengguna masih dapat dikembangkan.

**Dampak:**

- Sistem belum menyediakan pengaturan hak akses yang fleksibel berdasarkan jabatan atau peran pengguna.
- Jika kebutuhan pengguna bertambah, pengaturan akses perlu dikembangkan kembali.
- Pengelolaan akun dan kewenangan pengguna belum menjadi sistem manajemen peran yang lengkap.

**Rencana perbaikan:**

- Mengembangkan pengelolaan peran pengguna (*role-based access control*).
- Menentukan hak akses berdasarkan kebutuhan masing-masing peran.
- Menambahkan fitur pengelolaan akun, seperti menambah, mengubah, dan menonaktifkan akun pengguna.
- Menerapkan pemeriksaan hak akses pada setiap fitur yang memerlukan pembatasan.


## 8. Relasi Data Absensi Belum Membatasi Satu Data per Peserta dalam Satu Analisis

**Kondisi saat ini:**

Pada tabel `absensi`, relasi antara peserta dan data absensi belum sepenuhnya membatasi jumlah data absensi yang dapat dimiliki oleh satu peserta dalam satu analisis.

Secara konseptual, setiap peserta seharusnya hanya memiliki satu data absensi untuk setiap analisis. Namun, struktur database saat ini masih memungkinkan satu peserta memiliki lebih dari satu data absensi pada analisis yang sama karena belum terdapat constraint `UNIQUE` pada kombinasi kolom `id_analisis` dan `id_peserta`.

**Dampak:**

- Database memungkinkan terjadinya duplikasi data absensi untuk peserta yang sama dalam satu analisis.
- Data absensi berpotensi menjadi tidak konsisten apabila terdapat lebih dari satu catatan untuk peserta yang sama.
- Hasil pengambilan data analisis dapat menampilkan data peserta secara berulang jika terdapat duplikasi.

**Rencana perbaikan:**

- Menambahkan constraint `UNIQUE` pada kombinasi kolom `id_analisis` dan `id_peserta` di tabel `absensi`.
- Memastikan setiap peserta hanya memiliki satu catatan absensi dalam satu analisis.
- Memeriksa dan membersihkan data duplikat sebelum menerapkan constraint tersebut.
- Menyesuaikan proses penyimpanan data agar tidak menghasilkan catatan absensi ganda.

## 9. Ringkasan Keterbatasan dan Rencana Perbaikan

| No. | Keterbatasan | Dampak Utama | Rencana Perbaikan |
|---|---|---|---|
| 1 | Pengujian otomatis belum memadai | Kesalahan fungsi berpotensi tidak terdeteksi | Menambahkan unit test dan integration test |
| 2 | Koneksi database masih hardcoded | Konfigurasi kurang fleksibel dan berisiko | Menggunakan environment variable |
| 3 | Cookie session belum menggunakan HTTPS | Keamanan sesi belum optimal untuk produksi | Menerapkan HTTPS dan cookie Secure |
| 4 | Pembaruan data masih manual | Hasil analisis dapat tertinggal dari spreadsheet | Mengembangkan sinkronisasi otomatis |
| 5 | Bergantung pada Google Sheets API | Proses dapat terganggu jika layanan atau koneksi bermasalah | Validasi, retry, dan pencatatan error |
| 6 | Transaksi berlaku per spreadsheet | Sebagian data dapat tersimpan ketika spreadsheet lain gagal diproses | Menambahkan status dan pemrosesan ulang |
| 7 | Pengelolaan hak akses terbatas | Pengaturan akses belum fleksibel | Mengembangkan role-based access control |
| 8 | Relasi data absensi belum membatasi satu data per peserta dalam satu analisis | Database masih memungkinkan satu peserta memiliki lebih dari satu data absensi pada analisis yang sama | Menambahkan constraint `UNIQUE` pada kombinasi kolom `id_analisis` dan `id_peserta` serta menyesuaikan proses penyimpanan data |

## 10. Penutup

Keterbatasan yang dijelaskan pada halaman ini menjadi bahan evaluasi untuk pengembangan Sistem Analisis UKOM selanjutnya. Rencana perbaikan dapat dilakukan secara bertahap dengan mempertimbangkan kebutuhan pengguna, keamanan data, konsistensi hasil analisis, serta kemudahan pemeliharaan aplikasi.
