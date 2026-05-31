# Modul 7: Authentication — Sistem Login & Hak Akses

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu bisa membuat sistem login yang aman, mengatur siapa yang boleh akses halaman apa, dan memastikan data user tetap terlindungi. Ini adalah fitur wajib untuk aplikasi peminjaman alat.

---

## 1. Apa itu Authentication?

Authentication itu proses **membuktikan identitas** user.

> **Authentication = Memastikan "kamu benar-benar kamu"**

Sama kayak saat masuk gedung: kamu harus tunjukkan kartu identitas (username) dan kata sandi (password) ke satpam. Kalau cocok, baru boleh masuk.

### Kenapa Authentication Penting?

| Tanpa Login | Dengan Login |
|-------------|--------------|
| Semua orang bisa akses semua halaman | Hanya user terdaftar yang bisa masuk |
| Tidak tahu siapa yang pakai aplikasi | Setiap aksi bisa dilacak ke user |
| Admin dan user punya hak sama | Admin bisa kelola data, user hanya pinjam |
| Data tidak aman | Data dilindungi |

---

## 2. Konsep Session di PHP

Session itu seperti **kartu masuk** yang diberikan saat login. Kartu ini disimpan di server dan berlaku selama user masih aktif di website.

### Analogi Session:

```
User login → Server buatkan "kartu session" → Simpan di server
User buka halaman lain → Server cek "kartu session" → Kalau valid, izinkan akses
User logout → Server hapus "kartu session" → Akses ditolak
```

### Cara Kerja Session di PHP:

```php
<?php
    // WAJIB di awal file, sebelum output HTML apa pun
    session_start();

    // Menyimpan data ke session
    $_SESSION['nama'] = 'Budi';
    $_SESSION['role'] = 'admin';

    // Mengambil data dari session
    echo $_SESSION['nama'];   // Output: Budi

    // Menghapus session (logout)
    session_destroy();
?>
```

> ⚠️ **PENTING:** `session_start()` HARUS dipanggil di AWAL file, sebelum ada spasi, enter, atau output HTML apa pun!

---

## 3. Membuat Sistem Login Lengkap

### A. Struktur Database (Sudah Dibuat di Modul 5)

Pastikan tabel `users` sudah ada:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    nama_lengkap VARCHAR(100) NOT NULL,
    role ENUM('admin', 'user') DEFAULT 'user'
);
```

### B. Menambah User dengan Password Aman (Hash)

**Jangan pernah** menyimpan password dalam bentuk teks biasa! Gunakan `password_hash()`:

```php
<?php
    include 'koneksi.php';

    $username = 'admin';
    $password_plain = 'admin123';  // Password asli

    // Ubah password jadi kode rahasia (hash)
    $password_hash = password_hash($password_plain, PASSWORD_DEFAULT);

    // Simpan ke database
    $query = "INSERT INTO users (username, password, nama_lengkap, role) 
              VALUES ('$username', '$password_hash', 'Administrator', 'admin')";
    mysqli_query($koneksi, $query);

    echo "User berhasil dibuat!";
?>
```

> 💡 **`password_hash()`** mengubah password jadi kode acak yang tidak bisa dibalik. Kalau database bocor, hacker tidak bisa tahu password asli.

### C. Halaman Login (`login.php`)

```php
<?php
    session_start();

    // Kalau sudah login, redirect ke dashboard
    if (isset($_SESSION['user_id'])) {
        header("Location: dashboard.php");
        exit();
    }
