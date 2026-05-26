# 🛍️ Shampo Store — Website Toko Online

<p align="center">
  <img src="https://img.shields.io/badge/PHP-Native-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Project-E--Commerce-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Online-brightgreen?style=for-the-badge">
</p>

---

# 📖 Deskripsi Project

**Shampo Store** adalah website toko online berbasis **PHP Native** dan **MySQL Database** yang digunakan untuk menjual produk secara online dengan sistem sederhana dan mudah digunakan.

Website ini memiliki fitur:
- Login user
- Register akun
- Produk
- Keranjang belanja
- Checkout
- Dashboard admin
- Pengelolaan stok barang

Project ini dibuat untuk pembelajaran pemrograman web dan sistem e-commerce sederhana menggunakan PHP Native.

---

# 🌐 Demo Website

🔗 Link Website Online:

👉 **https://shampostore.rf.gd**

---

# 🎯 Tujuan Pembuatan Website

Tujuan dibuatnya website ini yaitu:

- Melatih kemampuan membuat website menggunakan PHP Native
- Memahami konsep CRUD
- Memahami koneksi database MySQL
- Membuat sistem login dan session
- Membuat website e-commerce sederhana
- Melatih penggunaan hosting gratis

---

# ✨ Fitur Website

# 👤 Fitur User

✅ Login user  
✅ Register akun  
✅ Melihat produk  
✅ Menambahkan produk ke keranjang  
✅ Menghapus produk dari keranjang  
✅ Checkout produk  
✅ Riwayat pembelian  
✅ Profil user  

---

# 🛠️ Fitur Admin

✅ Login admin  
✅ Dashboard admin  
✅ Menambahkan produk  
✅ Upload gambar produk  
✅ Mengelola stok barang  
✅ Mengelola pesanan user  

---

# 🧩 Struktur Folder dan File

```bash
shampo-store/
│
├── index.php
├── login.php
├── register.php
├── home.php
├── produk.php
├── keranjang.php
├── checkout.php
├── riwayat.php
├── profil.php
│
├── login_admin.php
├── dashboard.php
├── tambah_produk.php
├── edit_produk.php
├── hapus_produk.php
├── stok_barang.php
│
├── database.php
├── proses.php
│
├── uploads/
└── README.md
```

---

# 📂 Penjelasan Struktur Website

# 🔐 Sistem Login

## `index.php`

Halaman utama login user.

Fungsi:
- Input username
- Input password
- Validasi login
- Membuat session user

---

## `register.php`

Digunakan untuk membuat akun baru user.

---

## `login_admin.php`

Digunakan untuk login khusus admin.

---

# 🏠 Halaman User

## `home.php`

Halaman utama website setelah login.

Menampilkan:
- Produk
- Informasi toko
- Navigasi website

---

## `produk.php`

Menampilkan daftar produk dari database.

Berisi:
- Nama produk
- Harga
- Gambar produk
- Tombol beli

---

## `keranjang.php`

Digunakan sebagai keranjang belanja.

Fungsi:
- Menampilkan barang yang dipilih
- Menghitung total harga
- Menghapus produk

---

## `checkout.php`

Digunakan untuk proses checkout produk.

---

## `riwayat.php`

Menampilkan riwayat pembelian user.

---

## `profil.php`

Menampilkan profil akun user.

---

# 🛠️ Sistem Admin

## `dashboard.php`

Merupakan halaman utama admin.

Fitur:
- Mengelola produk
- Mengelola stok
- Mengelola pesanan

---

## `tambah_produk.php`

Digunakan untuk menambah produk baru.

---

## `edit_produk.php`

Digunakan untuk mengedit produk.

---

## `hapus_produk.php`

Digunakan untuk menghapus produk.

---

## `stok_barang.php`

Digunakan untuk mengelola stok produk.

---

# 🗄️ Database

## `database.php`

Digunakan untuk menghubungkan website dengan database MySQL.

Contoh koneksi:

```php
<?php
$conn = mysqli_connect("localhost","root","","database");
?>
```

---

# 🖼️ Folder Upload

## `uploads/`

Digunakan untuk menyimpan gambar produk.

Contoh:
- produk1.jpg
- produk2.png

---

# 🔄 Alur Sistem Website

# 👤 Alur User

```text
Login
↓
Home
↓
Melihat Produk
↓
Tambah Keranjang
↓
Checkout
↓
Riwayat Pembelian
```

---

# 🛠️ Alur Admin

```text
Login Admin
↓
Dashboard
↓
Tambah Produk
↓
Kelola Stok
↓
Kelola Pesanan
```

---

# ⚙️ Teknologi yang Digunakan

| Teknologi | Fungsi |
|------------|---------|
| HTML | Struktur website |
| CSS | Tampilan website |
| PHP Native | Backend website |
| MySQL | Database |
| Session | Sistem login |
| XAMPP | Local server |
| InfinityFree | Hosting website |

---

# 🚀 Cara Menjalankan Website

# 1️⃣ Download Project

Clone repository:

```bash
git clone https://github.com/USERNAME/shampo-store.git
```

---

# 2️⃣ Pindahkan Folder

Pindahkan folder project ke:

```bash
htdocs
```

Lokasi:

```bash
C:/xampp/htdocs/
```

---

# 3️⃣ Jalankan XAMPP

Aktifkan:
- Apache
- MySQL

---

# 4️⃣ Import Database

- Buka phpMyAdmin
- Buat database baru
- Import file `.sql`

---

# 5️⃣ Jalankan Website

Buka browser:

```bash
http://localhost/shampo-store
```

---

# 🌐 Hosting Website

Website ini dihosting menggunakan:

- InfinityFree

Link website online:

👉 https://shampostore.rf.gd

---

# 📸 Tampilan Website

## 👤 Halaman User
- Login
- Register
- Home
- Produk
- Keranjang
- Checkout

---

## 🛠️ Halaman Admin
- Login Admin
- Dashboard
- Tambah Produk
- Kelola Stok

---

# ✅ Kelebihan Website

✅ Tampilan sederhana dan mudah digunakan  
✅ Sistem login user dan admin  
✅ Memiliki fitur keranjang belanja  
✅ Memiliki fitur checkout  
✅ Upload gambar produk  
✅ Dashboard admin  
✅ Pengelolaan stok barang  
✅ Website sudah online  

---

# ⚠️ Kekurangan Website

⚠️ Belum menggunakan framework  
⚠️ Password belum terenkripsi  
⚠️ Struktur file masih sederhana  
⚠️ Belum responsive sepenuhnya  

---

# 🔒 Pengembangan Selanjutnya

Pengembangan yang dapat ditambahkan:

- Sistem pembayaran online
- Responsive mobile
- Sistem kategori produk
- Search produk
- Forgot password
- Edit profil user
- Enkripsi password
- Framework Laravel

---

# 📚 Kesimpulan

Shampo Store merupakan website e-commerce sederhana berbasis PHP Native dan MySQL yang dibuat untuk pembelajaran pemrograman web dan latihan membuat sistem toko online.

Website ini memiliki fitur login, produk, keranjang, checkout, dashboard admin, upload gambar, dan pengelolaan stok barang.

---

# 👨‍💻 Developer

| Data | Keterangan |
|------|-------------|
| Project | Shampo Store |
| Jenis | Website E-Commerce |
| Bahasa Pemrograman | PHP Native |
| Database | MySQL |

---

# 📜 License

Project ini dibuat untuk pembelajaran dan tugas sekolah.

© 2026 Shampo Store
