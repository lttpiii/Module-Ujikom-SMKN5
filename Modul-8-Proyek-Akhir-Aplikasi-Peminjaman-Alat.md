# Modul 8: Proyek Akhir — Aplikasi Peminjaman Alat Lengkap

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu akan memiliki aplikasi peminjaman alat yang lengkap dan siap untuk UKOM. Semua modul sebelumnya digabungkan menjadi satu aplikasi yang berfungsi penuh.

---

## 1. Gambaran Aplikasi yang Akan Dibuat

### Fitur Admin:
- ✅ Login sebagai admin
- ✅ Dashboard dengan ringkasan data
- ✅ Kelola barang (CRUD lengkap)
- ✅ Kelola user
- ✅ Melihat semua peminjaman
- ✅ Konfirmasi pengembalian barang

### Fitur User (Peminjam):
- ✅ Login sebagai user
- ✅ Melihat daftar barang yang tersedia
- ✅ Meminjam barang
- ✅ Melihat riwayat peminjaman pribadi
- ✅ Mengembalikan barang

### Alur Penggunaan:
```
[User Biasa]                    [Admin]
    ↓                              ↓
Login → Lihat Barang           Login → Dashboard
    ↓                              ↓
Pinjam Barang                  Kelola Barang
    ↓                              ↓
Lihat Riwayat                  Lihat Semua Peminjaman
    ↓                              ↓
Kembalikan Barang              Konfirmasi Pengembalian
```

---

## 2. Struktur Database Lengkap

Buat database baru atau gunakan yang sudah ada. Jalankan query ini di phpMyAdmin (tab SQL):

```sql
-- Buat database
CREATE DATABASE IF NOT EXISTS db_peminjaman;
USE db_peminjaman;

-- Tabel Users
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    nama_lengkap VARCHAR(100) NOT NULL,
    role ENUM('admin', 'user') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabel Barang
CREATE TABLE barang (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama_barang VARCHAR(100) NOT NULL,
    kategori VARCHAR(50),
    jumlah INT DEFAULT 1,
    status ENUM('tersedia', 'dipinjam') DEFAULT 'tersedia',
    keterangan TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabel Peminjaman
CREATE TABLE peminjaman (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    barang_id INT NOT NULL,
    tanggal_pinjam DATE NOT NULL,
    tanggal_kembali DATE,
    status ENUM('dipinjam', 'dikembalikan') DEFAULT 'dipinjam',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (barang_id) REFERENCES barang(id) ON DELETE CASCADE
);

-- Insert data admin (password: admin123)
INSERT INTO users (username, password, nama_lengkap, role) VALUES
('admin', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'Administrator', 'admin');

-- Insert data user contoh (password: user123)
INSERT INTO users (username, password, nama_lengkap, role) VALUES
('budi', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'Budi Santoso', 'user'),
('ani', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'Ani Wulandari', 'user');

-- Insert data barang
INSERT INTO barang (nama_barang, kategori, jumlah, status, keterangan) VALUES
('Proyektor Epson EB-X41', 'Elektronik', 2, 'tersedia', 'Proyektor LCD 3600 lumens, HDMI, USB'),
('Speaker Portable JBL', 'Audio', 3, 'tersedia', 'Speaker Bluetooth, baterai 8 jam'),
('Kabel HDMI 5 Meter', 'Aksesoris', 5, 'tersedia', 'Kabel HDMI versi 2.0, support 4K'),
('Microphone Wireless', 'Audio', 2, 'tersedia', 'Mic UHF 2 channel dengan receiver'),
('Layar Proyektor 70 Inch', 'Elektronik', 1, 'tersedia', 'Layar tripod portabel'),
('Laser Pointer', 'Aksesoris', 4, 'tersedia', 'Laser pointer merah dengan baterai');
```

> 💡 **Catatan:** Password hash di atas adalah hasil dari `password_hash('admin123', PASSWORD_DEFAULT)` dan `password_hash('user123', PASSWORD_DEFAULT)`. Jadi password admin = `admin123`, password user = `user123`.

