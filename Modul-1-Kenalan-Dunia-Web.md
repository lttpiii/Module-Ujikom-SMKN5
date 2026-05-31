# Modul 1: Kenalan Dunia Web

> 🎯 **Tujuan:** Setelah selesai modul ini, kamu paham gambaran besar cara kerja website. Kamu tahu apa itu client, server, dan bagaimana browser menampilkan halaman web.

---

## 1. Apa itu Website?

Website itu seperti **buku digital** yang bisa dibuka lewat internet. Bedanya, buku ini bisa berubah-ubah isinya, bisa diklik, dan bisa berinteraksi dengan kita.

Contoh website yang sering kamu pakai:
- Google (mencari informasi)
- YouTube (nonton video)
- Instagram (lihat foto orang)

Website yang akan KAMU buat nanti adalah **aplikasi peminjaman alat**. Orang bisa buka lewat browser, login, lihat barang, dan pinjam alat.

---

## 2. Cara Kerja Website (Sederhana)

Bayangkan kamu pesan makanan di restoran:

| Peran | Analogi Restoran | Dalam Website |
|-------|------------------|---------------|
| **Kamu (Client)** | Pembeli yang duduk di meja | Orang yang buka website di laptop/hp |
| **Pelayan (Server)** | Pelayan yang ambil pesanan | Komputer yang menyimpan website |
| **Dapur (Database)** | Tempat masak & simpan bahan | Tempat menyimpan data (nama, barang, dll) |
| **Menu (Browser)** | Daftar makanan yang kamu lihat | Halaman web yang tampil di layar |

### Alur Sederhana:
```
Kamu buka browser → Ketik alamat website → Browser minta ke Server
→ Server ambil data dari Database → Server kirim balik ke Browser
→ Browser tampilkan halaman web di layar kamu
```

> 🍔 **Analogi:** Sama kayak kamu pesan nasi goreng. Kamu lihat menu (browser), pesan ke pelayan (server), pelayan ambil bahan dari dapur (database), lalu antar nasi goreng ke mejamu (tampil di layar).

---

## 3. Client vs Server

### Client (Sisi Pengguna)
- Adalah **laptop atau HP kamu**
- Yang kamu lihat di layar: warna, tombol, tulisan, gambar
- Program yang dipakai: **Browser** (Chrome, Firefox, Edge, Safari)

### Server (Sisi Penyedia)
- Adalah **komputer lain** (bisa jauh di data center, atau laptopmu sendiri kalau pakai XAMPP)
- Tempat file website disimpan
- Tempat kode diproses sebelum dikirim ke client

> 💡 **XAMPP yang kamu install kemarin** membuat laptopmu jadi "server kecil". Jadi kamu bisa buat website di laptop sendiri tanpa internet!

---

## 4. File-File dalam Website

Website terdiri dari banyak file. Ada 3 jenis file utama yang akan kamu pelajari:

| Jenis File | Singkatan | Fungsi | Analogi |
|------------|-----------|--------|---------|
| **HTML** | HyperText Markup Language | Membuat **kerangka** halaman (tulisan, tombol, tabel) | Kerangka rumah (tiang, dinding) |
| **CSS** | Cascading Style Sheet | Membuat **tampilan** cantik (warna, ukuran, posisi) | Cat rumah, hiasan, furniture |
| **PHP** | PHP: Hypertext Preprocessor | Membuat **logika** (proses data, login, simpan ke database) | Otak yang mengatur lampu, AC, pintu otomatis |

### Contoh Analogi Rumah:
```
HTML  = Membangun rumah (dinding, pintu, jendela)
CSS   = Mengecat dan menghias rumah (warna, lampu, sofa)
PHP   = Memasang listrik dan air (tombol lampu nyala, air mengalir)
```

> ⚠️ **Catatan:** File PHP hanya bisa jalan kalau ada server (XAMPP). Kalau cuma buka file PHP langsung di folder, tidak akan jalan.

---

## 5. Apa itu Localhost?

**Localhost** itu artinya "komputer sendiri". Alamatnya adalah: `http://localhost`

Ketika kamu ketik `localhost` di browser, browser akan mencari website di **laptopmu sendiri**, bukan di internet.

### Kenapa Pakai Localhost?
- Gratis, tidak perlu internet
- Aman untuk belajar (tidak ada yang bisa lihat kecuali kamu)
- Cepat, tidak perlu upload ke internet dulu

### Cara Pakai Localhost:
1. Pastikan XAMPP sudah jalan (Apache Start)
2. Simpan file website di folder: `C:\xampp\htdocs\`
3. Buka browser, ketik: `http://localhost/nama-folder-kamu/`

> 📁 **Contoh:** Kalau kamu simpan file di `C:\xampp\htdocs\web-saya\index.html`, maka buka di browser: `http://localhost/web-saya/index.html`

---

## 6. Browser: Jendela ke Dunia Web

Browser adalah program untuk membuka website. Yang paling umum:
- Google Chrome
- Mozilla Firefox
- Microsoft Edge

### Fitur Browser yang Berguna Buat Belajar:
| Fitur | Cara Buka | Gunanya |
|-------|-----------|---------|
| **Inspect Element** | Klik kanan → Inspect / Periksa | Melihat kode di balik tampilan website |
| **Console** | Tab "Console" di Inspect | Melihat error atau pesan dari kode |

> 💡 **Tips:** Kalau website kamu error, buka Inspect → Console. Disana biasanya ada petunjuk apa yang salah.

---

## 7. Coba Praktik Yuk!

### Latihan 1: Buka Website dan Lihat Kodenya
1. Buka browser, pergi ke website apa saja (misal: google.com)
2. Klik kanan di halaman → pilih **Inspect** / **Periksa**
3. Lihat tab **Elements** — itu adalah kode HTML asli dari website tersebut!
4. Coba klik panah kecil di sebelah kiri elemen untuk melihat isinya

### Latihan 2: Buka Localhost
1. Pastikan XAMPP sudah jalan (Apache Start)
2. Buka browser
3. Ketik di address bar: `http://localhost`
4. Kalau muncul halaman XAMPP, berarti berhasil!

### Latihan 3: Buat Folder di htdocs
1. Buka File Explorer
2. Masuk ke `C:\xampp\htdocs\`
3. Buat folder baru: `belajar-web`
4. Di dalamnya, buat file baru: `info.txt`
5. Tulis: "Halo, ini folder belajarku!"
6. Buka browser, ketik: `http://localhost/belajar-web/info.txt`
7. Kalau muncul tulisanmu, berarti folder sudah terhubung ke localhost! 🎉

---

## 8. Rangkuman

✅ Kamu sudah belajar:
- Website itu apa dan cara kerjanya
- Perbedaan client dan server
- 3 file utama: HTML, CSS, PHP
- Apa itu localhost dan cara pakainya
- Browser dan fitur Inspect

> 🧠 **Pahamkan ini dulu sebelum lanjut!** Kalau sudah paham gambaran besarnya, ngoding di modul selanjutnya akan lebih mudah.

---

## 9. Pertanyaan untuk Diingat

Coba jawab di kepala kamu:
1. Kalau aku buka facebook di HP, HPku itu client atau server?
2. XAMPP di laptopku itu untuk apa?
3. File apa yang bikin website jadi cantik?
4. Kenapa file PHP tidak bisa dibuka langsung klik dua kali?

> 💬 **Jawaban:** 1) Client, 2) Jadi server, 3) CSS, 4) Butuh server untuk memprosesnya.

---

*Modul ini dibuat dengan ❤️ untuk adik-adik yang baru pertama kali belajar coding. Jangan menyerah, semua orang bisa!*
