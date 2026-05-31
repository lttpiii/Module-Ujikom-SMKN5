# Modul 2: HTML — Kerangka Aplikasi

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu bisa membuat halaman web sederhana dengan tulisan, tombol, form input, dan tabel. Ini adalah fondasi dari SEMUA halaman website.

---

## 1. Apa itu HTML?

HTML itu singkatan dari **HyperText Markup Language**.

Jangan bingung sama namanya yang panjang. Intinya sederhana:

> **HTML = Kerangka / Tulang punggung website**

Sama kayak kalau mau bangun rumah, pertama-tama kita pasang **tiang dan dinding** dulu. Baru nanti dicat, dipasang lampu, dll. HTML itu tiang dan dindingnya.

Tanpa HTML, website tidak punya bentuk.

---

## 2. Struktur Dasar HTML

Setiap file HTML punya **kerangka wajib** seperti ini:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Judul Halaman</title>
</head>
<body>
    <!-- Konten yang tampil di layar ditulis di sini -->
</body>
</html>
```

### Penjelasan Tiap Bagian:

| Bagian | Fungsi | Analogi |
|--------|--------|---------|
| `<!DOCTYPE html>` | Memberitahu browser: "Ini file HTML lho!" | Sampul depan buku |
| `<html>` | Membungkus seluruh kode HTML | Sampul buku |
| `<head>` | Tempat informasi tambahan (judul, setting) | Daftar isi / Info buku |
| `<title>` | Judul yang muncul di tab browser | Judul buku |
| `<body>` | Tempat semua konten yang TAMPIL di layar | Isi halaman buku |

> 💡 **Analogi:** Bayangkan HTML itu seperti buku. `<html>` = sampul buku, `<head>` = info di sampul belakang, `<body>` = isi cerita yang kamu baca.

---

## 3. Tag, Elemen, dan Atribut

### Apa itu Tag?
Tag adalah **perintah** dalam HTML. Ditulis dengan tanda `<` dan `>`.

Contoh: `<p>`, `<h1>`, `<div>`

Tag biasanya punya **pasangan**: tag pembuka dan tag penutup.

```html
<p>Ini adalah paragraf</p>
<!-- ↑ pembuka      ↑ penutup (ada garis miring) -->
```

### Apa itu Elemen?
Elemen = Tag pembuka + Isi + Tag penutup

```html
<h1>Selamat Datang</h1>
<!-- └─────── elemen h1 ───────┘ -->
```

### Apa itu Atribut?
Atribut = Informasi tambahan di dalam tag pembuka.

```html
<a href="https://google.com">Klik ke Google</a>
<!--    ↑ atribut href (alamat tujuan)     -->
```

---

## 4. Elemen-elemen Penting yang Sering Dipakai

### A. Heading (Judul)
Untuk membuat judul. Ada 6 level, dari yang paling besar sampai paling kecil.

```html
<h1>Judul Utama (Paling Besar)</h1>
<h2>Judul Bab</h2>
<h3>Judul Sub Bab</h3>
<h4>Judul Kecil</h4>
<h5>Lebih Kecil</h5>
<h6>Paling Kecil</h6>
```

> 💡 **Tips:** `<h1>` cuma boleh 1 kali per halaman (untuk judul utama). `<h2>` - `<h6>` boleh banyak.

---

### B. Paragraf
Untuk menulis teks biasa.

```html
<p>Ini adalah sebuah paragraf. Paragraf bisa panjang dan berisi banyak kalimat.</p>
<p>Ini paragraf kedua. Paragraf baru akan turun ke baris bawah.</p>
```

---

### C. Link (Tautan)
Untuk membuat teks yang bisa diklik.

```html
<a href="https://google.com">Klik di sini untuk ke Google</a>
```

| Atribut | Fungsi |
|---------|--------|
| `href` | Alamat tujuan link |

---

### D. Gambar
Untuk menampilkan gambar.

```html
<img src="foto.jpg" alt="Deskripsi gambar" width="300">
```

| Atribut | Fungsi |
|---------|--------|
| `src` | Lokasi file gambar |
| `alt` | Teks alternatif kalau gambar tidak muncul |
| `width` | Lebar gambar (dalam pixel) |

> ⚠️ **Catatan:** Tag `<img>` tidak punya tag penutup!

---

### E. Div (Kotak / Container)
`<div>` itu seperti **kotak kosong** yang bisa diisi apa saja. Berguna untuk mengelompokkan elemen.

```html
<div>
    <h2>Bagian Login</h2>
    <p>Silakan masukkan data Anda</p>