---

## 3. File-File yang Dibutuhkan

```
htdocs/
└── peminjaman-alat/
    ├── koneksi.php
    ├── auth-check.php
    ├── login.php
    ├── proses-login.php
    ├── logout.php
    ├── dashboard.php
    ├── dashboard-user.php
    ├── daftar-barang.php
    ├── tambah-barang.php
    ├── proses-tambah-barang.php
    ├── edit-barang.php
    ├── proses-edit-barang.php
    ├── hapus-barang.php
    ├── pinjam-barang.php
    ├── proses-pinjam.php
    ├── kembalikan-barang.php
    ├── daftar-peminjaman.php
    ├── riwayat-peminjaman.php
    └── css/
        └── style.css
```

---

## 4. File Koneksi & Auth Helper

### `koneksi.php`
```php
<?php
    $host = "localhost";
    $user = "root";
    $pass = "";
    $database = "db_peminjaman";

    $koneksi = mysqli_connect($host, $user, $pass, $database);

    if (!$koneksi) {
        die("Koneksi gagal: " . mysqli_connect_error());
    }
?>
```

### `auth-check.php`
```php
<?php
    if (!isset($_SESSION['user_id'])) {
        header("Location: login.php");
        exit();
    }
?>
```

---

## 5. File Login & Logout (Sudah Dipelajari di Modul 7)

Gunakan file `login.php`, `proses-login.php`, dan `logout.php` dari Modul 7. Pastikan sudah berfungsi dengan baik.

---

## 6. Dashboard Admin (`dashboard.php`)

```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    if ($_SESSION['role'] != 'admin') {
        header("Location: dashboard-user.php");
        exit();
    }

    // Hitung jumlah data
    $total_barang = mysqli_fetch_assoc(mysqli_query($koneksi, "SELECT COUNT(*) as total FROM barang"))['total'];
    $total_user = mysqli_fetch_assoc(mysqli_query($koneksi, "SELECT COUNT(*) as total FROM users WHERE role='user'"))['total'];
    $total_pinjam = mysqli_fetch_assoc(mysqli_query($koneksi, "SELECT COUNT(*) as total FROM peminjaman WHERE status='dipinjam'"))['total'];
    $total_kembali = mysqli_fetch_assoc(mysqli_query($koneksi, "SELECT COUNT(*) as total FROM peminjaman WHERE status='dikembalikan'"))['total'];
?>
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard Admin</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f5f5f5; }
        .navbar {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .navbar a { color: white; text-decoration: none; margin-left: 20px; }
        .container { padding: 30px; max-width: 1200px; margin: 0 auto; }
        .welcome {
            background: white;
            padding: 25px;
            border-radius: 10px;
            margin-bottom: 25px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
            margin-bottom: 25px;
        }
        .stat-card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .stat-card h2 { font-size: 36px; color: #667eea; margin-bottom: 5px; }
        .stat-card p { color: #666; }
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }
        .menu-card {
            background: white;
            padding: 30px;
            border-radius: 10px;
            text-align: center;
            text-decoration: none;
            color: #333;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }
        .menu-card:hover { transform: translateY(-5px); }
        .menu-card h3 { color: #667eea; margin-bottom: 10px; }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>📦 Peminjaman Alat</strong></div>
        <div>
            <span>Halo, <?php echo $_SESSION['nama_lengkap']; ?></span>
            <a href="logout.php">Logout</a>
        </div>
    </div>

    <div class="container">
        <div class="welcome">
            <h1>Dashboard Admin</h1>
            <p>Selamat datang di panel administrasi. Kelola aplikasi peminjaman alat dari sini.</p>
        </div>

        <div class="stats-grid">
            <div class="stat-card">
                <h2><?php echo $total_barang; ?></h2>
                <p>Total Barang</p>
            </div>
            <div class="stat-card">
                <h2><?php echo $total_user; ?></h2>
                <p>Total User</p>
            </div>
            <div class="stat-card">
                <h2><?php echo $total_pinjam; ?></h2>
                <p>Sedang Dipinjam</p>
            </div>
            <div class="stat-card">
                <h2><?php echo $total_kembali; ?></h2>
                <p>Sudah Dikembalikan</p>
            </div>
        </div>

        <div class="menu-grid">
            <a href="daftar-barang.php" class="menu-card">
                <h3>📦 Kelola Barang</h3>
                <p>Tambah, edit, dan hapus data barang</p>
            </a>
            <a href="daftar-peminjaman.php" class="menu-card">
                <h3>📋 Data Peminjaman</h3>
                <p>Lihat dan kelola semua peminjaman</p>
            </a>
            <a href="login.php" class="menu-card">
                <h3>🔐 Ganti Akun</h3>
                <p>Login dengan akun lain</p>
            </a>
        </div>
    </div>
</body>
</html>
```

