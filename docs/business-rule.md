# **Aturan Bisnis**

Aturan bisnis merupakan ketentuan yang digunakan sistem untuk mengolah data peserta bimbingan belajar UKOM menjadi informasi hasil analisis.

Sistem Analisis UKOM menerapkan tiga jenis analisis utama:

1. Analisis zona peserta berdasarkan nilai rata-rata TO.
2. Analisis kehadiran peserta berdasarkan persentase kehadiran.
3. Analisis pengerjaan TO berdasarkan jumlah TO yang telah dikerjakan.

Aturan tersebut diterapkan pada data yang diperoleh dari Google Spreadsheet dan hasilnya disimpan ke dalam database.

## 1. Analisis Zona Peserta

Analisis zona peserta digunakan untuk mengelompokkan peserta berdasarkan nilai rata-rata TO.

Terdapat tiga kategori zona, yaitu merah, kuning, dan hijau.

### 1.1 Ketentuan Zona

| Kategori | Rentang Nilai | Keterangan |
|---|---:|---|
| Merah | ≤ 48 | Peserta dengan nilai rata-rata TO 48 atau lebih rendah. |
| Kuning | > 48 dan < 55 | Peserta dengan nilai rata-rata TO di atas 48 tetapi di bawah 55. |
| Hijau | ≥ 55 | Peserta dengan nilai rata-rata TO 55 atau lebih tinggi. |

### 1.2 Contoh Perhitungan

Misalnya terdapat lima peserta dengan nilai rata-rata TO sebagai berikut:

| Peserta | Rata-rata TO | Kategori |
|---|---:|---|
| Peserta A | 45 | Merah |
| Peserta B | 48 | Merah |
| Peserta C | 50 | Kuning |
| Peserta D | 54 | Kuning |
| Peserta E | 60 | Hijau |

Berdasarkan data tersebut, diperoleh hasil:

- Zona merah: 2 peserta.
- Zona kuning: 2 peserta.
- Zona hijau: 1 peserta.
- Total peserta: 5 peserta.

### 1.3 Pengujian Nilai Batas

Untuk memastikan tidak terjadi kesalahan pengelompokan pada nilai batas, berikut contoh pengujiannya:

| Nilai | Hasil |
|---:|---|
| 48 | Merah |
| 48,01 | Kuning |
| 54,99 | Kuning |
| 55 | Hijau |

Dengan demikian, nilai 48 termasuk kategori merah, sedangkan nilai 55 sudah termasuk kategori hijau.

## 2. Analisis Kehadiran Peserta

Analisis kehadiran peserta digunakan untuk mengidentifikasi peserta yang memiliki persentase kehadiran kurang dari 40%.

### 2.1 Ketentuan Kehadiran

| Kondisi | Hasil |
|---|---|
| Kehadiran < 40% | Peserta dimasukkan ke hasil analisis absensi. |
| Kehadiran ≥ 40% | Peserta tidak dimasukkan ke hasil analisis absensi. |

Peserta yang memenuhi kondisi tersebut akan ditampilkan sebagai peserta dengan persentase kehadiran rendah.

### 2.2 Contoh Perhitungan

Misalnya terdapat lima peserta dengan persentase kehadiran berikut:

| Peserta | Persentase Kehadiran | Hasil |
|---|---:|---|
| Peserta A | 25% | Ditampilkan |
| Peserta B | 35% | Ditampilkan |
| Peserta C | 39% | Ditampilkan |
| Peserta D | 40% | Tidak ditampilkan |
| Peserta E | 75% | Tidak ditampilkan |

Berdasarkan data tersebut:

- Peserta yang masuk hasil analisis: 3 orang.
- Peserta yang tidak masuk hasil analisis: 2 orang.

### 2.3 Ketentuan Nilai Batas

Batas 40% menggunakan operator kurang dari (`<`), bukan kurang dari atau sama dengan (`≤`).

Artinya, peserta dengan persentase kehadiran tepat 40% tidak termasuk dalam hasil analisis absensi.

## 3. Analisis Pengerjaan TO

Analisis pengerjaan TO digunakan untuk mengidentifikasi peserta yang mengerjakan kurang dari 50% dari total TO aktif pada batch yang dipilih.

Perhitungan dilakukan berdasarkan jumlah TO yang telah dikerjakan dan total TO aktif.

### 3.1 Identifikasi TO Aktif

Sistem mengidentifikasi kolom TO berdasarkan nama header spreadsheet.

Jenis kolom yang dikenali meliputi:

- `SCORE PRE-TEST`
- Kolom dengan awalan `POST TEST `
- Kolom dengan awalan `MT `
- Kolom dengan awalan `SCORE TO`
- Kolom dengan awalan `TO INTENSIF`
- `FINAL PREPARATION`

Kolom tersebut diperiksa berdasarkan data batch. Kolom yang memiliki nilai untuk batch yang sedang dianalisis akan dihitung sebagai TO aktif.

Dengan demikian, total TO aktif dapat berbeda antara satu batch dengan batch lainnya.

### 3.2 Rumus Perhitungan

Persentase pengerjaan TO dihitung menggunakan rumus:

