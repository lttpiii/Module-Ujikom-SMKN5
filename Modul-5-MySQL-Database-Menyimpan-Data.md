# Modul 5: MySQL & Database — Menyimpan Data

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu bisa membuat database, membuat tabel, dan menggunakan perintah SQL dasar (INSERT, SELECT, UPDATE, DELETE). Ini adalah tempat penyimpanan data untuk aplikasi peminjaman alat.

---

## 1. Apa itu Database?

Database itu seperti **lemari arsip digital** yang rapi.

> **Database = Tempat menyimpan data secara terstruktur**

Bayangkan kamu punya lemari besar dengan banyak laci. Setiap laci punya label, dan di dalamnya ada kartu-kartu data yang tersusun rapi. Database bekerja seperti itu.

### Kenapa Perlu Database?

| Tanpa Database | Dengan Database |
|----------------|-----------------|
| Data disimpan di file teks biasa | Data tersimpan terstruktur |
| Sulit mencari data | Mudah mencari dengan query |
| Tidak aman | Bisa diatur hak akses |
| Tidak bisa diakses banyak user | Bisa diakses bersamaan |
| Tidak ada relasi antar data | Bisa menghubungkan data |

### Contoh Data yang Akan Kita Simpan:
- Data user (nama, username, password, role)
- Data barang (nama barang, kategori, status)
- Data peminjaman (siapa yang pinjam, barang apa, kapan pinjam, kapan kembali)

---

## 2. Kenalan dengan MySQL

MySQL adalah **sistem database** yang paling populer untuk website. MySQL sudah termasuk dalam XAMPP yang kamu install.

### Istilah Penting dalam Database

| Istilah | Penjelasan | Analogi |
|---------|------------|---------|
| **Database** | Kumpulan tabel | Lemari besar |
| **Tabel** | Struktur untuk menyimpan data | Laci dalam lemari |
| **Kolom (Column)** | Jenis data yang disimpan | Label di atas kartu |
| **Baris (Row)** | Satu data lengkap | Satu kartu data |
| **Record** | Sama dengan baris | Satu kartu data |
| **Field** | Sama dengan kolom | Satu bagian data |
| **Primary Key** | ID unik untuk setiap baris | Nomor kartu yang tidak sama |
| **Foreign Key** | ID yang menghubungkan tabel | Referensi ke kartu lain |

### Visualisasi Tabel

```
┌─────────────────────────────────────────────┐
│          TABEL: users                       │
├────┬──────────┬──────────┬──────────┬───────┤
│ id │ username │ password │ nama     │ role  │  ← KOLOM
├────┼──────────┼──────────┼──────────┼───────┤
│ 1  │ admin    │ 123456   │ Admin    │ admin │  ←
│ 2  │ budi     │ budi123  │ Budi     │ user  │  ← BARIS
│ 3  │ ani      │ ani123   │ Ani      │ user  │  ←
└────┴──────────┴──────────┴──────────┴───────┘
```

---

## 3. phpMyAdmin — Alat Kelola Database

phpMyAdmin adalah **aplikasi web** untuk mengelola MySQL. Kamu bisa buka lewat browser.

### Cara Buka phpMyAdmin:
1. Pastikan XAMPP sudah jalan (Apache & MySQL Start)
2. Buka browser
3. Ketik: `http://localhost/phpmyadmin`
4. Kalau muncul halaman phpMyAdmin, berhasil! 🎉

### Tampilan phpMyAdmin:
- **Panel Kiri:** Daftar database
- **Panel Tengah:** Tabel dan datanya
- **Tab SQL:** Tempat menulis perintah SQL

---

## 4. Membuat Database

Ada 2 cara: lewat phpMyAdmin (klik-klik) atau lewat SQL (perintah).

### Cara 1: Lewat phpMyAdmin (Klik-Klik)
1. Buka phpMyAdmin
2. Klik **New** / **Baru** di panel kiri
3. Ketik nama database: `db_peminjaman`
4. Klik **Create** / **Buat**

### Cara 2: Lewat SQL (Perintah)

Klik tab **SQL** di phpMyAdmin, lalu ketik:

```sql
CREATE DATABASE db_peminjaman;
```

Lalu klik **Go** / **Kirim**.

> 💡 **Tips:** Nama database tidak boleh pakai spasi. Gunakan underscore `_` sebagai pengganti spasi.

---

## 5. Membuat Tabel

Setelah database dibuat, kita perlu membuat **tabel** untuk menyimpan data.

### Tabel yang Dibutuhkan untuk Aplikasi Peminjaman:

1. **`users`** — Data pengguna (admin & user)
2. **`barang`** — Data barang yang bisa dipinjam
3. **`peminjaman`** — Data transaksi peminjaman

---

### Membuat Tabel `users`