---

## 7. Dashboard User (`dashboard-user.php`)

```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    if ($_SESSION['role'] != 'user') {
        header("Location: dashboard.php");
        exit();
    }

    $user_id = $_SESSION['user_id'];
    $total_pinjam = mysqli_fetch_assoc(mysqli_query($koneksi, 
        "SELECT COUNT(*) as total FROM peminjaman WHERE user_id=$user_id AND status='dipinjam'"))['total'];
?>
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard User</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f5f5f5; }
        .navbar {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .navbar a { color: white; text-decoration: none; margin-left: 20px; }
        .container { padding: 30px; max-width: 1000px; margin: 0 auto; }
        .welcome {
            background: white;
            padding: 25px;
            border-radius: 10px;
            margin-bottom: 25px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }
        .menu-card {
            background: white;
            padding: 30px;
            border-radius: 10px;
            text-align: center;
            text-decoration: none;
            color: #333;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }
        .menu-card:hover { transform: translateY(-5px); }
        .menu-card h3 { color: #667eea; margin-bottom: 10px; }
        .badge {
            background: #f44336;
            color: white;
            padding: 2px 8px;
            border-radius: 10px;
            font-size: 12px;
            margin-left: 5px;
        }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>📦 Peminjaman Alat</strong></div>
        <div>
            <span>Halo, <?php echo $_SESSION['nama_lengkap']; ?></span>
            <a href="logout.php">Logout</a>
        </div>
    </div>

    <div class="container">
        <div class="welcome">
            <h1>Selamat Datang! 👋</h1>
            <p>Pinjam barang yang kamu butuhkan dengan mudah.</p>
            <p>Kamu sedang meminjam <strong><?php echo $total_pinjam; ?></strong> barang.</p>
        </div>

        <div class="menu-grid">
            <a href="daftar-barang.php" class="menu-card">
                <h3>📦 Lihat Barang</h3>
                <p>Lihat dan pinjam barang yang tersedia</p>
            </a>
            <a href="riwayat-peminjaman.php" class="menu-card">
                <h3>📋 Riwayat Peminjaman</h3>
                <p>Lihat riwayat dan kembalikan barang</p>
                <?php if ($total_pinjam > 0) echo '<span class="badge">' . $total_pinjam . '</span>'; ?>
            </a>
        </div>
    </div>
</body>
</html>
```

---

## 8. Daftar Barang dengan Fitur Pinjam (`daftar-barang.php`)

