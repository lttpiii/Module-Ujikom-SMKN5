# Modul 6: PHP + MySQL — Menghubungkan Aplikasi ke Database

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu bisa membuat PHP terhubung ke database MySQL, menampilkan data dari database ke halaman web, serta menambah, mengubah, dan menghapus data lewat halaman web. Ini adalah jantung dari aplikasi peminjaman alat.

---

## 1. Mengapa Harus Dihubungkan?

Di Modul 4, kita belajar PHP bisa menerima data dari form. Tapi data itu cuma **sementara** — kalau halaman direfresh, data hilang.

Di Modul 5, kita belajar MySQL bisa menyimpan data **permanen**.

> **Modul 6 = Menyatukan keduanya!**

PHP bertugas sebagai **perantara** antara user dan database:
```
User isi form → PHP terima data → PHP kirim ke MySQL → MySQL simpan
User buka halaman → PHP minta data ke MySQL → PHP tampilkan di web
```

---

## 2. Cara Menghubungkan PHP ke MySQL

Ada 2 cara: **mysqli** (procedural) dan **PDO** (object-oriented). Kita pakai **mysqli procedural** karena lebih mudah dipahami pemula.

### File Koneksi (`koneksi.php`)

Buat file baru bernama `koneksi.php`. File ini akan dipakai di SEMUA halaman yang butuh database.

```php
<?php
    // Data untuk koneksi ke database
    $host = "localhost";      // Server database (komputer sendiri)
    $user = "root";           // Username default XAMPP
    $pass = "";               // Password default XAMPP (kosong)
    $database = "db_peminjaman";  // Nama database yang sudah dibuat

    // Membuat koneksi
    $koneksi = mysqli_connect($host, $user, $pass, $database);

    // Cek apakah koneksi berhasil
    if (!$koneksi) {
        die("Koneksi gagal: " . mysqli_connect_error());
    }
    // Kalau sampai sini, berarti koneksi BERHASIL
?>
```

> 💡 **`die()`** artinya "berhenti dan tampilkan pesan". Kalau koneksi gagal, program berhenti dan kasih tahu kenapa.

### Cara Menggunakan File Koneksi

Di setiap file PHP yang butuh database, tambahkan di awal:

```php
<?php
    include 'koneksi.php';  // Sertakan file koneksi

    // Sekarang variabel $koneksi bisa dipakai di sini
?>
```

> 💡 **`include`** artinya "sertakan file ini". Sama kayak copy-paste isi file `koneksi.php` ke file yang memanggilnya.

---

## 3. Menampilkan Data dari Database (READ)

### Langkah-Langkah:
1. Buat koneksi ke database
2. Tulis query SQL (SELECT)
3. Jalankan query
4. Ambil hasilnya
5. Tampilkan di HTML

### Contoh: Menampilkan Daftar Barang

**File: `daftar-barang.php`**

```php
<?php
    include 'koneksi.php';  // Sertakan koneksi
?>
<!DOCTYPE html>
<html>
<head>
    <title>Daftar Barang</title>
    <style>
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #4CAF50; color: white; }
        tr:nth-child(even) { background-color: #f2f2f2; }
    </style>
</head>
<body>
    <h1>📦 Daftar Barang</h1>

    <table>
        <thead>
            <tr>
                <th>No</th>
                <th>Nama Barang</th>
                <th>Kategori</th>
                <th>Jumlah</th>
                <th>Status</th>
                <th>Keterangan</th>
            </tr>
        </thead>
        <tbody>
            <?php
                // 1. Tulis query SQL
                $query = "SELECT * FROM barang ORDER BY id DESC";

                // 2. Jalankan query
                $hasil = mysqli_query($koneksi, $query);

                // 3. Ambil data satu per satu
                $nomor = 1;
                while ($data = mysqli_fetch_assoc($hasil)) {
            ?>
                <tr>
                    <td><?php echo $nomor; ?></td>
                    <td><?php echo $data['nama_barang']; ?></td>
                    <td><?php echo $data['kategori']; ?></td>
                    <td><?php echo $data['jumlah']; ?></td>
                    <td><?php echo $data['status']; ?></td>
                    <td><?php echo $data['keterangan']; ?></td>
                </tr>
            <?php
                    $nomor++;
                }
            ?>
        </tbody>
    </table>
</body>
</html>
```