Klik database `db_peminjaman`, lalu tab **SQL**, ketik:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    nama_lengkap VARCHAR(100) NOT NULL,
    role ENUM('admin', 'user') DEFAULT 'user'
);
```

### Penjelasan Setiap Kolom:

| Kolom | Tipe Data | Penjelasan |
|-------|-----------|------------|
| `id` | `INT AUTO_INCREMENT PRIMARY KEY` | Angka otomatis naik, sebagai ID unik |
| `username` | `VARCHAR(50)` | Teks maksimal 50 huruf |
| `password` | `VARCHAR(255)` | Teks maksimal 255 huruf (untuk password hash nanti) |
| `nama_lengkap` | `VARCHAR(100)` | Teks maksimal 100 huruf |
| `role` | `ENUM('admin','user')` | Hanya boleh isi "admin" atau "user" |

### Kata Kunci Penting:

| Kata Kunci | Fungsi |
|------------|--------|
| `PRIMARY KEY` | Menandai kolom sebagai ID utama (unik, tidak boleh sama) |
| `AUTO_INCREMENT` | Angka otomatis bertambah (1, 2, 3, dst) |
| `NOT NULL` | Kolom tidak boleh kosong |
| `UNIQUE` | Nilai tidak boleh sama dengan data lain |
| `DEFAULT` | Nilai default kalau tidak diisi |

---

### Membuat Tabel `barang`

```sql
CREATE TABLE barang (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama_barang VARCHAR(100) NOT NULL,
    kategori VARCHAR(50),
    jumlah INT DEFAULT 1,
    status ENUM('tersedia', 'dipinjam') DEFAULT 'tersedia',
    keterangan TEXT
);
```

---

### Membuat Tabel `peminjaman`

```sql
CREATE TABLE peminjaman (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    barang_id INT NOT NULL,
    tanggal_pinjam DATE NOT NULL,
    tanggal_kembali DATE,
    status ENUM('dipinjam', 'dikembalikan') DEFAULT 'dipinjam',
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (barang_id) REFERENCES barang(id)
);
```

> 💡 **`FOREIGN KEY`** artinya kolom ini terhubung ke tabel lain. `user_id` terhubung ke `id` di tabel `users`, dan `barang_id` terhubung ke `id` di tabel `barang`.

---

## 6. Tipe Data di MySQL

| Tipe Data | Untuk Menyimpan | Contoh |
|-----------|-----------------|--------|
| `INT` | Angka bulat | `1`, `100`, `-5` |
| `VARCHAR(n)` | Teks pendek (maksimal n karakter) | `"Budi"`, `"Proyektor"` |
| `TEXT` | Teks panjang | `"Keterangan lengkap..."` |
| `DATE` | Tanggal | `'2024-01-15'` |
| `DATETIME` | Tanggal dan waktu | `'2024-01-15 10:30:00'` |
| `ENUM(...)` | Pilihan tertentu | `'tersedia'` atau `'dipinjam'` |
| `DECIMAL` | Angka desimal | `10.50` |
| `BOOLEAN` / `TINYINT(1)` | Benar/Salah | `1` (true) atau `0` (false) |

---

## 7. Perintah SQL Dasar (CRUD)

CRUD itu singkatan dari **Create, Read, Update, Delete** — 4 operasi dasar dalam database.

---

### C — CREATE (INSERT) — Menambah Data

```sql
-- Menambah 1 data
INSERT INTO users (username, password, nama_lengkap, role)
VALUES ('admin', 'admin123', 'Administrator', 'admin');

-- Menambah banyak data sekaligus
INSERT INTO users (username, password, nama_lengkap, role)
VALUES 
    ('budi', 'budi123', 'Budi Santoso', 'user'),
    ('ani', 'ani123', 'Ani Wulandari', 'user'),
    ('caca', 'caca123', 'Caca Marica', 'user');
```

> 💡 **Catatan:** Kolom `id` tidak perlu diisi karena sudah `AUTO_INCREMENT`.

**Menambah data barang:**
```sql
INSERT INTO barang (nama_barang, kategori, jumlah, status, keterangan)
VALUES 
    ('Proyektor Epson', 'Elektronik', 2, 'tersedia', 'Proyektor LCD 3000 lumens'),
    ('Speaker Portable', 'Audio', 3, 'tersedia', 'Speaker Bluetooth 10W'),
    ('Kabel HDMI 5m', 'Aksesoris', 5, 'tersedia', 'Kabel HDMI versi 2.0'),
    ('Microphone Wireless', 'Audio', 2, 'dipinjam', 'Mic UHF 2 channel');
```

---

### R — READ (SELECT) — Membaca / Menampilkan Data

```sql
-- Menampilkan SEMUA data
SELECT * FROM users;

-- Menampilkan kolom tertentu saja
SELECT nama_lengkap, username FROM users;

-- Menampilkan dengan kondisi (WHERE)
SELECT * FROM users WHERE role = 'admin';

-- Menampilkan yang username-nya 'budi'
SELECT * FROM users WHERE username = 'budi';

