# **Format Spreadsheet**

Sistem Analisis UKOM menggunakan Google Spreadsheet sebagai sumber data peserta bimbingan belajar UKOM.

Data pada spreadsheet akan diambil melalui Google Sheets API, kemudian diproses oleh sistem untuk menghasilkan analisis zona, kehadiran, dan pengerjaan TO.

Agar proses pengambilan dan analisis data berjalan dengan benar, spreadsheet harus mengikuti format tertentu, terutama pada bagian:

1. Judul laporan.
2. Header atau nama kolom.
3. Data peserta.
4. Kolom nilai TO.
5. Kolom kehadiran.

## 1. Format Judul Laporan

Judul laporan digunakan oleh sistem untuk memperoleh metadata berupa periode, tahun, dan institusi.

Sistem membaca judul laporan dari area `A1:Y3` pada spreadsheet.

### 1.1 Format Judul

Judul laporan harus memuat dua informasi utama:

- Periode dan tahun.
- Nama institusi yang berada setelah kata `KERJASAMA` dan sebelum kata `DAN`.

Format judul yang digunakan:

```text
LAPORAN PERIODE [PERIODE] [TAHUN] KERJASAMA [NAMA INSTITUSI] DAN APPSKEP
```

Contoh judul:

```text
LAPORAN PERIODE 2 2026 KERJASAMA INSTITUSI ABC DAN APPSKEP
```

Berdasarkan judul tersebut, sistem memperoleh metadata:

| Metadata | Hasil |
|---|---|
| Periode | 2 |
| Tahun | 2026 |
| Institusi | INSTITUSI ABC |

### 1.2 Aturan Pembacaan Judul

Sistem menggunakan pola berikut untuk membaca periode dan tahun:

```text
PERIODE\s+(\d+)\s+(\d{4})
```

Artinya:

- Kata `PERIODE` harus ditemukan.
- Setelahnya terdapat angka periode.
- Setelah angka periode terdapat tahun dengan empat digit.
- Urutan periode harus mendahului tahun.

Untuk mengambil nama institusi, sistem membaca teks setelah `KERJASAMA` hingga sebelum `DAN`.

### 1.3 Contoh Judul Benar dan Salah

| Contoh Judul | Hasil | Keterangan |
|---|---|---|
| `LAPORAN PERIODE 2 2026 KERJASAMA INSTITUSI ABC DAN APPSKEP` | Benar | Memuat periode, tahun, dan institusi. |
| `PERIODE 1 2026 KERJASAMA INSTITUSI XYZ DAN APPSKEP` | Benar | Pola metadata terpenuhi. |
| `LAPORAN PERIODE 2 KERJASAMA INSTITUSI ABC DAN APPSKEP` | Salah | Tahun tidak ditemukan. |
| `LAPORAN 2 2026 KERJASAMA INSTITUSI ABC DAN APPSKEP` | Salah | Kata `PERIODE` tidak ditemukan. |
| `LAPORAN PERIODE 2026 2 KERJASAMA INSTITUSI ABC DAN APPSKEP` | Salah | Urutan periode dan tahun tidak sesuai. |
| `LAPORAN PERIODE 2 2026 INSTITUSI ABC` | Salah | Pola `KERJASAMA` dan `DAN` tidak ditemukan. |

**Catatan:** Sistem tidak hanya membutuhkan judul yang terlihat rapi, tetapi juga pola teks yang sesuai dengan proses pembacaan metadata. Judul yang tidak memenuhi pola dapat menyebabkan proses analisis gagal.

## 2. Header atau Kolom Wajib

Header merupakan nama kolom yang digunakan sistem untuk mengenali data peserta dan menentukan informasi yang akan dianalisis.

Sistem mencari baris header pada data spreadsheet yang dibaca dari rentang `A:ZZ`.

Terdapat lima header wajib yang harus tersedia.

### 2.1 Daftar Header Wajib

