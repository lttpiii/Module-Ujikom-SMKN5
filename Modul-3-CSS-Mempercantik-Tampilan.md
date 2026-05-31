# Modul 3: CSS — Mempercantik Tampilan

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu bisa membuat halaman web yang tidak hanya berfungsi, tapi juga **terlihat rapi, cantik, dan enak dilihat**. Kita fokus pada styling yang dibutuhkan untuk aplikasi peminjaman alat.

---

## 1. Apa itu CSS?

CSS itu singkatan dari **Cascading Style Sheet**.

> **CSS = Baju, cat, dan dekorasi untuk website**

Kalau HTML itu **kerangka rumah** (dinding, pintu, jendela), maka CSS itu **cat rumah, lampu, sofa, dan hiasan** yang membuat rumah jadi nyaman dan cantik dilihat.

Tanpa CSS, website akan terlihat seperti **dokumen Word tanpa formatting** — putih polos, tulisan hitam, tidak ada warna, tombol tidak menarik.

---

## 2. Cara Menyambungkan CSS ke HTML

Ada 3 cara, tapi kita fokus pada **cara yang paling rapi dan sering dipakai**:

### Cara 1: File Terpisah (Direkomendasikan!)

Buat file CSS terpisah, lalu hubungkan ke HTML.

**File: `style.css`**
```css
body {
    background-color: lightblue;
}
```

**File: `index.html`**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Halaman Saya</title>
    <!-- Hubungkan file CSS di sini -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Halo Dunia!</h1>
</body>
</html>
```

> 💡 **Kenapa cara ini direkomendasikan?** Karena 1 file CSS bisa dipakai untuk banyak halaman HTML. Kalau mau ganti warna, cukub edit 1 file saja.

---

### Cara 2: Internal CSS (Di Dalam HTML)

CSS ditulis di bagian `<head>` HTML.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Halaman Saya</title>
    <style>
        body {
            background-color: lightblue;
        }
    </style>
</head>
<body>
    <h1>Halo Dunia!</h1>
</body>
</html>
```

> ⚠️ **Kekurangan:** Kalau punya 10 halaman, harus copy-paste CSS ke 10 file. Ribet kalau mau ganti warna.

---

### Cara 3: Inline CSS (Langsung di Elemen)

CSS ditulis langsung di dalam tag HTML.

```html
<h1 style="color: red; font-size: 30px;">Halo Dunia!</h1>
```

> ⚠️ **Kekurangan:** Berantakan, sulit diubah, tidak rapi. Hindari kecuali untuk kasus khusus.

---

## 3. Selector — Cara Memilih Elemen yang Mau Diubah

Selector itu seperti **menunjuk** elemen mana yang mau kita gaya.

### A. Selector Tag (Nama Elemen)

Mengubah SEMUA elemen dengan tag tertentu.

```css
h1 {
    color: blue;
}
/* Semua <h1> akan berwarna biru */

p {
    font-size: 16px;
}
/* Semua <p> akan berukuran 16 pixel */
```

---

### B. Selector Class (Titik `.`)

Mengubah elemen yang punya **class** tertentu. Class bisa dipakai di banyak elemen.

**HTML:**
```html
<p class="penting">Ini teks penting</p>
<p class="biasa">Ini teks biasa</p>
<p class="penting">Ini juga penting</p>
```

**CSS:**
```css
.penting {
    color: red;
    font-weight: bold;
}
/* Hanya elemen dengan class="penting" yang berubah */

.biasa {
    color: gray;
}
```

> 💡 **Tips:** Class itu seperti **label / stiker**. Kamu bisa tempel stiker "penting" ke banyak barang.

---

### C. Selector ID (Pagar `#`)

Mengubah elemen yang punya **id** tertentu. ID hanya boleh dipakai **1 kali** per halaman.

**HTML:**
```html
<div id="header">Ini bagian atas</div>
<div id="sidebar">Ini bagian samping</div>
```