-- Mencari dengan kata kunci (LIKE)
SELECT * FROM barang WHERE nama_barang LIKE '%Proyektor%';
-- % artinya "apa saja" — jadi mencari nama yang MENGANDUNG kata "Proyektor"

-- Mengurutkan data (ORDER BY)
SELECT * FROM barang ORDER BY nama_barang ASC;
-- ASC = ascending (A-Z), DESC = descending (Z-A)

-- Membatasi jumlah data (LIMIT)
SELECT * FROM barang LIMIT 5;
-- Hanya menampilkan 5 data pertama
```

---

### U — UPDATE — Mengubah Data

```sql
-- Mengubah password user budi
UPDATE users 
SET password = 'budibaru123' 
WHERE username = 'budi';

-- Mengubah status barang
UPDATE barang 
SET status = 'dipinjam' 
WHERE id = 1;

-- Mengubah banyak kolom sekaligus
UPDATE barang 
SET status = 'tersedia', keterangan = 'Sudah diperbaiki' 
WHERE id = 4;
```

> ⚠️ **PERINGATAN:** Jangan lupa tulis `WHERE`! Kalau lupa, SEMUA data akan berubah!

---

### D — DELETE — Menghapus Data

```sql
-- Menghapus user dengan id = 3
DELETE FROM users WHERE id = 3;

-- Menghapus barang yang statusnya 'rusak'
DELETE FROM barang WHERE status = 'rusak';
```

> ⚠️ **PERINGATAN:** Data yang dihapus TIDAK BISA dikembalikan! Pastikan kondisi WHERE benar.

---

## 8. Query Lanjutan untuk Aplikasi Peminjaman

### Menampilkan Data Peminjaman dengan Nama User dan Nama Barang

```sql
SELECT 
    p.id,
    u.nama_lengkap AS peminjam,
    b.nama_barang,
    p.tanggal_pinjam,
    p.tanggal_kembali,
    p.status
FROM peminjaman p
JOIN users u ON p.user_id = u.id
JOIN barang b ON p.barang_id = b.id;
```

> 💡 **`JOIN`** digunakan untuk menggabungkan data dari beberapa tabel. `AS` digunakan untuk memberi nama alias (nama lain) pada kolom.

### Menampilkan Barang yang Masih Tersedia

```sql
SELECT * FROM barang WHERE status = 'tersedia';
```

### Menampilkan Riwayat Peminjaman User Tertentu

```sql
SELECT 
    b.nama_barang,
    p.tanggal_pinjam,
    p.tanggal_kembali,
    p.status
FROM peminjaman p
JOIN barang b ON p.barang_id = b.id
WHERE p.user_id = 2;
```

---

## 9. Coba Praktik Yuk!

### Latihan 1: Buat Database dan Tabel
1. Buka phpMyAdmin
2. Buat database `db_peminjaman`
3. Buat 3 tabel: `users`, `barang`, `peminjaman`
4. Periksa di panel kiri apakah tabel sudah muncul

### Latihan 2: Isi Data
1. Tambahkan 1 admin dan 3 user ke tabel `users`
2. Tambahkan 5 barang ke tabel `barang`
3. Tambahkan 2 data peminjaman ke tabel `peminjaman`

### Latihan 3: Query Dasar
1. Tampilkan semua user yang role-nya 'user'
2. Tampilkan barang yang statusnya 'tersedia'
3. Ubah status barang dengan id = 2 menjadi 'dipinjam'
4. Hapus barang dengan id = 5

### Latihan 4: Query Lanjutan
1. Tampilkan data peminjaman lengkap dengan nama peminjam dan nama barang (gunakan JOIN)
2. Tampilkan jumlah barang per kategori (gunakan GROUP BY)
3. Cari barang yang namanya mengandung kata "Speaker"

---

## 10. Tips dan Trik

| Tips | Penjelasan |
|------|------------|
| **Selalu backup database** | Export database secara berkala dari phpMyAdmin |
| **Gunakan nama yang jelas** | Nama tabel dan kolom harus deskriptif |
| **Hindari spasi** | Gunakan underscore `_` untuk pengganti spasi |
| **Konsisten** | Kalau pakai bahasa Indonesia, semuanya Indonesia |
| **Tulis WHERE dengan hati-hati** | Salah WHERE bisa menghapus/ubah semua data |
| **Test query dulu** | Kalau ragu, pakai SELECT dulu untuk cek data yang akan diubah |

---

## 11. Rangkuman

✅ Kamu sudah belajar:
- Apa itu database dan MySQL
- Membuat database dan tabel
- Tipe data di MySQL
- CRUD: INSERT, SELECT, UPDATE, DELETE
- Query dengan kondisi (WHERE, LIKE)
- Mengurutkan dan membatasi data
- JOIN untuk menggabungkan tabel

> 🚀 **Siap?** Lanjut ke **Modul 6: PHP + MySQL — Menghubungkan Aplikasi ke Database**!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