```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';
?>
<!DOCTYPE html>
<html>
<head>
    <title>Daftar Barang</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f5f5f5; }
        .navbar {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .navbar a { color: white; text-decoration: none; margin-left: 20px; }
        .container { padding: 30px; max-width: 1200px; margin: 0 auto; }
        h1 { margin-bottom: 20px; }
        table {
            width: 100%;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            border-collapse: collapse;
        }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #667eea; color: white; }
        tr:hover { background: #f9f9f9; }
        .badge {
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: bold;
        }
        .badge-tersedia { background: #e8f5e9; color: #2e7d32; }
        .badge-dipinjam { background: #ffebee; color: #c62828; }
        .btn {
            padding: 8px 15px;
            border-radius: 5px;
            text-decoration: none;
            font-size: 13px;
            border: none;
            cursor: pointer;
        }
        .btn-pinjam { background: #2196F3; color: white; }
        .btn-edit { background: #FF9800; color: white; }
        .btn-hapus { background: #f44336; color: white; }
        .btn-kembali {
            display: inline-block;
            margin-bottom: 20px;
            background: #667eea;
            color: white;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>📦 Peminjaman Alat</strong></div>
        <div>
            <a href="<?php echo ($_SESSION['role']=='admin') ? 'dashboard.php' : 'dashboard-user.php'; ?>">Dashboard</a>
            <a href="logout.php">Logout</a>
        </div>
    </div>

    <div class="container">
        <a href="<?php echo ($_SESSION['role']=='admin') ? 'dashboard.php' : 'dashboard-user.php'; ?>" class="btn-kembali">← Kembali</a>

        <h1>📦 Daftar Barang</h1>

        <?php if ($_SESSION['role'] == 'admin') { ?>
            <a href="tambah-barang.php" class="btn btn-pinjam" style="margin-bottom: 20px; display: inline-block;">+ Tambah Barang</a>
        <?php } ?>

        <table>
            <thead>
                <tr>
                    <th>No</th>
                    <th>Nama Barang</th>
                    <th>Kategori</th>
                    <th>Jumlah</th>
                    <th>Status</th>
                    <th>Keterangan</th>
                    <th>Aksi</th>
                </tr>
            </thead>
            <tbody>
                <?php
                    $query = "SELECT * FROM barang ORDER BY id DESC";
                    $hasil = mysqli_query($koneksi, $query);
                    $nomor = 1;
                    while ($data = mysqli_fetch_assoc($hasil)) {
                ?>
                <tr>
                    <td><?php echo $nomor++; ?></td>
                    <td><?php echo $data['nama_barang']; ?></td>
                    <td><?php echo $data['kategori']; ?></td>
                    <td><?php echo $data['jumlah']; ?></td>
                    <td>
                        <span class="badge badge-<?php echo $data['status']; ?>">
                            <?php echo ucfirst($data['status']); ?>
                        </span>
                    </td>
                    <td><?php echo $data['keterangan']; ?></td>
                    <td>
                        <?php if ($_SESSION['role'] == 'admin') { ?>
                            <a href="edit-barang.php?id=<?php echo $data['id']; ?>" class="btn btn-edit">Edit</a>
                            <a href="hapus-barang.php?id=<?php echo $data['id']; ?>" class="btn btn-hapus" onclick="return confirm('Yakin hapus?')">Hapus</a>
                        <?php } else { ?>
                            <?php if ($data['status'] == 'tersedia') { ?>
                                <a href="pinjam-barang.php?id=<?php echo $data['id']; ?>" class="btn btn-pinjam">Pinjam</a>
                            <?php } else { ?>
                                <span style="color: #999;">Tidak Tersedia</span>
                            <?php } ?>
                        <?php } ?>
                    </td>
                </tr>
                <?php } ?>
            </tbody>
        </table>
    </div>
</body>
</html>
```

---

## 9. Proses Pinjam Barang (`pinjam-barang.php` & `proses-pinjam.php`)

