# Modul 9: Tips UKOM & Troubleshooting (Bonus)

> 🎯 **Tujuan:** Modul ini memberikan panduan praktis untuk menghadapi UKOM, troubleshooting error yang sering muncul, dan tips agar adik-adik bisa tampil percaya diri saat ujian.

---

## 1. Persiapan Sebelum UKOM

### A. Cek Kelengkapan Aplikasi

Pastikan SEMUA fitur ini sudah berfungsi dengan baik:

| Fitur | Status | Cara Cek |
|-------|--------|----------|
| Login Admin | ☐ | Buka login.php, masuk dengan akun admin |
| Login User | ☐ | Buka login.php, masuk dengan akun user |
| Logout | ☐ | Klik logout, coba back → harus ke login |
| Tambah Barang | ☐ | Admin: tambah barang baru, cek database |
| Edit Barang | ☐ | Admin: edit nama/status barang |
| Hapus Barang | ☐ | Admin: hapus barang, cek konfirmasi muncul |
| Lihat Barang (User) | ☐ | User: buka daftar barang |
| Pinjam Barang | ☐ | User: pinjam barang tersedia |
| Kembalikan Barang | ☐ | User: kembalikan barang yang dipinjam |
| Riwayat Peminjaman | ☐ | User: lihat riwayat pribadi |
| Admin Lihat Semua Peminjaman | ☐ | Admin: buka daftar peminjaman |
| Status Barang Otomatis | ☐ | Pinjam → status jadi dipinjam, kembali → tersedia |

### B. Siapkan Database

1. Buka phpMyAdmin
2. Export database `db_peminjaman` (tab Export → Go)
3. Simpan file `.sql` sebagai backup
4. Siapkan juga data contoh yang sudah terisi (user, barang, peminjaman)

### C. Siapkan Presentasi

Buat urutan demo yang jelas:

```
1. Buka browser → localhost/peminjaman-alat/login.php
2. Login sebagai admin
3. Tunjukkan dashboard admin
4. Tambah 1 barang baru
5. Edit barang yang baru ditambah
6. Lihat daftar peminjaman (masih kosong atau ada data)
7. Logout
8. Login sebagai user
9. Tunjukkan dashboard user
10. Lihat daftar barang → pinjam 1 barang
11. Lihat riwayat peminjaman
12. Kembalikan barang
13. Logout
```

---

## 2. Pertanyaan yang Sering Ditanya Dosen Penguji

### Tentang Konsep Dasar

| Pertanyaan | Jawaban Singkat |
|------------|-----------------|
| "Apa itu XAMPP?" | XAMPP adalah software yang berisi Apache (server web), MySQL (database), dan PHP. Fungsinya agar laptop kita bisa menjalankan website seperti server. |
| "Kenapa pakai PHP?" | PHP adalah bahasa server-side yang mudah dipelajari, gratis, dan banyak digunakan untuk web. Cocok untuk aplikasi peminjaman alat ini. |
| "Apa beda HTML dan PHP?" | HTML membuat tampilan (kerangka), PHP membuat logika (proses data, login, database). HTML di-browser, PHP di-server. |
| "Apa itu database?" | Tempat menyimpan data secara terstruktur. Di aplikasi ini, database MySQL menyimpan data user, barang, dan peminjaman. |

### Tentang Database

| Pertanyaan | Jawaban Singkat |
|------------|-----------------|
| "Berapa tabel yang dibuat?" | Ada 3 tabel: users, barang, dan peminjaman. |
| "Kenapa tabel dipisah?" | Supaya data tidak redundan (berulang). Konsepnya normalisasi database. |
| "Apa itu Primary Key?" | ID unik untuk setiap baris data. Contoh: id di tabel users. |
| "Apa itu Foreign Key?" | Kolom yang menghubungkan tabel. Contoh: user_id di tabel peminjaman terhubung ke id di tabel users. |
| "Apa itu relasi tabel?" | Hubungan antar tabel. Di sini, tabel peminjaman berelasi dengan users dan barang. |

### Tentang Fitur Aplikasi