**CSS:**
```css
#header {
    background-color: navy;
    color: white;
    padding: 20px;
}

#sidebar {
    background-color: lightgray;
    width: 200px;
}
```

> ⚠️ **Peraturan:** 1 ID hanya untuk 1 elemen. Kalau mau dipakai banyak, pakai class.

---

### D. Selector Kombinasi

```css
/* Elemen di dalam elemen lain */
.card h2 {
    color: green;
}
/* Hanya <h2> yang ada di dalam elemen class="card" */

/* Beberapa selector sekaligus */
h1, h2, h3 {
    font-family: Arial;
}
/* Semua heading pakai font Arial */
```

---

## 4. Property CSS yang Sering Dipakai

### A. Warna (`color` & `background-color`)

```css
body {
    background-color: #f0f0f0;  /* Abu-abu muda */
}

h1 {
    color: #333333;  /* Abu-abu gelap (hampir hitam) */
}

.tombol-utama {
    background-color: #4CAF50;  /* Hijau */
    color: white;  /* Teks putih */
}
```

> 💡 **Warna bisa ditulis dengan:**
> - Nama: `red`, `blue`, `green`
> - Kode HEX: `#FF0000` (merah), `#0000FF` (biru)
> - RGB: `rgb(255, 0, 0)` (merah)

---

### B. Ukuran Teks (`font-size`)

```css
h1 {
    font-size: 32px;  /* Pixel */
}

p {
    font-size: 16px;
}

.kecil {
    font-size: 12px;
}
```

---

### C. Jenis Huruf (`font-family`)

```css
body {
    font-family: Arial, sans-serif;
}
/* Kalau Arial tidak ada, pakai font sans-serif bawaan sistem */
```

---

### D. Tebal & Miring (`font-weight` & `font-style`)

```css
.tebal {
    font-weight: bold;
}

.miring {
    font-style: italic;
}
```

---

### E. Spasi (`margin` & `padding`)

Ini yang paling sering bikin bingung pemula. Perhatikan gambaran ini:

```
┌─────────────────────────────┐
│         MARGIN              │  ← Jarak KE LUAR elemen
│   ┌─────────────────────┐   │
│   │      PADDING        │   │  ← Jarak DI DALAM elemen
│   │   ┌─────────────┐   │   │
│   │   │   KONTEN    │   │   │
│   │   │  (teks/gambar)│   │   │
│   │   └─────────────┘   │   │
│   │      PADDING        │   │
│   └─────────────────────┘   │
│         MARGIN              │
└─────────────────────────────┘
```

```css
.kotak {
    margin: 20px;        /* Jarak 20px ke semua sisi luar */
    padding: 15px;       /* Jarak 15px ke semua sisi dalam */
    border: 1px solid black;  /* Garis tepi */
}

/* Atau spesifik per sisi */
.kotak2 {
    margin-top: 10px;
    margin-bottom: 20px;
    margin-left: 5px;
    margin-right: 5px;

    padding-top: 10px;
    padding-right: 15px;
    padding-bottom: 10px;
    padding-left: 15px;
}

/* Singkat: atas, kanan, bawah, kiri (searah jarum jam) */
.kotak3 {
    margin: 10px 20px 10px 20px;
    padding: 15px;
}
```

> 💡 **Analogi:**
> - **Margin** = Jarak antar rumah (ruang kosong di luar pagar)
> - **Padding** = Jarak dari pagar ke pintu rumah (ruang kosong di dalam halaman rumah)
> - **Border** = Pagar rumah itu sendiri

---

### F. Lebar & Tinggi (`width` & `height`)

```css
.gambar-profil {
    width: 200px;   /* Lebar 200 pixel */
    height: auto;   /* Tinggi mengikuti proporsi */
}

.kotak-login {
    width: 400px;
    height: 300px;
}
```

---

### G. Posisi Elemen (`display`)