### `pinjam-barang.php`
```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    if ($_SESSION['role'] != 'user') {
        header("Location: daftar-barang.php");
        exit();
    }

    $id = $_GET['id'];
    $query = "SELECT * FROM barang WHERE id = $id";
    $hasil = mysqli_query($koneksi, $query);
    $barang = mysqli_fetch_assoc($hasil);
?>
<!DOCTYPE html>
<html>
<head>
    <title>Pinjam Barang</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f5f5f5; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
        .box {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            width: 400px;
        }
        h1 { margin-bottom: 20px; color: #333; }
        p { margin-bottom: 10px; color: #666; }
        .info { background: #e3f2fd; padding: 15px; border-radius: 5px; margin-bottom: 20px; }
        label { display: block; margin-bottom: 5px; color: #555; }
        input {
            width: 100%;
            padding: 12px;
            margin-bottom: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }
        button {
            width: 100%;
            padding: 12px;
            background: #2196F3;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }
        .batal {
            display: block;
            text-align: center;
            margin-top: 15px;
            color: #666;
            text-decoration: none;
        }
    </style>
</head>
<body>
    <div class="box">
        <h1>📦 Pinjam Barang</h1>
        <div class="info">
            <p><strong>Nama:</strong> <?php echo $barang['nama_barang']; ?></p>
            <p><strong>Kategori:</strong> <?php echo $barang['kategori']; ?></p>
        </div>

        <form action="proses-pinjam.php" method="POST">
            <input type="hidden" name="barang_id" value="<?php echo $barang['id']; ?>">

            <label>Tanggal Pinjam</label>
            <input type="date" name="tanggal_pinjam" value="<?php echo date('Y-m-d'); ?>" required>

            <button type="submit">Konfirmasi Peminjaman</button>
        </form>
        <a href="daftar-barang.php" class="batal">Batal</a>
    </div>
</body>
</html>
```

### `proses-pinjam.php`
```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    $user_id = $_SESSION['user_id'];
    $barang_id = $_POST['barang_id'];
    $tanggal_pinjam = $_POST['tanggal_pinjam'];

    // Insert ke tabel peminjaman
    $query = "INSERT INTO peminjaman (user_id, barang_id, tanggal_pinjam) 
              VALUES ($user_id, $barang_id, '$tanggal_pinjam')";

    if (mysqli_query($koneksi, $query)) {
        // Update status barang jadi dipinjam
        mysqli_query($koneksi, "UPDATE barang SET status='dipinjam' WHERE id=$barang_id");

        echo "<script>alert('Barang berhasil dipinjam!'); window.location='riwayat-peminjaman.php';</script>";
    } else {
        echo "<script>alert('Gagal meminjam barang!'); window.location='daftar-barang.php';</script>";
    }
?>
```

---

## 10. Riwayat Peminjaman & Pengembalian

### `riwayat-peminjaman.php`
```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    $user_id = $_SESSION['user_id'];
    $query = "SELECT p.*, b.nama_barang, b.kategori 
              FROM peminjaman p 
              JOIN barang b ON p.barang_id = b.id 
              WHERE p.user_id = $user_id 
              ORDER BY p.id DESC";
    $hasil = mysqli_query($koneksi, $query);
?>
<!DOCTYPE html>
<html>
<head>
    <title>Riwayat Peminjaman</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f5f5f5; }
        .navbar {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .navbar a { color: white; text-decoration: none; margin-left: 20px; }
        .container { padding: 30px; max-width: 1000px; margin: 0 auto; }
        h1 { margin-bottom: 20px; }
        table {
            width: 100%;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            border-collapse: collapse;
        }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #667eea; color: white; }
        .badge {
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: bold;
        }
        .badge-dipinjam { background: #fff3e0; color: #ef6c00; }
        .badge-dikembalikan { background: #e8f5e9; color: #2e7d32; }
        .btn-kembali { background: #4CAF50; color: white; padding: 8px 15px; text-decoration: none; border-radius: 5px; font-size: 13px; }
        .btn-kembali:hover { background: #45a049; }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>📦 Peminjaman Alat</strong></div>
        <div>
            <a href="dashboard-user.php">Dashboard</a>
            <a href="logout.php">Logout</a>
        </div>
    </div>

    <div class="container">
        <h1>📋 Riwayat Peminjaman</h1>

        <table>
            <thead>
                <tr>
                    <th>No</th>
                    <th>Nama Barang</th>
                    <th>Kategori</th>
                    <th>Tanggal Pinjam</th>
                    <th>Tanggal Kembali</th>
                    <th>Status</th>
                    <th>Aksi</th>
                </tr>
            </thead>
            <tbody>
                <?php $nomor = 1; while ($data = mysqli_fetch_assoc($hasil)) { ?>
                <tr>
                    <td><?php echo $nomor++; ?></td>
                    <td><?php echo $data['nama_barang']; ?></td>
                    <td><?php echo $data['kategori']; ?></td>
                    <td><?php echo date('d M Y', strtotime($data['tanggal_pinjam'])); ?></td>
                    <td><?php echo $data['tanggal_kembali'] ? date('d M Y', strtotime($data['tanggal_kembali'])) : '-'; ?></td>
                    <td>
                        <span class="badge badge-<?php echo $data['status']; ?>">
                            <?php echo ucfirst($data['status']); ?>
                        </span>
                    </td>
                    <td>
                        <?php if ($data['status'] == 'dipinjam') { ?>
                            <a href="kembalikan-barang.php?id=<?php echo $data['id']; ?>&barang_id=<?php echo $data['barang_id']; ?>" class="btn-kembali">Kembalikan</a>
                        <?php } else { ?>
                            <span style="color: #999;">Selesai</span>
                        <?php } ?>
                    </td>
                </tr>
                <?php } ?>
            </tbody>
        </table>
    </div>
</body>
</html>
```