### Penjelasan Fungsi-Fungsi:

| Fungsi | Fungsinya |
|--------|-----------|
| `mysqli_query()` | Menjalankan perintah SQL |
| `mysqli_fetch_assoc()` | Mengambil 1 baris data sebagai array asosiatif |
| `while()` | Mengulang selama masih ada data |

### Visualisasi Alur:

```
MySQL (Database)
    ↓
mysqli_query() ← kirim perintah SELECT
    ↓
$hasil ← simpan hasil query
    ↓
mysqli_fetch_assoc() ← ambil 1 baris
    ↓
$data['nama_barang'] ← akses kolom tertentu
    ↓
echo ← tampilkan di HTML
```

---

## 4. Menambah Data ke Database (CREATE)

### Langkah-Langkah:
1. Buat form HTML untuk input data
2. PHP terima data dari form (`$_POST`)
3. PHP buat query INSERT
4. PHP jalankan query ke database

### Contoh: Form Tambah Barang

**File: `tambah-barang.html`**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Tambah Barang</title>
</head>
<body>
    <h1>➕ Tambah Barang Baru</h1>

    <form action="proses-tambah.php" method="POST">
        <label>Nama Barang:</label><br>
        <input type="text" name="nama_barang" required><br><br>

        <label>Kategori:</label><br>
        <select name="kategori" required>
            <option value="">-- Pilih --</option>
            <option value="Elektronik">Elektronik</option>
            <option value="Audio">Audio</option>
            <option value="Aksesoris">Aksesoris</option>
        </select><br><br>

        <label>Jumlah:</label><br>
        <input type="number" name="jumlah" value="1" min="1" required><br><br>

        <label>Keterangan:</label><br>
        <textarea name="keterangan" rows="3" cols="40"></textarea><br><br>

        <button type="submit">Simpan Barang</button>
    </form>
</body>
</html>
```

**File: `proses-tambah.php`**
```php
<?php
    include 'koneksi.php';

    // Ambil data dari form
    $nama_barang = $_POST['nama_barang'];
    $kategori = $_POST['kategori'];
    $jumlah = $_POST['jumlah'];
    $keterangan = $_POST['keterangan'];

    // Buat query INSERT
    $query = "INSERT INTO barang (nama_barang, kategori, jumlah, keterangan) 
              VALUES ('$nama_barang', '$kategori', '$jumlah', '$keterangan')";

    // Jalankan query
    if (mysqli_query($koneksi, $query)) {
        echo "<h1>✅ Barang berhasil ditambahkan!</h1>";
        echo '<a href="daftar-barang.php">Lihat Daftar Barang</a>';
    } else {
        echo "<h1>❌ Gagal menambahkan barang</h1>";
        echo "Error: " . mysqli_error($koneksi);
    }
?>
```

> 💡 **`mysqli_error()`** menampilkan pesan error dari MySQL. Berguna untuk debugging.

---

## 5. Mengubah Data di Database (UPDATE)

### Langkah-Langkah:
1. Tampilkan data yang mau diubah dalam form
2. User ubah data dan submit
3. PHP terima data + ID
4. PHP jalankan query UPDATE

### Contoh: Form Edit Barang

**File: `edit-barang.php`**
```php
<?php
    include 'koneksi.php';

    // Ambil ID dari URL (misal: edit-barang.php?id=1)
    $id = $_GET['id'];

    // Ambil data barang berdasarkan ID
    $query = "SELECT * FROM barang WHERE id = $id";
    $hasil = mysqli_query($koneksi, $query);
    $data = mysqli_fetch_assoc($hasil);
?>
<!DOCTYPE html>
<html>
<head>
    <title>Edit Barang</title>
