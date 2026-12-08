# **Model Data**

Halaman ini menjelaskan struktur basis data yang digunakan dalam Sistem Analisis UKOM, meliputi tabel, relasi antartabel, struktur kolom, serta fungsi masing-masing tabel.

Sistem menggunakan **MySQL** sebagai sistem manajemen basis data dengan nama database `db-sistem-analisis-ukom`.

## 1. Struktur Basis Data

Basis data Sistem Analisis UKOM terdiri dari enam tabel, yaitu:

| No. | Nama Tabel | Fungsi |
|---|---|---|
| 1 | `users` | Menyimpan informasi akun pengguna untuk proses autentikasi. |
| 2 | `analisis` | Menyimpan identitas analisis berdasarkan periode, tahun, institusi, dan batch. |
| 3 | `peserta` | Menyimpan data peserta yang termasuk dalam suatu analisis. |
| 4 | `pengerjaan-to` | Menyimpan informasi jumlah pengerjaan dan TO yang belum dikerjakan oleh peserta. |
| 5 | `zona` | Menyimpan rekapitulasi jumlah peserta berdasarkan kategori zona. |
| 6 | `absensi` | Menyimpan informasi persentase kehadiran peserta dan status kehadiran di bawah 40%. |

## 2. Entity Relationship Diagram (ERD)

ERD berikut menggambarkan hubungan antara tabel-tabel dalam basis data Sistem Analisis UKOM.

```mermaid
erDiagram
    USERS {
        INT id PK
        VARCHAR username
        VARCHAR password
        TIMESTAMP created_at
    }

    ANALISIS {
        INT id_analisis PK
        INT periode
        YEAR tahun
        VARCHAR institusi
        VARCHAR batch
    }

    PESERTA {
        INT id_peserta PK
        INT id_analisis FK
        VARCHAR nama_peserta
        VARCHAR batch
        DECIMAL persentase_kehadiran
        DECIMAL rata_rata_to
    }

    PENGERJAAN_TO {
        INT id_to PK
        INT id_analisis FK
        INT id_peserta FK
        INT total_pengerjaan_to
        INT total_belum_pengerjaan_to
        INT total_to
    }

    ZONA {
        INT id_zona PK
        INT id_analisis FK
        INT jumlah_merah
        INT jumlah_kuning
        INT jumlah_hijau
        INT total_peserta
    }

    ABSENSI {
        INT id_absensi PK
        INT id_analisis FK
        INT id_peserta FK
        DECIMAL persentase_kehadiran
        BOOLEAN kehadiran_kurang_dari_40
    }

    ANALISIS ||--o{ PESERTA : memiliki
    ANALISIS ||--o{ PENGERJAAN_TO : memiliki
    ANALISIS ||--o| ZONA : memiliki
    ANALISIS ||--o{ ABSENSI : memiliki
    PESERTA ||--o{ PENGERJAAN_TO : memiliki
    PESERTA ||--o{ ABSENSI : memiliki
```

### Penjelasan Relasi

- **Analisis – Peserta:** Satu data analisis dapat memiliki banyak data peserta. Setiap peserta terhubung dengan satu data analisis.
- **Analisis – Pengerjaan TO:** Satu data analisis dapat memiliki banyak catatan pengerjaan TO.
- **Analisis – Zona:** Satu data analisis memiliki maksimal satu rekapitulasi zona karena kolom `id_analisis` pada tabel `zona` memiliki constraint `UNIQUE`.
- **Analisis – Absensi:** Satu data analisis dapat memiliki banyak catatan absensi.
- **Peserta – Pengerjaan TO:** Satu peserta dapat memiliki banyak catatan pengerjaan TO.
- **Peserta – Absensi:** Satu peserta dapat memiliki banyak catatan absensi.

Tabel `users` tidak memiliki relasi foreign key dengan tabel lainnya.

## 3. Struktur Tabel

Berikut merupakan query SQL untuk membuat seluruh tabel basis data.

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE analisis (
    id_analisis INT AUTO_INCREMENT PRIMARY KEY,
    periode INT NOT NULL,
    tahun YEAR NOT NULL,
    institusi VARCHAR(150) NOT NULL,
    batch VARCHAR(50) NOT NULL,

    UNIQUE KEY unique_analisis (
        periode,
        tahun,
        institusi,
        batch
    )
);