| No. | Nama Header | Fungsi |
|---:|---|---|
| 1 | `NAMA LENGKAP` | Menyimpan nama peserta. |
| 2 | `ASAL INSTITUSI` | Menyimpan asal institusi peserta. |
| 3 | `BATCH` | Menentukan batch bimbingan belajar peserta. |
| 4 | `KEHADIRAN (%)` | Menyimpan persentase kehadiran peserta. |
| 5 | `RATA - RATA` | Menyimpan nilai rata-rata TO peserta. |

Kelima header tersebut wajib tersedia agar sistem dapat mengenali struktur data peserta.

### 2.2 Aturan Pembacaan Header

Sistem melakukan normalisasi nama header dengan:

1. Menghapus spasi di awal dan akhir teks menggunakan `TrimSpace`.
2. Mengubah teks menjadi huruf kapital menggunakan `ToUpper`.

Dengan demikian, perbedaan penggunaan huruf besar dan kecil serta spasi di bagian awal atau akhir tidak menjadi masalah.

Contohnya:

| Header Spreadsheet | Hasil Pembacaan |
|---|---|
| `NAMA LENGKAP` | Dikenali |
| `nama lengkap` | Dikenali |
| ` Nama Lengkap ` | Dikenali |
| `RATA - RATA` | Dikenali |
| `RATA-RATA` | Tidak dikenali sebagai header wajib |

Nama header tetap harus sesuai setelah proses normalisasi. Perubahan susunan kata atau tanda baca dapat menyebabkan header tidak dikenali.

### 2.3 Contoh Header yang Benar

| NAMA LENGKAP | ASAL INSTITUSI | BATCH | KEHADIRAN (%) | RATA - RATA |
|---|---|---|---:|---:|
| Andi Pratama | INSTITUSI ABC | Batch 1 | 85% | 56 |
| Siti Rahma | INSTITUSI ABC | Batch 1 | 75% | 52 |
| Budi Santoso | INSTITUSI ABC | Batch 2 | 90% | 60 |

### 2.4 Contoh Header yang Salah

| NAMA PESERTA | ASAL INSTITUSI | BATCH | ABSENSI | RATA-RATA |
|---|---|---|---:|---:|
| Andi Pratama | INSTITUSI ABC | Batch 1 | 85% | 56 |

Contoh tersebut tidak sesuai karena beberapa nama header wajib telah diubah:

- `NAMA LENGKAP` menjadi `NAMA PESERTA`.
- `KEHADIRAN (%)` menjadi `ABSENSI`.
- `RATA - RATA` menjadi `RATA-RATA`.

Sistem tidak dapat menganggap nama-nama tersebut sebagai pengganti header wajib.

## 3. Format Kolom TO

Kolom TO digunakan untuk menghitung jumlah TO yang telah dikerjakan dan total TO aktif pada setiap batch.

Karena jumlah TO dapat berbeda pada setiap batch, sistem tidak menggunakan jumlah kolom TO yang tetap. Sistem mengenali kolom berdasarkan pola nama header dan memeriksa keberadaan nilainya pada batch terkait.

### 3.1 Nama Kolom yang Dikenali

Sistem mengenali kolom berikut:

| No. | Pola Header | Contoh |
|---:|---|---|
| 1 | `SCORE PRE-TEST` | `SCORE PRE-TEST` |
| 2 | Awalan `POST TEST ` | `POST TEST 1`, `POST TEST 2` |
| 3 | Awalan `MT ` | `MT 1`, `MT 2`, `MT 3` |
| 4 | Awalan `SCORE TO` | `SCORE TO 25 MEI`, `SCORE TO 8 JULI` |
| 5 | Awalan `TO INTENSIF` | `TO INTENSIF 1`, `TO INTENSIF 2` |
| 6 | `FINAL PREPARATION` | `FINAL PREPARATION` |

Pengenalan nama kolom dilakukan setelah normalisasi spasi dan huruf besar/kecil.

### 3.2 Cara Sistem Mengenali TO Aktif