| Pertanyaan | Jawaban Singkat |
|------------|-----------------|
| "Kenapa ada admin dan user?" | Untuk membatasi hak akses. Admin mengelola data, user hanya meminjam barang. |
| "Bagaimana cara kerja login?" | User input username-password → PHP cek ke database → kalau cocok, buat session → redirect ke dashboard. |
| "Apa itu session?" | Data sementara yang disimpan di server saat user login. Untuk mengingat siapa yang sedang login. |
| "Kenapa password di-hash?" | Supaya kalau database bocor, hacker tidak bisa tahu password asli user. |
| "Bagaimana status barang berubah otomatis?" | Saat user pinjam, PHP update status barang jadi 'dipinjam'. Saat kembali, update jadi 'tersedia'. |

### Tentang Keamanan

| Pertanyaan | Jawaban Singkat |
|------------|-----------------|
| "Apa itu SQL Injection?" | Teknik hacking dengan memasukkan kode SQL ke form. Solusinya pakai mysqli_real_escape_string(). |
| "Bagaimana melindungi halaman admin?" | Cek session role di awal file. Kalau bukan admin, redirect ke dashboard user. |
| "Kenapa pakai POST bukan GET untuk form login?" | POST mengirim data tersembunyi, GET mengirim data lewat URL (terlihat). Password harus pakai POST. |

---

## 3. Troubleshooting Error Umum

### Error PHP

#### A. "Parse error: syntax error, unexpected..."

**Penyebab:** Salah syntax PHP (kurung, titik koma, petik)

**Solusi:**
- Cek baris yang disebutkan di error
- Pastikan setiap `{` punya `}`
- Pastikan setiap perintah diakhiri `;`
- Pastikan tanda petik seimbang `"..."` atau `'...'`

```php
// Salah
if ($a == $b {
    echo "sama"
}

// Benar
if ($a == $b) {
    echo "sama";
}
```

---

#### B. "Undefined variable: ..."

**Penyebab:** Variabel belum dideklarasikan sebelum dipakai

**Solusi:**
- Pastikan variabel sudah diberi nilai sebelum dipakai
- Cek typo nama variabel (PHP case-sensitive!)

```php
// Salah
echo $nama;  // $nama belum ada

// Benar
$nama = "Budi";
echo $nama;
```

---

#### C. "Undefined index: ..."

**Penyebab:** Mengakses array dengan key yang tidak ada

**Solusi:**
- Cek apakah key array benar
- Gunakan `isset()` untuk cek keberadaan data

```php
// Salah
echo $_POST['username'];  // Kalau form belum disubmit, error

// Benar
if (isset($_POST['username'])) {
    $username = $_POST['username'];
}
```

---

#### D. "Headers already sent..."

**Penyebab:** Ada output (spasi, enter, HTML) sebelum `header()` atau `session_start()`

**Solusi:**
- Pastikan `<?php` di awal file tanpa spasi/enter sebelumnya
- Pastikan tidak ada `echo` sebelum `header()`

```php
// Salah (ada spasi sebelum <?php)
 <?php
    header("Location: login.php");

// Benar
<?php
    header("Location: login.php");
    exit();
```

---

#### E. "Failed to connect to MySQL"

**Penyebab:** XAMPP MySQL belum jalan atau koneksi salah

**Solusi:**
1. Buka XAMPP Control Panel
2. Klik **Start** pada MySQL
3. Cek nama database di `koneksi.php` sudah benar
4. Cek username dan password (default: root / kosong)

---

#### F. Halaman Putih Kosong (White Screen of Death)

**Penyebab:** Error PHP tapi tidak ditampilkan

**Solusi:**
- Tambahkan di awal file untuk menampilkan error:
```php
<?php
    error_reporting(E_ALL);
    ini_set('display_errors', 1);
?>
```
- Cek error log XAMPP: `C:\xampp\php\logs\php_error_log`

---

### Error MySQL

#### G. "Table 'db_peminjaman.barang' doesn't exist"

**Penyebab:** Tabel belum dibuat atau nama tabel salah

**Solusi:**
- Buka phpMyAdmin
- Cek apakah tabel sudah ada
- Kalau belum, import ulang SQL dari Modul 8

---

#### H. "Duplicate entry '...' for key 'username'"

**Penyebab:** Menambah data dengan username yang sudah ada (kolom UNIQUE)

**Solusi:**
- Gunakan username yang berbeda
- Atau hapus data lama dulu

---

#### I. "Cannot add or update a child row: a foreign key constraint fails"

