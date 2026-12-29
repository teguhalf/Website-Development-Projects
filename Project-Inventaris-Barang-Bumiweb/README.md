# 📦 Inventaris Barang Bumiweb

Aplikasi web untuk mengelola stok, barang masuk, dan barang keluar di software house Bumiweb.

## ✨ Fitur

- **Login dan logout** admin.
- **Stok barang:** tambah, ubah, dan hapus barang beserta gambarnya, serta pencarian berdasarkan nama atau ID.
- **Peringatan stok habis** di halaman utama.
- **Barang masuk:** catat, ubah, dan hapus transaksi, dengan stok diperbarui otomatis.
- **Barang keluar:** sama seperti barang masuk, dengan penolakan jika stok tidak mencukupi saat transaksi ditambahkan.
- **Kelola admin:** tambah, ubah, dan hapus akun.
- **Export data stok** ke CSV, Excel, PDF, salin, atau cetak.

## 🛠️ Teknologi

- PHP (ekstensi `mysqli`)
- MySQL / MariaDB
- Bootstrap, jQuery, DataTables, Simple-DataTables, dan Font Awesome

## 🚀 Instalasi

Siapkan XAMPP, Laragon, atau server PHP + MySQL lain.

1. Clone repository ke folder web server (contoh: `htdocs`).

   ```bash
   git clone https://github.com/teguhalf/Website-Development-Projects.git
   ```

2. Jalankan Apache dan MySQL.
3. Buat database dan tabel berikut. Skema ini disusun berdasarkan query di kode.

   ```sql
   CREATE DATABASE stokbarang;
   USE stokbarang;

   CREATE TABLE login (
       iduser   INT AUTO_INCREMENT PRIMARY KEY,
       email    VARCHAR(100) NOT NULL,
       password VARCHAR(100) NOT NULL
   );

   CREATE TABLE stock (
       idbarang   INT AUTO_INCREMENT PRIMARY KEY,
       namabarang VARCHAR(100) NOT NULL,
       deskripsi  VARCHAR(255),
       stock      INT NOT NULL DEFAULT 0,
       image      VARCHAR(100)
   );

   CREATE TABLE masuk (
       idmasuk    INT AUTO_INCREMENT PRIMARY KEY,
       idbarang   INT NOT NULL,
       tanggal    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       keterangan VARCHAR(255),
       qty        INT NOT NULL
   );

   CREATE TABLE keluar (
       idkeluar INT AUTO_INCREMENT PRIMARY KEY,
       idbarang INT NOT NULL,
       tanggal  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       penerima VARCHAR(255),
       qty      INT NOT NULL
   );

   -- Akun awal, hanya untuk percobaan lokal
   INSERT INTO login (email, password) VALUES ('admin@example.com', 'admin123');
   ```

4. Sesuaikan koneksi database di `function.php` jika perlu (default: host `localhost`, user `root`, tanpa password).
5. Buka `http://localhost/Website-Development-Projects/Project-Inventaris-Barang-Bumiweb/login.php`.

## 📁 Struktur Proyek

```
Project-Inventaris-Barang-Bumiweb/
├── index.php      # Stok barang
├── masuk.php      # Barang masuk
├── keluar.php     # Barang keluar
├── admin.php      # Kelola admin
├── export.php     # Export data stok
├── login.php      # Login
├── logout.php     # Logout
├── cek.php        # Pengecekan sesi
├── function.php   # Koneksi database dan logika CRUD
├── images/        # Gambar barang
├── css/ js/ assets/
└── 401.html 404.html 500.html
```

## ⚠️ Catatan Keamanan

Proyek ini **belum siap untuk produksi**:

- Query SQL belum memakai *prepared statement*, sehingga rentan SQL injection.
- Password disimpan sebagai teks biasa.
- Input belum di-escape saat ditampilkan (rentan XSS).
- Aksi CRUD di `function.php` tidak memeriksa sesi login.

Jalankan hanya di lingkungan lokal.