CREATE TABLE peserta (
    id_peserta INT AUTO_INCREMENT PRIMARY KEY,
    id_analisis INT NOT NULL,
    nama_peserta VARCHAR(150) NOT NULL,
    batch VARCHAR(50) NOT NULL,
    persentase_kehadiran DECIMAL(5,2),
    rata_rata_to DECIMAL(5,2),

    CONSTRAINT fk_peserta_analisis
        FOREIGN KEY (id_analisis)
        REFERENCES analisis(id_analisis)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

CREATE TABLE `pengerjaan-to` (
    id_to INT AUTO_INCREMENT PRIMARY KEY,
    id_analisis INT NOT NULL,
    id_peserta INT NOT NULL,
    total_pengerjaan_to INT NOT NULL DEFAULT 0,
    total_belum_pengerjaan_to INT NOT NULL DEFAULT 0,
    total_to INT NOT NULL DEFAULT 0,

    CONSTRAINT fk_to_analisis
        FOREIGN KEY (id_analisis)
        REFERENCES analisis(id_analisis)
        ON DELETE CASCADE
        ON UPDATE CASCADE,

    CONSTRAINT fk_to_peserta
        FOREIGN KEY (id_peserta)
        REFERENCES peserta(id_peserta)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

CREATE TABLE zona (
    id_zona INT AUTO_INCREMENT PRIMARY KEY,
    id_analisis INT NOT NULL UNIQUE,
    jumlah_merah INT NOT NULL DEFAULT 0,
    jumlah_kuning INT NOT NULL DEFAULT 0,
    jumlah_hijau INT NOT NULL DEFAULT 0,
    total_peserta INT NOT NULL DEFAULT 0,

    CONSTRAINT fk_zona_analisis
        FOREIGN KEY (id_analisis)
        REFERENCES analisis(id_analisis)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

CREATE TABLE absensi (
    id_absensi INT AUTO_INCREMENT PRIMARY KEY,
    id_analisis INT NOT NULL,
    id_peserta INT NOT NULL,
    persentase_kehadiran DECIMAL(5,2),
    kehadiran_kurang_dari_40 BOOLEAN NOT NULL DEFAULT FALSE,

    CONSTRAINT fk_absensi_analisis
        FOREIGN KEY (id_analisis)
        REFERENCES analisis(id_analisis)
        ON DELETE CASCADE
        ON UPDATE CASCADE,

    CONSTRAINT fk_absensi_peserta
        FOREIGN KEY (id_peserta)
        REFERENCES peserta(id_peserta)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

## 4. Penjelasan Kolom Setiap Tabel

### 4.1 Tabel `users`

Tabel `users` digunakan untuk menyimpan informasi akun pengguna yang digunakan saat melakukan login ke dalam sistem.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id` | INT | Primary key dan identitas unik pengguna. Nilai bertambah otomatis. |
| `username` | VARCHAR(50) | Nama pengguna untuk login. Bersifat unik dan wajib diisi. |
| `password` | VARCHAR(255) | Menyimpan password dalam bentuk hash. |
| `created_at` | TIMESTAMP | Waktu pembuatan akun. Secara default menggunakan waktu saat data dibuat. |

### 4.2 Tabel `analisis`

Tabel `analisis` digunakan untuk menyimpan identitas setiap proses analisis berdasarkan periode, tahun, institusi, dan batch.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id_analisis` | INT | Primary key dan identitas unik data analisis. Nilai bertambah otomatis. |
| `periode` | INT | Menyimpan nomor periode analisis. |
| `tahun` | YEAR | Menyimpan tahun pelaksanaan analisis. |
| `institusi` | VARCHAR(150) | Menyimpan nama institusi yang terkait dengan data analisis. |
| `batch` | VARCHAR(50) | Menyimpan identitas batch bimbingan belajar. |

**Constraint:** Kombinasi `periode`, `tahun`, `institusi`, dan `batch` memiliki nilai unik. Dengan demikian, kombinasi tersebut tidak dapat disimpan lebih dari satu kali.

### 4.3 Tabel `peserta`

Tabel `peserta` digunakan untuk menyimpan data peserta yang menjadi bagian dari suatu analisis.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id_peserta` | INT | Primary key dan identitas unik peserta. Nilai bertambah otomatis. |
| `id_analisis` | INT | Foreign key yang menghubungkan peserta dengan data pada tabel `analisis`. |
| `nama_peserta` | VARCHAR(150) | Menyimpan nama lengkap peserta. |
| `batch` | VARCHAR(50) | Menyimpan identitas batch peserta. |
| `persentase_kehadiran` | DECIMAL(5,2) | Menyimpan persentase kehadiran peserta. |
| `rata_rata_to` | DECIMAL(5,2) | Menyimpan nilai rata-rata TO peserta. |

### 4.4 Tabel `pengerjaan-to`

Tabel `pengerjaan-to` digunakan untuk menyimpan rekapitulasi pengerjaan TO peserta pada suatu analisis.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id_to` | INT | Primary key dan identitas unik catatan pengerjaan TO. Nilai bertambah otomatis. |
| `id_analisis` | INT | Foreign key yang menghubungkan data pengerjaan TO dengan tabel `analisis`. |
| `id_peserta` | INT | Foreign key yang menghubungkan data pengerjaan TO dengan tabel `peserta`. |
| `total_pengerjaan_to` | INT | Jumlah TO yang telah dikerjakan peserta. |
| `total_belum_pengerjaan_to` | INT | Jumlah TO yang belum dikerjakan peserta. |
| `total_to` | INT | Jumlah keseluruhan TO aktif yang menjadi dasar perhitungan. |

Kolom jumlah pengerjaan memiliki nilai awal `0` apabila tidak diberikan nilai saat data dibuat.

### 4.5 Tabel `zona`

Tabel `zona` digunakan untuk menyimpan rekapitulasi jumlah peserta berdasarkan kategori zona hasil analisis.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id_zona` | INT | Primary key dan identitas unik data zona. Nilai bertambah otomatis. |
| `id_analisis` | INT | Foreign key yang menghubungkan rekapitulasi zona dengan tabel `analisis`. Bersifat unik. |
| `jumlah_merah` | INT | Jumlah peserta yang termasuk kategori zona merah. |
| `jumlah_kuning` | INT | Jumlah peserta yang termasuk kategori zona kuning. |
| `jumlah_hijau` | INT | Jumlah peserta yang termasuk kategori zona hijau. |
| `total_peserta` | INT | Jumlah keseluruhan peserta yang masuk dalam rekapitulasi zona. |

Kolom jumlah peserta memiliki nilai awal `0` apabila tidak diberikan nilai saat data dibuat.

### 4.6 Tabel `absensi`

Tabel `absensi` digunakan untuk menyimpan informasi kehadiran peserta dalam suatu analisis.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id_absensi` | INT | Primary key dan identitas unik data absensi. Nilai bertambah otomatis. |
| `id_analisis` | INT | Foreign key yang menghubungkan data absensi dengan tabel `analisis`. |
| `id_peserta` | INT | Foreign key yang menghubungkan data absensi dengan tabel `peserta`. |
| `persentase_kehadiran` | DECIMAL(5,2) | Menyimpan persentase kehadiran peserta. |
| `kehadiran_kurang_dari_40` | BOOLEAN | Menunjukkan apakah persentase kehadiran peserta berada di bawah 40%. Nilai awal `FALSE`. |

## 5. Ketentuan Relasi dan Penghapusan Data

Relasi antartabel menggunakan foreign key dengan ketentuan:

- `ON DELETE CASCADE`: apabila data induk dihapus, data yang berelasi pada tabel anak juga akan dihapus secara otomatis.
- `ON UPDATE CASCADE`: apabila nilai primary key pada data induk diperbarui, nilai foreign key pada tabel anak akan mengikuti perubahan tersebut.

Ketentuan ini diterapkan pada relasi tabel `analisis`, `peserta`, `pengerjaan-to`, `zona`, dan `absensi`.

## 6. Catatan Struktur Database

- Setiap proses analisis diidentifikasi berdasarkan kombinasi periode, tahun, institusi, dan batch.
- Data peserta terhubung dengan data analisis melalui kolom `id_analisis`.
- Data pengerjaan TO dan absensi menyimpan relasi terhadap data analisis serta peserta.
- Rekapitulasi zona disimpan berdasarkan satu data analisis.
- Tabel `users` digunakan secara terpisah untuk kebutuhan autentikasi pengguna.