Sistem tidak langsung menganggap semua kolom dengan pola TO sebagai TO aktif.

Proses identifikasi dilakukan melalui beberapa tahapan:

1. Sistem membaca nama header setiap kolom.
2. Sistem memeriksa apakah nama header sesuai dengan pola TO yang dikenali.
3. Sistem memeriksa data peserta pada batch yang sedang dianalisis.
4. Kolom yang memiliki nilai untuk peserta pada batch tersebut dianggap sebagai kolom TO aktif.
5. Kolom yang tidak memiliki nilai pada batch tersebut tidak dihitung sebagai TO aktif.

Dengan mekanisme ini, total TO aktif dapat berbeda antara satu batch dengan batch lainnya.

### 3.3 Contoh Format Kolom TO yang Benar

| NAMA LENGKAP | BATCH | SCORE PRE-TEST | MT 1 | MT 2 | SCORE TO 25 MEI | POST TEST 1 | FINAL PREPARATION |
|---|---|---:|---:|---:|---:|---:|---:|
| Andi Pratama | Batch 1 | 50 | 55 | 60 | 58 | 62 | 65 |
| Siti Rahma | Batch 1 | 48 | 52 |  | 55 |  | 60 |
| Budi Santoso | Batch 2 | 55 | 60 |  |  | 65 | 70 |

Pada contoh tersebut, sistem memeriksa keberadaan nilai berdasarkan masing-masing batch.

Misalnya, kolom `MT 2` memiliki nilai pada Batch 1, tetapi tidak memiliki nilai pada Batch 2. Oleh karena itu, kolom tersebut dapat menjadi TO aktif untuk Batch 1, tetapi tidak untuk Batch 2.

### 3.4 Contoh Nama Kolom TO yang Salah

| Nama Header | Keterangan |
|---|---|
| `PRETEST` | Tidak sesuai dengan nama `SCORE PRE-TEST`. |
| `POSTTEST 1` | Tidak sesuai dengan awalan `POST TEST `. |
| `MT1` | Tidak sesuai dengan awalan `MT `. |
| `NILAI TO 1` | Tidak sesuai dengan awalan `SCORE TO`. |
| `INTENSIF 1` | Tidak sesuai dengan awalan `TO INTENSIF`. |
| `FINAL PREP` | Tidak sesuai dengan nama `FINAL PREPARATION`. |

Penggunaan nama kolom yang tidak sesuai dengan pola pengenalan dapat menyebabkan kolom tersebut tidak dihitung sebagai TO aktif.

## 4. Format Kolom Kehadiran

Kolom kehadiran digunakan untuk mengetahui persentase kehadiran setiap peserta.

Sistem mengenali kolom kehadiran menggunakan header wajib:

```text
KEHADIRAN (%)
```

Nilai pada kolom tersebut digunakan dalam proses analisis absensi.

### 4.1 Format Nilai Kehadiran

Nilai kehadiran dapat ditulis dalam bentuk angka maupun persentase.

Contoh:

| NAMA LENGKAP | KEHADIRAN (%) |
|---|---:|
| Andi Pratama | 85 |
| Siti Rahma | 75% |
| Budi Santoso | 39,5% |
| Dewi Anggraini | 40 |

Sistem memiliki fungsi pengolahan angka yang dapat menangani:

- Angka desimal.
- Pemisah desimal berupa koma.
- Simbol persen (`%`).
- Nilai kosong.
- Nilai hasil formula yang tidak dapat dikonversi menjadi angka.

Nilai kosong atau nilai yang tidak dapat dikonversi akan diperlakukan sebagai nilai yang tidak tersedia oleh fungsi pembacaan angka.

**Catatan:** Nilai kehadiran harus menggunakan angka persentase, bukan teks keterangan seperti `Hadir`, `Tidak Hadir`, atau `Baik`.

## 5. Contoh Struktur Spreadsheet yang Benar

Berikut merupakan contoh struktur spreadsheet yang mengikuti ketentuan sistem.

### 5.1 Judul Laporan