</div>
```

---

### F. Break (Pindah Baris)
Untuk pindah ke baris baru.

```html
<p>Baris pertama<br>Baris kedua</p>
```

> ⚠️ **Catatan:** Tag `<br>` tidak punya tag penutup!

---

## 5. Form — Input Data dari Pengguna

Form adalah **elemen paling penting** untuk aplikasi peminjaman alat. Karena form itulah user bisa:
- Mengisi username & password (login)
- Mengetik nama barang
- Memilih tanggal peminjaman

### Struktur Dasar Form:

```html
<form action="proses.php" method="POST">
    <!-- Input-input ada di sini -->
</form>
```

| Atribut | Fungsi |
|---------|--------|
| `action` | File yang akan memproses data (nanti kita pakai PHP) |
| `method` | Cara mengirim data (`POST` = aman, `GET` = terlihat di URL) |

---

### Jenis-jenis Input Form:

#### 1. Input Teks (Text)
```html
<label>Nama Lengkap:</label>
<input type="text" name="nama" placeholder="Ketik nama di sini">
```

#### 2. Input Password
```html
<label>Password:</label>
<input type="password" name="password" placeholder="Ketik password">
```
> 💡 Tipe `password` akan menyembunyikan huruf yang diketik (jadi titik-titik)

#### 3. Input Email
```html
<label>Email:</label>
<input type="email" name="email" placeholder="email@contoh.com">
```

#### 4. Input Angka
```html
<label>Jumlah:</label>
<input type="number" name="jumlah" min="1" max="10">
```

#### 5. Input Tanggal
```html
<label>Tanggal Pinjam:</label>
<input type="date" name="tanggal">
```

#### 6. Textarea (Kotak Teks Besar)
```html
<label>Keterangan:</label>
<textarea name="keterangan" rows="4" cols="50" placeholder="Tulis keterangan di sini..."></textarea>
```

#### 7. Select / Dropdown (Pilihan)
```html
<label>Pilih Barang:</label>
<select name="barang">
    <option value="">-- Pilih --</option>
    <option value="proyektor">Proyektor</option>
    <option value="speaker">Speaker</option>
    <option value="kabel">Kabel HDMI</option>
</select>
```

#### 8. Tombol Submit
```html
<button type="submit">Kirim Data</button>
```

---

## 6. Tabel — Menampilkan Data dalam Bentuk Kotak

Tabel sangat penting untuk aplikasi peminjaman alat. Kita pakai tabel untuk:
- Menampilkan daftar barang
- Menampilkan daftar peminjaman

### Struktur Dasar Tabel:

```html
<table border="1">
    <thead>
        <tr>
            <th>No</th>
            <th>Nama Barang</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Proyektor</td>
            <td>Tersedia</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Speaker</td>
            <td>Dipinjam</td>
        </tr>
    </tbody>