\[
\text{Persentase Pengerjaan TO}
=
\frac{\text{Jumlah TO Dikerjakan}}{\text{Total TO Aktif}}
\times 100\%
\]

Peserta dimasukkan ke dalam hasil analisis pengerjaan TO apabila:

\[
\text{Jumlah TO Dikerjakan}
<
\frac{\text{Total TO Aktif}}{2}
\]

Kondisi tersebut berarti persentase pengerjaan TO harus kurang dari 50%.

### 3.3 Contoh Perhitungan

Misalnya terdapat lima peserta dengan total TO aktif sebanyak 6 TO.

| Peserta | TO Dikerjakan | Total TO | Persentase | Hasil |
|---|---:|---:|---:|---|
| Peserta A | 1 | 6 | 16,67% | Ditampilkan |
| Peserta B | 2 | 6 | 33,33% | Ditampilkan |
| Peserta C | 2 | 6 | 33,33% | Ditampilkan |
| Peserta D | 3 | 6 | 50% | Tidak ditampilkan |
| Peserta E | 5 | 6 | 83,33% | Tidak ditampilkan |

Berdasarkan data tersebut:

- Peserta yang masuk hasil analisis: 3 orang.
- Peserta yang tidak masuk hasil analisis: 2 orang.

### 3.4 Contoh Perhitungan dengan Total TO Berbeda pada Setiap Batch

Jumlah TO aktif dapat berbeda pada setiap batch karena setiap batch memiliki jumlah dan jenis TO yang berbeda. Oleh karena itu, perhitungan persentase pengerjaan TO dilakukan berdasarkan total TO aktif pada masing-masing batch.

Contoh berikut menunjukkan dua batch dengan persentase pengerjaan TO yang sama, tetapi jumlah TO aktif dan jumlah TO yang dikerjakan berbeda.

| Batch | TO Dikerjakan | Total TO Aktif | Persentase | Hasil |
|---|---:|---:|---:|---|
| Batch A | 4 | 10 | 40% | Ditampilkan |
| Batch B | 6 | 15 | 40% | Ditampilkan |
| Batch C | 5 | 10 | 50% | Tidak ditampilkan |
| Batch D | 9 | 15 | 60% | Tidak ditampilkan |

Berdasarkan tabel tersebut:

- Batch A mengerjakan 4 dari 10 TO aktif, sehingga persentase pengerjaannya adalah 40%.
- Batch B mengerjakan 6 dari 15 TO aktif, sehingga persentase pengerjaannya juga 40%.
- Meskipun jumlah TO yang dikerjakan dan total TO aktif berbeda, kedua batch memiliki persentase pengerjaan yang sama.
- Batch C dan Batch D tidak ditampilkan karena persentase pengerjaannya tidak kurang dari 50%.

Dengan demikian, sistem menghitung persentase pengerjaan berdasarkan total TO aktif pada masing-masing batch, bukan menggunakan jumlah TO yang sama untuk seluruh batch.

Peserta hanya dimasukkan ke dalam hasil analisis apabila persentase pengerjaan TO kurang dari 50%.

## 4. Ringkasan Aturan Bisnis

| Jenis Analisis | Parameter | Ketentuan |
|---|---|---|
| Zona Merah | Rata-rata TO | ≤ 48 |
| Zona Kuning | Rata-rata TO | > 48 dan < 55 |
| Zona Hijau | Rata-rata TO | ≥ 55 |
| Kehadiran | Persentase kehadiran | < 40% |
| Pengerjaan TO | Persentase pengerjaan TO | < 50% |


## 5. Sumber dan Dasar Penetapan Aturan Bisnis

Aturan bisnis yang diterapkan dalam Sistem Analisis UKOM mengacu pada ketentuan internal yang telah berlaku di lingkungan UKOM. Ketentuan tersebut digunakan sebagai dasar dalam menentukan kriteria pengelompokan zona, analisis kehadiran, dan analisis pengerjaan Try Out (TO).

Berdasarkan informasi yang diperoleh dari Kak Radha selaku Head of UKOM, ketentuan tersebut merupakan aturan yang telah ditetapkan dan digunakan dalam pelaksanaan analisis UKOM. Informasi ini menjadi acuan dalam menerapkan aturan bisnis ke dalam sistem.

### Rincian Ketentuan

| Jenis Analisis | Ketentuan |
|---|---|
| Zona Merah | Nilai rata-rata TO ≤ 48 |
| Zona Kuning | Nilai rata-rata TO > 48 dan < 55 |
| Zona Hijau | Nilai rata-rata TO ≥ 55 |
| Analisis Kehadiran | Persentase kehadiran < 40% |
| Analisis Pengerjaan TO | Pengerjaan TO < 50% dari total TO aktif |

**Sumber informasi:** Ketentuan internal UKOM, berdasarkan konfirmasi dari Kak Radha selaku Head of UKOM.

**Penerapan:** Seluruh ketentuan tersebut digunakan sebagai dasar perhitungan dan pengelompokan hasil analisis peserta. Hasil analisis selanjutnya digunakan sebagai bahan penyusunan dan lampiran laporan UKOM.