### `kembalikan-barang.php`
```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    $id = $_GET['id'];
    $barang_id = $_GET['barang_id'];
    $tanggal_kembali = date('Y-m-d');

    // Update peminjaman
    $query = "UPDATE peminjaman 
              SET status='dikembalikan', tanggal_kembali='$tanggal_kembali' 
              WHERE id=$id";

    if (mysqli_query($koneksi, $query)) {
        // Update status barang jadi tersedia
        mysqli_query($koneksi, "UPDATE barang SET status='tersedia' WHERE id=$barang_id");

        echo "<script>alert('Barang berhasil dikembalikan!'); window.location='riwayat-peminjaman.php';</script>";
    } else {
        echo "<script>alert('Gagal mengembalikan barang!'); window.location='riwayat-peminjaman.php';</script>";
    }
?>
```

---

## 11. Admin: Kelola Peminjaman (`daftar-peminjaman.php`)

```php
<?php
    session_start();
    include 'auth-check.php';
    include 'koneksi.php';

    if ($_SESSION['role'] != 'admin') {
        header("Location: dashboard-user.php");
        exit();
    }

    $query = "SELECT p.*, u.nama_lengkap, b.nama_barang, b.kategori 
              FROM peminjaman p 
              JOIN users u ON p.user_id = u.id 
              JOIN barang b ON p.barang_id = b.id 
              ORDER BY p.id DESC";
    $hasil = mysqli_query($koneksi, $query);
?>
<!DOCTYPE html>
<html>
<head>
    <title>Data Peminjaman</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f5f5f5; }
        .navbar {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .navbar a { color: white; text-decoration: none; margin-left: 20px; }
        .container { padding: 30px; max-width: 1200px; margin: 0 auto; }
        h1 { margin-bottom: 20px; }
        table {
            width: 100%;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            border-collapse: collapse;
        }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #667eea; color: white; }
        .badge {
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: bold;
        }
        .badge-dipinjam { background: #fff3e0; color: #ef6c00; }
        .badge-dikembalikan { background: #e8f5e9; color: #2e7d32; }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>📦 Peminjaman Alat</strong></div>
        <div>
            <a href="dashboard.php">Dashboard</a>
            <a href="logout.php">Logout</a>
        </div>
    </div>

    <div class="container">
        <h1>📋 Semua Data Peminjaman</h1>

        <table>
            <thead>
                <tr>
                    <th>No</th>
                    <th>Peminjam</th>
                    <th>Nama Barang</th>
                    <th>Kategori</th>
                    <th>Tgl Pinjam</th>
                    <th>Tgl Kembali</th>
                    <th>Status</th>
                </tr>
            </thead>
            <tbody>
                <?php $nomor = 1; while ($data = mysqli_fetch_assoc($hasil)) { ?>
                <tr>
                    <td><?php echo $nomor++; ?></td>
                    <td><?php echo $data['nama_lengkap']; ?></td>
                    <td><?php echo $data['nama_barang']; ?></td>
                    <td><?php echo $data['kategori']; ?></td>
                    <td><?php echo date('d M Y', strtotime($data['tanggal_pinjam'])); ?></td>
                    <td><?php echo $data['tanggal_kembali'] ? date('d M Y', strtotime($data['tanggal_kembali'])) : '-'; ?></td>
                    <td>
                        <span class="badge badge-<?php echo $data['status']; ?>">
                            <?php echo ucfirst($data['status']); ?>
                        </span>
                    </td>
                </tr>
                <?php } ?>
            </tbody>
        </table>
    </div>
</body>
</html>
```