</table>
```

### Penjelasan Tag Tabel:

| Tag | Fungsi | Analogi |
|-----|--------|---------|
| `<table>` | Membungkus seluruh tabel | Meja |
| `<thead>` | Bagian kepala tabel (judul kolom) | Kepala meja |
| `<tbody>` | Bagian isi tabel (data) | Badan meja |
| `<tr>` | Table Row = Baris | Baris horizontal |
| `<th>` | Table Header = Judul kolom | Judul di atas |
| `<td>` | Table Data = Isi sel | Kotak isi |

> 💡 **Analogi:** Bayangkan tabel seperti **Excel / Spreadsheet**. `<tr>` = baris ke samping, `<td>` = kotak di dalam baris.

---

## 7. Contoh Lengkap: Halaman Login

Ini adalah contoh halaman login sederhana yang akan sering kamu buat:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Halaman Login</title>
</head>
<body>
    <h1>Selamat Datang</h1>
    <p>Silakan login untuk melanjutkan</p>

    <form action="proses-login.php" method="POST">
        <div>
            <label>Username:</label><br>
            <input type="text" name="username" placeholder="Ketik username" required>
        </div>
        <br>
        <div>
            <label>Password:</label><br>
            <input type="password" name="password" placeholder="Ketik password" required>
        </div>
        <br>
        <button type="submit">Login</button>
    </form>
</body>
</html>
```

> ⚠️ **Catatan:** `required` artinya field tidak boleh kosong. Browser akan kasih peringatan kalau user tidak mengisi.

---

## 8. Contoh Lengkap: Daftar Barang

Ini contoh tabel daftar barang untuk aplikasi peminjaman:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Daftar Barang</title>
</head>
<body>
    <h1>Daftar Barang Tersedia</h1>

    <table border="1">
        <thead>
            <tr>
                <th>No</th>
                <th>Nama Barang</th>
                <th>Kategori</th>
                <th>Status</th>
                <th>Aksi</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>Proyektor Epson</td>
                <td>Elektronik</td>
                <td>Tersedia</td>
                <td><a href="#">Pinjam</a></td>
            </tr>
            <tr>
                <td>2</td>
                <td>Speaker Portable</td>
                <td>Audio</td>
                <td>Dipinjam</td>
                <td><a href="#">Pinjam</a></td>
            </tr>
            <tr>
                <td>3</td>
                <td>Kabel HDMI 5m</td>
                <td>Aksesoris</td>
                <td>Tersedia</td>
                <td><a href="#">Pinjam</a></td>
            </tr>
        </tbody>
    </table>
</body>
</html>
```

---

## 9. Coba Praktik Yuk!

### Latihan 1: Halaman Profil Sederhana
Buat file `profil.html` dengan konten:
- Judul utama: "Profil Saya"
- Paragraf: Nama, kelas, dan hobi kamu
- Gambar (bisa pakai gambar dari internet dengan URL)
- Link ke Instagram atau media sosial

### Latihan 2: Form Pendaftaran
Buat file `daftar.html` dengan form yang berisi:
- Input nama lengkap
- Input email
- Input password
- Select pilihan jurusan
- Tombol submit

### Latihan 3: Tabel Jadwal
Buat file `jadwal.html` dengan tabel:
- 5 kolom: No, Hari, Mata Pelajaran, Jam, Ruangan
- Isi minimal 3 baris data

---

## 10. Tips Menulis HTML yang Rapi

1. **Selalu tutup tag** — Jangan lupa tag penutup `</tag>`
2. **Indentasi (spasi di awal baris)** — Supaya mudah dibaca
3. **Kasih komentar** — Untuk catatan:
   ```html
   <!-- Ini adalah komentar, tidak tampil di browser -->
   ```
4. **Gunakan nama file yang jelas** — `login.html`, `daftar-barang.html`
5. **Simpan di folder yang rapi** — Jangan asal simpan di Desktop!

---

## 11. Rangkuman

✅ Kamu sudah belajar:
- Struktur dasar HTML
- Tag, elemen, dan atribut
- Heading, paragraf, link, gambar
- Form dan berbagai jenis input
- Tabel untuk menampilkan data
- Membuat halaman login dan daftar barang

> 🚀 **Siap?** Lanjut ke **Modul 3: CSS — Mempercantik Tampilan**!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