?>
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        .login-box {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            width: 350px;
        }
        h1 { text-align: center; color: #333; margin-bottom: 10px; }
        p.subtitle { text-align: center; color: #666; margin-bottom: 30px; }
        label { display: block; margin-bottom: 5px; color: #555; font-size: 14px; }
        input {
            width: 100%;
            padding: 12px;
            margin-bottom: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-sizing: border-box;
        }
        button {
            width: 100%;
            padding: 12px;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }
        button:hover { background: #5a67d8; }
        .error {
            background: #fee;
            color: #c33;
            padding: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="login-box">
        <h1>🔐 Login</h1>
        <p class="subtitle">Aplikasi Peminjaman Alat</p>

        <?php
            // Tampilkan pesan error kalau ada
            if (isset($_SESSION['error'])) {
                echo '<div class="error">' . $_SESSION['error'] . '</div>';
                unset($_SESSION['error']);
            }
        ?>

        <form action="proses-login.php" method="POST">
            <label>Username</label>
            <input type="text" name="username" placeholder="Ketik username" required autofocus>

            <label>Password</label>
            <input type="password" name="password" placeholder="Ketik password" required>

            <button type="submit">Masuk</button>
        </form>
    </div>
</body>
</html>
```

### D. Proses Login (`proses-login.php`)

```php
<?php
    session_start();
    include 'koneksi.php';

    // Ambil data dari form
    $username = mysqli_real_escape_string($koneksi, $_POST['username']);
    $password = $_POST['password'];

    // Cari user di database
    $query = "SELECT * FROM users WHERE username = '$username'";
    $hasil = mysqli_query($koneksi, $query);
    $user = mysqli_fetch_assoc($hasil);

    // Cek apakah user ditemukan
    if ($user) {
        // Cek password (bandingkan teks biasa dengan hash di database)
        if (password_verify($password, $user['password'])) {
            // Password benar! Buat session
            $_SESSION['user_id'] = $user['id'];
            $_SESSION['username'] = $user['username'];
            $_SESSION['nama_lengkap'] = $user['nama_lengkap'];
            $_SESSION['role'] = $user['role'];

            // Redirect ke dashboard
            header("Location: dashboard.php");
            exit();
        } else {
            // Password salah
            $_SESSION['error'] = "Password salah!";
            header("Location: login.php");
            exit();
        }
    } else {
        // User tidak ditemukan
        $_SESSION['error'] = "Username tidak ditemukan!";
        header("Location: login.php");
        exit();
    }
?>
```

> 💡 **`password_verify()`** membandingkan password yang diketik user dengan hash di database. Hasilnya `true` kalau cocok, `false` kalau tidak.

---

## 4. Halaman Dashboard Setelah Login

### Dashboard Admin (`dashboard.php`)

```php
<?php
    session_start();

    // Cek apakah sudah login
    if (!isset($_SESSION['user_id'])) {
        header("Location: login.php");
        exit();
    }

    // Cek apakah role-nya admin
    if ($_SESSION['role'] != 'admin') {
        header("Location: dashboard-user.php");
        exit();
    }
?>
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard Admin</title>
    <style>
        body { font-family: Arial; margin: 0; background: #f5f5f5; }
        .navbar {
            background: #333;
            color: white;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .navbar a { color: white; text-decoration: none; margin-left: 20px; }
        .navbar a:hover { text-decoration: underline; }
        .container { padding: 30px; }
        .welcome {
            background: white;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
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
            transition: transform 0.2s;
        }
        .menu-card:hover { transform: translateY(-5px); box-shadow: 0 5px 20px rgba(0,0,0,0.1); }
        .menu-card h3 { margin-top: 0; color: #667eea; }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>📦 Peminjaman Alat</strong></div>
        <div>
            <span>Halo, <?php echo $_SESSION['nama_lengkap']; ?> (Admin)</span>
            <a href="logout.php">Logout</a>
        </div>
    </div>

    <div class="container">
        <div class="welcome">
            <h1>Selamat Datang, <?php echo $_SESSION['nama_lengkap']; ?>! 👋</h1>
            <p>Ini adalah panel admin. Kamu bisa mengelola barang, user, dan melihat semua peminjaman.</p>
        </div>

        <div class="menu-grid">
            <a href="daftar-barang.php" class="menu-card">
                <h3>📦 Kelola Barang</h3>
                <p>Tambah, edit, dan hapus data barang</p>
            </a>
            <a href="daftar-user.php" class="menu-card">
                <h3>👥 Kelola User</h3>
                <p>Lihat dan kelola data pengguna</p>
            </a>
            <a href="daftar-peminjaman.php" class="menu-card">
                <h3>📋 Semua Peminjaman</h3>
                <p>Lihat dan konfirmasi peminjaman</p>
            </a>
        </div>
    </div>
</body>
</html>
```

---

## 5. Logout — Menghapus Session

### File: `logout.php`

```php
<?php
    session_start();

    // Hapus semua data session
    session_unset();

    // Hancurkan session
    session_destroy();

    // Redirect ke login
    header("Location: login.php");
    exit();
?>
```

---

## 6. Proteksi Halaman — Cek Login di Setiap Halaman

Setiap halaman yang butuh login WAJIB dicek di awal:

```php
<?php
    session_start();

    // Kalau belum login, tendang ke halaman login
    if (!isset($_SESSION['user_id'])) {
        header("Location: login.php");
        exit();
    }
?>
```

### Proteksi Berdasarkan Role

```php
<?php
    session_start();

    // Cek login
    if (!isset($_SESSION['user_id'])) {
        header("Location: login.php");
        exit();
    }

    // Cek role (contoh: halaman khusus admin)
    if ($_SESSION['role'] != 'admin') {
        echo "<h1>🚫 Akses Ditolak!</h1>";
        echo "<p>Kamu tidak punya izin untuk mengakses halaman ini.</p>";
        echo '<a href="dashboard.php">Kembali ke Dashboard</a>';
        exit();
    }
?>
```

---

## 7. File Auth Helper — Memudahkan Proteksi

Untuk menghindari copy-paste kode proteksi di setiap file, buat file helper:

### File: `auth-check.php`

```php
<?php
    // Cek apakah sudah login
    if (!isset($_SESSION['user_id'])) {
        header("Location: login.php");
        exit();
    }
?>
```

### Cara Pakai di Halaman Lain:

```php
<?php
    session_start();
    include 'auth-check.php';  // Cek login
    include 'koneksi.php';
?>
```

---

## 8. Struktur Folder yang Rapi

```
htdocs/
├── peminjaman-alat/           ← Folder utama project
│   ├── koneksi.php            ← Koneksi database
│   ├── auth-check.php         ← Cek login
│   ├── login.php              ← Halaman login
│   ├── proses-login.php       ← Proses login
│   ├── logout.php             ← Proses logout
│   ├── dashboard.php          ← Dashboard admin
│   ├── dashboard-user.php     ← Dashboard user biasa
│   ├── daftar-barang.php      ← Tampil barang
│   ├── tambah-barang.php      ← Form tambah barang
│   ├── proses-tambah-barang.php
│   ├── edit-barang.php
│   ├── proses-edit-barang.php
│   ├── hapus-barang.php
│   ├── daftar-user.php
│   ├── daftar-peminjaman.php
│   ├── css/
│   │   └── style.css          ← File CSS terpisah
│   └── assets/
│       └── (gambar, icon, dll)
```

---

## 9. Coba Praktik Yuk!

### Latihan 1: Buat User dengan Password Hash
1. Buat file `buat-user.php`
2. Gunakan `password_hash()` untuk membuat user admin dan 2 user biasa
3. Cek di phpMyAdmin, kolom password harus berisi kode acak (hash)

### Latihan 2: Sistem Login Lengkap
1. Buat `login.php` dan `proses-login.php`
2. Test login dengan username dan password yang benar
3. Test login dengan password yang salah (harus muncul error)
4. Test login dengan username yang tidak ada (harus muncul error)

### Latihan 3: Dashboard Terpisah
1. Buat `dashboard.php` untuk admin
2. Buat `dashboard-user.php` untuk user biasa
3. Cek: kalau admin login, masuk ke dashboard admin
4. Cek: kalau user biasa login, masuk ke dashboard user

### Latihan 4: Proteksi Halaman
1. Coba buka `dashboard.php` langsung tanpa login
2. Harus redirect ke `login.php`
3. Setelah login, coba buka halaman admin sebagai user biasa
4. Harus muncul "Akses Ditolak"

### Latihan 5: Logout
1. Klik logout
2. Coba kembali ke dashboard dengan tombol browser back
3. Harus redirect ke login lagi (session sudah dihapus)

---

## 10. Tips Keamanan Login

| Tips | Penjelasan |
|------|------------|
| **Selalu hash password** | Jangan simpan password teks biasa di database |
| **Gunakan `password_verify()`** | Jangan bandingkan password dengan `==` |
| **Session di awal file** | `session_start()` harus paling pertama |
| **Exit setelah header** | Selalu `exit()` setelah `header("Location:...")` |
| **Hapus session saat logout** | Gunakan `session_unset()` dan `session_destroy()` |
| **Batasi percobaan login** | Tambahkan counter untuk mencegah brute force |
| **Gunakan HTTPS** | Kalau deploy ke internet, pakai SSL/HTTPS |

---

## 11. Rangkuman

✅ Kamu sudah belajar:
- Konsep session di PHP
- Membuat sistem login lengkap
- Password hash dengan `password_hash()` dan `password_verify()`
- Membuat halaman dashboard terpisah (admin vs user)
- Proteksi halaman dengan cek session
- Logout dan menghapus session
- Struktur folder yang rapi

> 🚀 **Siap?** Lanjut ke **Modul 8: Proyek Akhir — Aplikasi Peminjaman Alat Lengkap**!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