</head>
<body>
    <h1>✏️ Edit Barang</h1>

    <form action="proses-edit.php" method="POST">
        <!-- Kirim ID secara tersembunyi -->
        <input type="hidden" name="id" value="<?php echo $data['id']; ?>">

        <label>Nama Barang:</label><br>
        <input type="text" name="nama_barang" 
               value="<?php echo $data['nama_barang']; ?>" required><br><br>

        <label>Kategori:</label><br>
        <select name="kategori" required>
            <option value="Elektronik" 
                <?php if($data['kategori']=='Elektronik') echo 'selected'; ?>>
                Elektronik
            </option>
            <option value="Audio" 
                <?php if($data['kategori']=='Audio') echo 'selected'; ?>>
                Audio
            </option>
            <option value="Aksesoris" 
                <?php if($data['kategori']=='Aksesoris') echo 'selected'; ?>>
                Aksesoris
            </option>
        </select><br><br>

        <label>Status:</label><br>
        <select name="status">
            <option value="tersedia" 
                <?php if($data['status']=='tersedia') echo 'selected'; ?>>
                Tersedia
            </option>
            <option value="dipinjam" 
                <?php if($data['status']=='dipinjam') echo 'selected'; ?>>
                Dipinjam
            </option>
        </select><br><br>

        <label>Keterangan:</label><br>
        <textarea name="keterangan" rows="3" cols="40"><?php echo $data['keterangan']; ?></textarea><br><br>

        <button type="submit">Update Barang</button>
    </form>
</body>
</html>
```

**File: `proses-edit.php`**
```php
<?php
    include 'koneksi.php';

    // Ambil data dari form
    $id = $_POST['id'];
    $nama_barang = $_POST['nama_barang'];
    $kategori = $_POST['kategori'];
    $status = $_POST['status'];
    $keterangan = $_POST['keterangan'];

    // Buat query UPDATE
    $query = "UPDATE barang 
              SET nama_barang = '$nama_barang', 
                  kategori = '$kategori', 
                  status = '$status', 
                  keterangan = '$keterangan' 
              WHERE id = $id";

    // Jalankan query
    if (mysqli_query($koneksi, $query)) {
        echo "<h1>✅ Barang berhasil diupdate!</h1>";
        echo '<a href="daftar-barang.php">Kembali ke Daftar</a>';
    } else {
        echo "<h1>❌ Gagal mengupdate barang</h1>";
        echo "Error: " . mysqli_error($koneksi);
    }
?>
```

> 💡 **`<input type="hidden">`** digunakan untuk mengirim data yang tidak perlu dilihat user (seperti ID), tapi penting untuk proses di server.

---

## 6. Menghapus Data dari Database (DELETE)

### Langkah-Langkah:
1. Buat link hapus dengan parameter ID
2. PHP terima ID
3. PHP jalankan query DELETE
4. Redirect ke halaman daftar

### Contoh: Hapus Barang

**Di file `daftar-barang.php`, tambahkan kolom Aksi:**
```php
<td>
    <a href="edit-barang.php?id=<?php echo $data['id']; ?>">Edit</a> |
    <a href="hapus-barang.php?id=<?php echo $data['id']; ?>" 
       onclick="return confirm('Yakin mau hapus?')">Hapus</a>
</td>
```

**File: `hapus-barang.php`**
```php
<?php
    include 'koneksi.php';

    // Ambil ID dari URL
    $id = $_GET['id'];

    // Buat query DELETE
    $query = "DELETE FROM barang WHERE id = $id";

    // Jalankan query
    if (mysqli_query($koneksi, $query)) {
        // Redirect ke halaman daftar
        header("Location: daftar-barang.php");
        exit();
    } else {
        echo "<h1>❌ Gagal menghapus barang</h1>";
        echo "Error: " . mysqli_error($koneksi);
    }