```css
/* Block: Elemen mengambil 1 baris penuh */
div, p, h1 {
    display: block;
}

/* Inline: Elemen sebaris dengan teks lain */
span, a, strong {
    display: inline;
}

/* Inline-block: Bisa atur ukuran, tapi tetap sebaris */
.tombol {
    display: inline-block;
    width: 100px;
    height: 40px;
}

/* None: Sembunyikan elemen */
.tersembunyi {
    display: none;
}
```

---

### H. Flexbox — Menata Elemen Sejajar (Sederhana)

Flexbox itu cara **menyusun elemen secara horizontal atau vertikal** dengan rapi.

```css
.container {
    display: flex;           /* Aktifkan flexbox */
    justify-content: center; /* Tengah secara horizontal */
    align-items: center;     /* Tengah secara vertikal */
    gap: 20px;              /* Jarak antar elemen */
}
```

**HTML:**
```html
<div class="container">
    <div class="kotak">Kotak 1</div>
    <div class="kotak">Kotak 2</div>
    <div class="kotak">Kotak 3</div>
</div>
```

> 💡 **Analogi:** Flexbox itu seperti **barisan pramuka**. Semua anak berdiri sejajar, rapi, dengan jarak yang sama.

---

### I. Border Radius — Membuat Sudut Melengkung

```css
.tombol {
    border-radius: 8px;  /* Sudut melengkung 8 pixel */
}

.lingkaran {
    border-radius: 50%;  /* Jadi lingkaran sempurna */
}
```

---

### J. Shadow — Bayangan

```css
.kartu {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    /* bayangan: geser-x geser-y blur warna */
}
```

---

## 5. Contoh Lengkap: Styling Halaman Login

### File: `style.css`

```css
/* Reset dasar */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body halaman */
body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;  /* Tinggi minimal = tinggi layar penuh */
}

/* Kotak login */
.kotak-login {
    background-color: white;
    padding: 40px;
    border-radius: 10px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    width: 350px;
}

/* Judul */
.kotak-login h1 {
    text-align: center;
    color: #333;
    margin-bottom: 10px;
}

.kotak-login p {
    text-align: center;
    color: #666;
    margin-bottom: 30px;
}

/* Label */
label {
    display: block;
    margin-bottom: 5px;
    color: #555;
    font-size: 14px;
}

/* Input */
input[type="text"],
input[type="password"] {
    width: 100%;
    padding: 12px;
    margin-bottom: 20px;
    border: 1px solid #ddd;
    border-radius: 5px;
    font-size: 14px;
}

input[type="text"]:focus,
input[type="password"]:focus {
    border-color: #4CAF50;
    outline: none;
}

/* Tombol */
button {
    width: 100%;
    padding: 12px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: #45a049;
}
```

### File: `login.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="kotak-login">
        <h1>Selamat Datang</h1>
        <p>Silakan login untuk melanjutkan</p>

        <form action="proses-login.php" method="POST">
            <label>Username</label>
            <input type="text" name="username" placeholder="Ketik username" required>

            <label>Password</label>
            <input type="password" name="password" placeholder="Ketik password" required>

            <button type="submit">Login</button>
        </form>
    </div>
</body>
</html>
```

> 🎨 **Hasil:** Halaman login yang rapi, berada di tengah layar, dengan kotak putih yang cantik dan tombol hijau.

---

## 6. Contoh Lengkap: Styling Tabel Daftar Barang

### File: `style-tabel.css`

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f9f9f9;
    padding: 40px;
}

h1 {
    color: #333;
    margin-bottom: 20px;
}

/* Styling tabel */
table {
    width: 100%;
    border-collapse: collapse;  /* Hilangkan jarak antar garis */
    background-color: white;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

/* Header tabel */
thead {
    background-color: #4CAF50;
    color: white;
}

th {
    padding: 15px;
    text-align: left;
}

/* Isi tabel */
td {
    padding: 12px 15px;
    border-bottom: 1px solid #eee;
}

/* Baris bergantian warna */
tbody tr:nth-child(even) {
    background-color: #f8f8f8;
}

/* Hover: warna berubah saat mouse di atas */
tbody tr:hover {
    background-color: #e8f5e9;
}

/* Tombol aksi */
.tombol-pinjam {
    background-color: #2196F3;
    color: white;
    padding: 6px 12px;
    text-decoration: none;
    border-radius: 4px;
    font-size: 13px;
}

.tombol-pinjam:hover {
    background-color: #1976D2;
}

/* Badge status */
.status-tersedia {
    background-color: #4CAF50;
    color: white;
    padding: 4px 10px;
    border-radius: 12px;
    font-size: 12px;
}

.status-dipinjam {
    background-color: #f44336;
    color: white;
    padding: 4px 10px;
    border-radius: 12px;
    font-size: 12px;
}
```