```text
LAPORAN PERIODE 2 2026 KERJASAMA INSTITUSI ABC DAN APPSKEP
```

### 5.2 Tabel Data Peserta

| NAMA LENGKAP | ASAL INSTITUSI | BATCH | SCORE PRE-TEST | MT 1 | MT 2 | SCORE TO 25 MEI | POST TEST 1 | FINAL PREPARATION | KEHADIRAN (%) | RATA - RATA |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Andi Pratama | INSTITUSI ABC | Batch 1 | 50 | 55 | 60 | 58 | 62 | 65 | 85 | 56 |
| Siti Rahma | INSTITUSI ABC | Batch 1 | 45 |  | 50 |  |  | 55 | 35 | 48 |
| Budi Santoso | INSTITUSI ABC | Batch 1 | 55 | 60 | 58 |  | 62 |  | 75 | 53 |
| Dewi Anggraini | INSTITUSI ABC | Batch 2 | 58 | 62 |  | 65 | 68 | 70 | 90 | 60 |

### 5.3 Keterangan

Contoh tersebut memenuhi ketentuan karena:

1. Judul memuat periode, tahun, dan institusi sesuai pola metadata.
2. Lima header wajib tersedia.
3. Nama kolom TO mengikuti pola yang dikenali sistem.
4. Kolom kehadiran menggunakan header `KEHADIRAN (%)`.
5. Data peserta memiliki identitas batch.
6. Beberapa kolom TO kosong karena jumlah TO aktif dapat berbeda antarbatch.

## 6. Contoh Struktur Spreadsheet yang Salah

Berikut merupakan contoh struktur yang tidak sesuai dengan ketentuan sistem.

### 6.1 Judul Laporan Tidak Sesuai

```text
LAPORAN UKOM INSTITUSI ABC TAHUN 2026
```

**Permasalahan:** Judul tidak memuat pola `PERIODE [angka] [tahun]` dan tidak memiliki pemisah metadata institusi menggunakan `KERJASAMA` dan `DAN`.

### 6.2 Header Wajib Tidak Sesuai

| NAMA PESERTA | ASAL INSTITUSI | BATCH | ABSENSI | RATA-RATA |
|---|---|---|---:|---:|
| Andi Pratama | INSTITUSI ABC | Batch 1 | 85 | 56 |

**Permasalahan:** Nama beberapa header tidak sesuai dengan header wajib yang dicari sistem.

### 6.3 Nama Kolom TO Tidak Sesuai

| NAMA LENGKAP | BATCH | PRETEST | MT1 | POSTTEST 1 |
|---|---|---:|---:|---:|
| Andi Pratama | Batch 1 | 50 | 55 | 60 |

**Permasalahan:** Nama kolom TO tidak mengikuti pola pengenalan yang digunakan sistem.

### 6.4 Format Nilai Tidak Sesuai

| NAMA LENGKAP | KEHADIRAN (%) | RATA - RATA |
|---|---|---|
| Andi Pratama | Delapan Puluh | Lima Puluh Enam |

**Permasalahan:** Nilai kehadiran dan rata-rata tidak menggunakan format angka sehingga tidak dapat diproses sebagai nilai numerik.

## 7. Catatan Sebelum Spreadsheet Diproses

Sebelum data diproses melalui Sistem Analisis UKOM, pastikan spreadsheet memenuhi ketentuan berikut:

-  Judul laporan memuat periode dan tahun.
-  Judul laporan memuat `KERJASAMA` dan `DAN` untuk identifikasi institusi.
-  Header `NAMA LENGKAP` tersedia.
-  Header `ASAL INSTITUSI` tersedia.
-  Header `BATCH` tersedia.
-  Header `KEHADIRAN (%)` tersedia.
-  Header `RATA - RATA` tersedia.
-  Nama kolom TO mengikuti pola yang dikenali sistem.
-  Nilai kehadiran dan rata-rata menggunakan format angka.
-  Data peserta memiliki batch yang sesuai.