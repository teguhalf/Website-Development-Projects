# 📊 Excel to Web Generator

Aplikasi web sederhana untuk mengubah file Excel menjadi ringkasan statistik, kartu analisis per kolom, dan tabel interaktif. File diproses langsung di browser tanpa dikirim ke server.

## ✨ Fitur

- **Upload mudah:** drag & drop atau pilih file `.xlsx` / `.xls`.
- **Ringkasan data:** total baris, total kolom, jumlah sel terisi, dan persentase kelengkapan.
- **Analisis per kolom:**
  - Kolom angka: total, rata-rata, minimum, dan maksimum.
  - Kolom teks: maksimal 5 contoh nilai unik.
- **Tabel data:** pagination 20 baris per halaman.
- **Responsif:** tampilan menyesuaikan layar kecil.

## 🛠️ Teknologi

- HTML5
- CSS3 (Grid dan Flexbox)
- JavaScript (vanilla)
- [SheetJS (xlsx) 0.18.5](https://sheetjs.com/) melalui CDN

## 🚀 Cara Menjalankan

Tidak perlu instalasi atau build. Koneksi internet dibutuhkan untuk memuat SheetJS dari CDN.

```bash
git clone https://github.com/teguhalf/Website-Development-Projects.git
cd Website-Development-Projects/Project-Excel-Table-Generator
```

Lalu buka `index.html` di browser.

## 📖 Cara Penggunaan

1. Seret file Excel ke area upload, atau klik **Pilih File Excel**.
2. Lihat ringkasan dan analisis tiap kolom.
3. Telusuri tabel dengan tombol **Sebelumnya** dan **Berikutnya**.

Baris pertama sheet dianggap sebagai judul kolom:

| Nama | Divisi  | Nilai |
|------|---------|-------|
| Andi | IT      | 85    |
| Sari | Finance | 90    |

## 📁 Struktur Proyek

```
Project-Excel-Table-Generator/
├── index.html   # Struktur halaman
├── script.js    # Pembacaan Excel, statistik, dan tabel
├── style.css    # Tampilan
└── README.md
```

## ⚠️ Keterbatasan

- Hanya sheet pertama yang dibaca.
- Sel bernilai `0` tampil kosong di tabel.
- Tanggal dapat tampil sebagai angka serial Excel.
- Ekstensi berhuruf besar (misalnya `.XLSX`) ditolak.
- Isi sel dimasukkan sebagai HTML, jadi buka hanya file dari sumber tepercaya.
