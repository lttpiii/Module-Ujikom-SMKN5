# Modul 4: PHP Dasar — Otak di Balik Website

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu bisa menulis kode PHP sederhana. Kamu paham variabel, kondisi, perulangan, dan cara PHP menangani data dari form HTML. Ini adalah fondasi untuk membuat aplikasi yang BISA BERPIKIR.

---

## 1. Apa itu PHP?

PHP itu singkatan dari **PHP: Hypertext Preprocessor**.

> **PHP = Otak yang mengatur cara kerja website**

Kalau HTML itu **kerangka rumah** dan CSS itu **cat & dekorasi**, maka PHP itu **listrik, air, dan sistem pintu otomatis** yang membuat rumah bisa "hidup" dan berfungsi.

### Apa yang Bisa Dilakukan PHP?
- ✅ Menerima data dari form (nama, password, dll)
- ✅ Memproses data (cek password benar atau salah)
- ✅ Menyimpan data ke database
- ✅ Menampilkan data dari database ke halaman web
- ✅ Membuat halaman berubah-ubah sesuai kondisi

### Apa yang TIDAK Bisa Dilakukan PHP?
- ❌ Mengubah tampilan langsung (itu tugas CSS)
- ❌ Membuat kerangka halaman (itu tugas HTML)
- ❌ Berjalan tanpa server (butuh XAMPP!)

---

## 2. Cara Menulis Kode PHP

### File PHP
File PHP disimpan dengan ekstensi `.php`, bukan `.html`.

Contoh: `index.php`, `login.php`, `proses.php`

### Tag PHP
Kode PHP ditulis di dalam tag khusus:

```php
<?php
    // Kode PHP ditulis di sini
?>
```

### Menggabungkan PHP dengan HTML
PHP bisa dicampur dengan HTML dalam 1 file:

```php
<!DOCTYPE html>
<html>
<head>
    <title>Contoh PHP</title>
</head>
<body>
    <h1>
        <?php
            echo "Halo, ini dari PHP!";
        ?>
    </h1>
</body>
</html>
```

> 💡 **Cara kerja:** Server membaca file dari atas ke bawah. Kalau ketemu `<?php ?>`, server akan **mengeksekusi** kode PHP. Hasilnya digabung dengan HTML, lalu dikirim ke browser.

---

## 3. Menampilkan Teks (`echo`)

`echo` adalah perintah untuk **menampilkan teks** ke layar.

```php
<?php
    echo "Halo Dunia!";
    echo '<br>';           // Menampilkan tag HTML
    echo "Selamat belajar PHP";
?>
```

**Hasil di browser:**
```
Halo Dunia!
Selamat belajar PHP
```

> 💡 **Tips:** Bisa pakai tanda petik ganda `"` atau petik tunggal `'`. Bedanya nanti akan dipelajari.

---

## 4. Variabel — Menyimpan Data

Variabel itu seperti **kotak penyimpanan** yang bisa diisi data.

### Cara Membuat Variabel di PHP
- Diawali dengan tanda `$`
- Nama boleh huruf, angka, garis bawah `_`
- Tidak boleh diawali angka
- Bersifat **case-sensitive** (`$nama` dan `$Nama` beda!)

```php
<?php
    $nama = "Budi";           // Teks (string)
    $umur = 20;              // Angka (integer)
    $nilai = 85.5;           // Angka desimal (float)
    $lulus = true;           // Benar/Salah (boolean)

    echo "Nama saya: " . $nama . "<br>";
    echo "Umur saya: " . $umur . " tahun<br>";
    echo "Nilai saya: " . $nilai . "<br>";
?>
```

**Hasil:**
```
Nama saya: Budi
Umur saya: 20 tahun
Nilai saya: 85.5
```

> 💡 **Tanda Titik (`.`)** digunakan untuk menggabungkan teks dengan variabel. Ini namanya **concatenation** (penggabungan).

---

## 5. Tipe Data di PHP

| Tipe Data | Penjelasan | Contoh |
|-----------|------------|--------|
| **String** | Teks / Kalimat | `"Halo"`, `'Dunia'` |
| **Integer** | Angka bulat | `20`, `100`, `-5` |
| **Float** | Angka desimal | `3.14`, `85.5` |
| **Boolean** | Benar / Salah | `true`, `false` |
| **Array** | Kumpulan data | `['apel', 'jeruk', 'mangga']` |
| **NULL** | Tidak ada nilai | `NULL` |

---

## 6. Operator — Melakukan Perhitungan

### Operator Aritmatika (Matematika)

```php
<?php
    $a = 10;
    $b = 3;

    echo $a + $b;   // 13 (tambah)
    echo $a - $b;   // 7 (kurang)
    echo $a * $b;   // 30 (kali)
    echo $a / $b;   // 3.33 (bagi)
    echo $a % $b;   // 1 (sisa bagi / modulo)
?>
```

### Operator Perbandingan (Membandingkan)