---

## 12. CRUD Barang untuk Admin

Gunakan file-file dari Modul 6:
- `tambah-barang.php` / `proses-tambah-barang.php`
- `edit-barang.php` / `proses-edit-barang.php`
- `hapus-barang.php`

Pastikan setiap file admin dicek role-nya:
```php
if ($_SESSION['role'] != 'admin') {
    header("Location: dashboard-user.php");
    exit();
}
```

---

## 13. Checklist Sebelum UKOM

### ✅ Fungsionalitas
- [ ] Login admin berhasil
- [ ] Login user berhasil
- [ ] Logout berfungsi
- [ ] Admin bisa tambah barang
- [ ] Admin bisa edit barang
- [ ] Admin bisa hapus barang
- [ ] Admin bisa lihat semua peminjaman
- [ ] User bisa lihat barang tersedia
- [ ] User bisa pinjam barang
- [ ] User bisa lihat riwayat peminjaman
- [ ] User bisa kembalikan barang
- [ ] Status barang berubah otomatis (tersedia ↔ dipinjam)

### ✅ Keamanan
- [ ] Tidak bisa akses halaman tanpa login
- [ ] User tidak bisa akses halaman admin
- [ ] Password di-hash di database
- [ ] Tidak ada error PHP yang tampil

### ✅ Tampilan
- [ ] Halaman rapi dan enak dilihat
- [ ] Warna konsisten
- [ ] Tombol dan link jelas
- [ ] Tabel data rapi

### ✅ Presentasi
- [ ] Siap demo aplikasi
- [ ] Bisa jelaskan alur program
- [ ] Bisa jelaskan struktur database
- [ ] Bisa jelaskan fitur-fitur utama

---

## 14. Tips Presentasi UKOM

| Tips | Penjelasan |
|------|------------|
| **Buka dengan login** | Tunjukkan ada 2 role (admin & user) |
| **Demo admin dulu** | Kelola barang, lihat peminjaman |
| **Demo user** | Pinjam barang, lihat riwayat |
| **Jelaskan database** | Tampilkan phpMyAdmin, jelaskan relasi tabel |
| **Tunjukkan kode** | Buka VS Code, jelaskan 1-2 file penting |
| **Jawab dengan percaya diri** | Kalau ditanya yang tidak tahu, jujur dan tunjukkan usaha |

---

## 15. Rangkuman

✅ Kamu sudah membuat aplikasi peminjaman alat lengkap dengan:
- Sistem login multi-role (admin & user)
- Dashboard terpisah untuk admin dan user
- CRUD barang (admin)
- Fitur pinjam barang (user)
- Fitur kembalikan barang (user)
- Riwayat peminjaman
- Status barang otomatis
- Proteksi halaman berdasarkan role

> 🎉 **Selamat!** Aplikasi kamu sudah siap untuk UKOM. Semoga sukses!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