### File: `daftar-barang.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Daftar Barang</title>
    <link rel="stylesheet" href="style-tabel.css">
</head>
<body>
    <h1>📦 Daftar Barang Tersedia</h1>

    <table>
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
                <td><span class="status-tersedia">Tersedia</span></td>
                <td><a href="#" class="tombol-pinjam">Pinjam</a></td>
            </tr>
            <tr>
                <td>2</td>
                <td>Speaker Portable</td>
                <td>Audio</td>
                <td><span class="status-dipinjam">Dipinjam</span></td>
                <td><a href="#" class="tombol-pinjam">Pinjam</a></td>
            </tr>
            <tr>
                <td>3</td>
                <td>Kabel HDMI 5m</td>
                <td>Aksesoris</td>
                <td><span class="status-tersedia">Tersedia</span></td>
                <td><a href="#" class="tombol-pinjam">Pinjam</a></td>
            </tr>
        </tbody>
    </table>
</body>
</html>
```

> 🎨 **Hasil:** Tabel yang rapi dengan header hijau, baris bergantian warna, badge status berwarna, dan tombol aksi yang menarik.

---

## 7. Tips Memilih Warna yang Bagus

Kamu tidak perlu jadi desainer. Cukup ikuti tips ini:

| Warna | Kesan | Pakai Untuk |
|-------|-------|-------------|
| **Biru (#2196F3)** | Profesional, tepercaya | Tombol utama, link |
| **Hijau (#4CAF50)** | Sukses, aman | Tombol submit, status berhasil |
| **Merah (#f44336)** | Bahaya, perhatian | Tombol hapus, status error |
| **Kuning (#FFC107)** | Peringatan | Pesan peringatan |
| **Abu-abu (#f5f5f5)** | Netral, bersih | Background halaman |
| **Putih (#ffffff)** | Bersih, minimalis | Background kotak |
| **Hitam pekat (#333333)** | Mudah dibaca | Teks utama |

> 💡 **Tips:** Gunakan maksimal **3 warna utama** dalam 1 halaman. Terlalu banyak warna bikin pusing.

---

## 8. Coba Praktik Yuk!

### Latihan 1: Styling Halaman Profil
Ambil file `profil.html` dari Modul 2, tambahkan CSS:
- Background warna abu-abu muda
- Foto profil berbentuk lingkaran
- Teks nama berwarna biru tua
- Link media sosial berbentuk tombol

### Latihan 2: Styling Form Pendaftaran
Ambil file `daftar.html` dari Modul 2, tambahkan CSS:
- Form berada di tengah layar
- Input field punya border melengkung
- Tombol submit berwarna hijau
- Label tebal (bold)

### Latihan 3: Styling Jadwal
Ambil file `jadwal.html` dari Modul 2, tambahkan CSS:
- Header tabel berwarna biru
- Baris bergantian warna
- Tabel punya bayangan (shadow)
- Teks di tengah (center alignment)

---

## 9. Rangkuman

✅ Kamu sudah belajar:
- 3 cara menyambungkan CSS ke HTML
- Selector: tag, class, ID
- Property: warna, ukuran, margin, padding
- Flexbox untuk menyusun elemen
- Border radius dan shadow
- Styling halaman login dan tabel
- Tips memilih warna

> 🚀 **Siap?** Lanjut ke **Modul 4: PHP Dasar — Otak di Balik Website**!

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