```php
<?php
    $a = 10;
    $b = 5;

    var_dump($a == $b);   // false (sama dengan)
    var_dump($a != $b);   // true (tidak sama dengan)
    var_dump($a > $b);    // true (lebih besar)
    var_dump($a < $b);    // false (lebih kecil)
    var_dump($a >= $b);   // true (lebih besar sama dengan)
?>
```

> 💡 **`var_dump()`** digunakan untuk melihat isi dan tipe data. Berguna untuk debugging (mencari kesalahan).

---

## 7. Kondisi (if / else) — Membuat Keputusan

Kondisi itu seperti **pertanyaan logika**. Kalau jawabannya benar, lakukan A. Kalau salah, lakukan B.

### Struktur Dasar:

```php
<?php
    $nilai = 75;

    if ($nilai >= 80) {
        echo "Nilai A — Luar biasa!";
    } elseif ($nilai >= 70) {
        echo "Nilai B — Bagus!";
    } elseif ($nilai >= 60) {
        echo "Nilai C — Cukup";
    } else {
        echo "Nilai D — Perlu belajar lagi";
    }
?>
```

**Hasil:** `Nilai B — Bagus!`

### Penjelasan:

| Bagian | Fungsi |
|--------|--------|
| `if` | Cek kondisi pertama. Kalau benar, jalankan kode di dalamnya |
| `elseif` | Cek kondisi kedua (kalau `if` pertama salah) |
| `else` | Jalankan kalau SEMUA kondisi di atas salah |

### Contoh: Cek Login Sederhana

```php
<?php
    $username = "admin";
    $password = "12345";

    if ($username == "admin" && $password == "12345") {
        echo "Login berhasil! Selamat datang, Admin.";
    } else {
        echo "Login gagal! Username atau password salah.";
    }
?>
```

> 💡 **Operator `&&`** artinya "DAN". Kedua kondisi harus benar.

---

## 8. Perulangan (Loop) — Mengulang Perintah

### Perulangan `for` — Ketika Jumlah Pengulangan Diketahui

```php
<?php
    for ($i = 1; $i <= 5; $i++) {
        echo "Perulangan ke-" . $i . "<br>";
    }
?>
```

**Hasil:**
```
Perulangan ke-1
Perulangan ke-2
Perulangan ke-3
Perulangan ke-4
Perulangan ke-5
```

### Penjelasan `for`:

```php
for (mulai; kondisi; perubahan) {
    // Kode yang diulang
}
```

| Bagian | Fungsi |
|--------|--------|
| `$i = 1` | Mulai dari angka 1 |
| `$i <= 5` | Ulang selama $i masih kurang dari atau sama dengan 5 |
| `$i++` | Tambah 1 setiap selesai 1 kali perulangan |

### Perulangan `foreach` — Untuk Array (Sangat Penting!)

```php
<?php
    $buah = ["Apel", "Jeruk", "Mangga", "Pisang"];

    foreach ($buah as $item) {
        echo "Saya suka " . $item . "<br>";
    }
?>
```

**Hasil:**
```
Saya suka Apel
Saya suka Jeruk
Saya suka Mangga
Saya suka Pisang
```

> 💡 **`foreach`** akan mengambil data dari array satu per satu, lalu memprosesnya. Ini sangat berguna untuk menampilkan data dari database (nanti dipelajari di Modul 6).

---

## 9. Array — Kumpulan Data

Array itu seperti **daftar belanjaan** — bisa menyimpan banyak data dalam 1 variabel.

### Array Biasa (Indexed Array)

```php
<?php
    $nama_barang = ["Proyektor", "Speaker", "Kabel HDMI", "Mic"];

    echo $nama_barang[0];   // Proyektor (indeks mulai dari 0!)
    echo $nama_barang[1];   // Speaker
    echo $nama_barang[2];   // Kabel HDMI
?>
```

> ⚠️ **Catatan Penting:** Indeks array di PHP mulai dari **0**, bukan 1!

### Array Asosiatif (Pakai Nama Kunci)

```php
<?php
    $barang = [
        "nama" => "Proyektor Epson",
        "kategori" => "Elektronik",
        "status" => "Tersedia"
    ];

    echo $barang["nama"];      // Proyektor Epson
    echo $barang["status"];    // Tersedia
?>
```

> 💡 **Array asosiatif** itu seperti kamus / dictionary. Setiap data punya "kunci" (nama), bukan cuma nomor.

---

## 10. Menerima Data dari Form HTML

Ini adalah **skill paling penting** dalam PHP. Tanpa ini, aplikasi tidak bisa menerima input dari user.

### Metode `POST` vs `GET`

| Metode | Cara Kirim | Kelebihan | Kekurangan | Kapan Dipakai |
|--------|------------|-----------|------------|---------------|
| **POST** | Dikirim tersembunyi | Aman, data tidak terlihat | Tidak bisa di-bookmark | Login, form sensitif |
| **GET** | Dikirim lewat URL | Bisa di-bookmark, mudah debug | Data terlihat di URL | Pencarian, filter |