**Penyebab:** Menambah data di tabel peminjaman dengan user_id atau barang_id yang tidak ada

**Solusi:**
- Pastikan user dan barang sudah ada di tabel masing-masing
- Cek ID yang digunakan sudah benar

---

### Error Tampilan

#### J. CSS Tidak Berfungsi / Halaman Jelek

**Penyebab:**
- Path file CSS salah
- File CSS tidak ditemukan
- Cache browser

**Solusi:**
- Cek path di `<link rel="stylesheet" href="...">`
- Pastikan file CSS ada di folder yang benar
- Tekan `Ctrl + F5` untuk refresh tanpa cache
- Cek di browser Inspect → Network → lihat apakah CSS ter-load

---

#### K. Gambar Tidak Muncul

**Penyebab:**
- Path gambar salah
- File gambar tidak ada

**Solusi:**
- Cek path di atribut `src`
- Pastikan file gambar ada di folder yang benar
- Gunakan path absolut: `/peminjaman-alat/assets/gambar.jpg`

---

## 4. Tips Saat UKOM Berlangsung

### A. Sebelum Masuk Ruangan

- Laptop sudah nyala dan XAMPP sudah jalan
- Browser sudah buka halaman login
- Siapkan database backup (file .sql)
- Siapkan kode sumber (folder project)
- Bawa charger laptop!

### B. Saat Presentasi

| Jangan | Lakukan |
|--------|---------|
| Panik kalau error | Tenang, cek error message |
| Baca script monoton | Jelaskan dengan bahasa sendiri |
| Berbohong kalau tidak tahu | Jujur, tapi tunjukkan usaha |
| Terlalu cepat | Pelan-pelan, pastikan dosen mengerti |
| Menunjukkan fitur yang error | Demo fitur yang sudah pasti jalan |

### C. Kalau Ada Error Saat Demo

1. **Jangan panik!** Error itu normal.
2. **Baca pesan error** dengan tenang.
3. **Cek baris yang disebutkan** di error message.
4. **Periksa hal yang paling umum:**
   - Apakah XAMPP masih jalan?
   - Apakah database sudah ada?
   - Apakah ada typo di kode?
5. **Kalau tidak bisa perbaiki**, jelaskan ke dosen: "Ini seharusnya berfungsi seperti ini..." dan tunjukkan kodenya.

---

## 5. Cheat Sheet Cepat

### Syntax PHP Penting

```php
// Koneksi database
$koneksi = mysqli_connect("localhost", "root", "", "db_peminjaman");

// Query
$query = "SELECT * FROM barang";
$hasil = mysqli_query($koneksi, $query);

// Ambil data
while ($data = mysqli_fetch_assoc($hasil)) {
    echo $data['nama_barang'];
}

// Session
session_start();
$_SESSION['user_id'] = $user['id'];
$_SESSION['role'] = $user['role'];

// Cek login
if (!isset($_SESSION['user_id'])) {
    header("Location: login.php");
    exit();
}

// Hash password
$hash = password_hash($password, PASSWORD_DEFAULT);

// Verifikasi password
if (password_verify($password, $hash)) {
    // Password benar
}
```

### Syntax SQL Penting

```sql
-- Lihat semua data
SELECT * FROM barang;

-- Lihat dengan kondisi
SELECT * FROM barang WHERE status = 'tersedia';

-- Tambah data
INSERT INTO barang (nama_barang, kategori) VALUES ('Proyektor', 'Elektronik');

-- Ubah data
UPDATE barang SET status = 'dipinjam' WHERE id = 1;

-- Hapus data
DELETE FROM barang WHERE id = 1;

-- Gabung tabel
SELECT p.*, b.nama_barang, u.nama_lengkap 
FROM peminjaman p 
JOIN barang b ON p.barang_id = b.id 
JOIN users u ON p.user_id = u.id;
```

---

## 6. Motivasi Terakhir

> **Kamu sudah belajar dari NOL sampai bisa membuat aplikasi lengkap!**
>
> Ingat:
> - Semua programmer senior pernah pemula.
> - Error itu guru terbaik.
> - Yang penting bukan seberapa cepat, tapi seberapa konsisten.
> - UKOM bukan tentang sempurna, tapi tentang pemahaman.
>
> **Semangat! Kamu pasti bisa!**

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