?>
```

> 💡 **`header("Location: ...")`** digunakan untuk mengarahkan user ke halaman lain. Harus dipanggil SEBELUM ada output HTML.
> 
> 💡 **`onclick="return confirm('...')"`** menampilkan popup konfirmasi sebelum menghapus.

---

## 7. CRUD Lengkap — Ringkasan File yang Dibutuhkan

Untuk fitur CRUD Barang, kamu butuh file-file ini:

| File | Fungsi |
|------|--------|
| `koneksi.php` | Koneksi ke database |
| `daftar-barang.php` | Menampilkan semua barang (READ) |
| `tambah-barang.html` | Form untuk tambah barang |
| `proses-tambah.php` | Memproses tambah barang (CREATE) |
| `edit-barang.php` | Form untuk edit barang (tampil data lama) |
| `proses-edit.php` | Memproses update barang (UPDATE) |
| `hapus-barang.php` | Memproses hapus barang (DELETE) |

---

## 8. Keamanan Dasar — Hindari SQL Injection

### Apa itu SQL Injection?

SQL Injection adalah teknik **hacking** di mana user memasukkan kode SQL berbahaya ke form. Kalau tidak diamankan, database bisa dihapus atau data dicuri!

### Contoh Serangan:

User mengisi form nama barang dengan:
```
Proyektor'; DROP TABLE barang; --
```

Kalau langsung dimasukkan ke query, jadinya:
```sql
INSERT INTO barang (nama_barang) VALUES ('Proyektor'; DROP TABLE barang; --')
-- Hasilnya: tabel barang TERHAPUS!
```

### Solusi: mysqli_real_escape_string()

```php
<?php
    include 'koneksi.php';

    // Amankan data sebelum dimasukkan ke query
    $nama_barang = mysqli_real_escape_string($koneksi, $_POST['nama_barang']);
    $kategori = mysqli_real_escape_string($koneksi, $_POST['kategori']);

    // Sekarang data sudah aman untuk query
    $query = "INSERT INTO barang (nama_barang, kategori) 
              VALUES ('$nama_barang', '$kategori')";
?>
```

> 💡 **`mysqli_real_escape_string()`** akan menambahkan karakter escape (`\`) di depan karakter berbahaya seperti tanda petik.

---

## 9. Coba Praktik Yuk!

### Latihan 1: Koneksi Database
1. Buat file `koneksi.php`
2. Coba buka di browser
3. Kalau tidak ada error, berarti koneksi berhasil!

### Latihan 2: Tampilkan Data User
1. Buat file `daftar-user.php`
2. Tampilkan semua data dari tabel `users`
3. Tambahkan styling CSS agar tabel rapi

### Latihan 3: CRUD Lengkap untuk Barang
1. Buat semua file CRUD untuk tabel `barang`
2. Test: tambah 3 barang, edit 1 barang, hapus 1 barang
3. Pastikan data di database berubah sesuai aksi

### Latihan 4: Fitur Pencarian
1. Tambahkan form pencarian di `daftar-barang.php`
2. Buat PHP menerima kata kunci pencarian
3. Gunakan `LIKE` di query SQL untuk mencari nama barang

---

## 10. Troubleshooting

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| `Warning: mysqli_connect()` | XAMPP MySQL belum jalan | Start MySQL di XAMPP Control Panel |
| `Unknown database` | Nama database salah | Cek nama database di phpMyAdmin |
| `Table doesn't exist` | Tabel belum dibuat | Buat tabel dulu lewat phpMyAdmin |
| `Undefined index` | Form tidak kirim data | Cek atribut `name` di form dan `$_POST` di PHP |
| Data tidak muncul | Query salah | Cek query di phpMyAdmin dulu |
| `headers already sent` | Ada output sebelum `header()` | Pastikan tidak ada echo/spasi sebelum `<?php` |

---

## 11. Rangkuman

✅ Kamu sudah belajar:
- Membuat koneksi PHP ke MySQL
- Menampilkan data dari database ke web
- Menambah data lewat form
- Mengubah data lewat form
- Menghapus data dengan konfirmasi
- Struktur file CRUD lengkap
- Keamanan dasar (SQL Injection)

> 🚀 **Siap?** Lanjut ke **Modul 7: Authentication — Sistem Login & Hak Akses**!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