### Cara Menerima Data POST

**File HTML (`form.html`):**
```html
<form action="proses.php" method="POST">
    <input type="text" name="nama" placeholder="Nama">
    <input type="number" name="umur" placeholder="Umur">
    <button type="submit">Kirim</button>
</form>
```

**File PHP (`proses.php`):**
```php
<?php
    // Ambil data dari form
    $nama = $_POST["nama"];
    $umur = $_POST["umur"];

    echo "Halo, " . $nama . "!<br>";
    echo "Umur kamu " . $umur . " tahun.";
?>
```

> 💡 **`$_POST`** adalah variabel khusus PHP yang menyimpan data yang dikirim lewat metode POST. Isi dalam kurung siku `[]` harus SAMA PERSIS dengan atribut `name` di form HTML.

---

## 11. Contoh Lengkap: Proses Login

**File: `login.html`**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
</head>
<body>
    <h1>Halaman Login</h1>
    <form action="proses-login.php" method="POST">
        <label>Username:</label>
        <input type="text" name="username" required><br><br>

        <label>Password:</label>
        <input type="password" name="password" required><br><br>

        <button type="submit">Login</button>
    </form>
</body>
</html>
```

**File: `proses-login.php`**
```php
<?php
    // Ambil data dari form
    $username = $_POST["username"];
    $password = $_POST["password"];

    // Data yang benar (sementara, nanti dari database)
    $username_benar = "admin";
    $password_benar = "123456";

    // Cek apakah data cocok
    if ($username == $username_benar && $password == $password_benar) {
        echo "<h1>Selamat datang, " . $username . "!</h1>";
        echo "<p>Login berhasil.</p>";
    } else {
        echo "<h1>Login Gagal!</h1>";
        echo "<p>Username atau password salah.</p>";
        echo '<a href="login.html">Coba lagi</a>';
    }
?>
```

---

## 12. Fungsi — Kode yang Bisa Dipakai Ulang

Fungsi itu seperti **resep masakan** yang sudah ditulis. Setiap kali butuh, tinggal panggil nama fungsinya.

### Membuat Fungsi

```php
<?php
    function sapa($nama) {
        echo "Halo, " . $nama . "! Selamat datang.<br>";
    }

    // Panggil fungsi
    sapa("Budi");
    sapa("Ani");
    sapa("Caca");
?>
```

**Hasil:**
```
Halo, Budi! Selamat datang.
Halo, Ani! Selamat datang.
Halo, Caca! Selamat datang.
```

### Fungsi dengan Return (Mengembalikan Nilai)

```php
<?php
    function tambah($a, $b) {
        $hasil = $a + $b;
        return $hasil;
    }

    $jumlah = tambah(5, 3);
    echo "5 + 3 = " . $jumlah;   // 5 + 3 = 8
?>
```

---

## 13. Coba Praktik Yuk!

### Latihan 1: Kalkulator Sederhana
Buat file `kalkulator.php`:
- Terima 2 angka dari form
- Tampilkan hasil penjumlahan, pengurangan, perkalian, dan pembagian

### Latihan 2: Cek Nilai
Buat file `cek-nilai.php`:
- Terima nilai dari form
- Tampilkan grade (A/B/C/D/E) berdasarkan rentang nilai

### Latihan 3: Daftar Belanja
Buat file `belanja.php`:
- Buat array berisi 5 nama barang
- Tampilkan menggunakan `foreach`
- Tambahkan nomor urut (1, 2, 3, dst)

### Latihan 4: Form Biodata
Buat file `biodata.html` dan `proses-biodata.php`:
- Form: nama, kelas, hobi, cita-cita
- PHP: tampilkan semua data dengan format yang rapi

---

## 14. Troubleshooting Error PHP

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `Parse error` | Salah syntax (titik koma, kurung) | Cek baris yang disebutkan, pastikan `;` dan `{}` lengkap |
| `Undefined variable` | Variabel belum dibuat | Pastikan variabel sudah dideklarasikan sebelum dipakai |
| `Undefined index` | Mengakses array yang tidak ada | Cek apakah key array benar |
| `500 Internal Server Error` | Kesalahan server | Cek error log di XAMPP, pastikan syntax benar |
| Halaman putih kosong | Error tapi tidak ditampilkan | Tambahkan `error_reporting(E_ALL);` di awal file |

---

## 15. Rangkuman

✅ Kamu sudah belajar:
- Cara menulis dan menjalankan kode PHP
- Variabel dan tipe data
- Operator aritmatika dan perbandingan
- Kondisi if/else/elseif
- Perulangan for dan foreach
- Array (indexed dan asosiatif)
- Menerima data dari form HTML (POST)
- Membuat fungsi

> 🚀 **Siap?** Lanjut ke **Modul 5: MySQL & Database — Menyimpan Data**!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
