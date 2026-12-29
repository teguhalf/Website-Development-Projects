# 📚 Vocabulary Quiz App

Aplikasi web untuk berlatih kosakata Bahasa Inggris lewat kuis pilihan ganda. Soal dibuat dari file Excel yang Anda upload dan diproses langsung di browser.

## ✨ Fitur

- Upload daftar kosakata dari file `.xlsx`.
- Tingkat kesulitan berdasarkan jumlah soal: **Easy** (15), **Medium** (30), **Hard** (50).
- Durasi kuis 5, 10, 20, atau 30 menit.
- Soal diacak, masing-masing dengan 5 pilihan jawaban.
- Umpan balik benar/salah setelah menjawab.
- Riwayat skor tersimpan di `localStorage` browser.
- **Modul Vocabulary** berisi daftar kata dari file (tersedia setelah kuis dimulai).

## 🛠️ Teknologi

HTML, CSS, JavaScript (vanilla), dan [SheetJS 0.18.5](https://sheetjs.com/) melalui CDN.

## 🚀 Cara Menjalankan

```bash
git clone https://github.com/teguhalf/Website-Development-Projects.git
cd Website-Development-Projects/Project-Quiz-Vocabulary
```

Buka `index.html` di browser. Koneksi internet dibutuhkan untuk memuat SheetJS.

## 📖 Cara Bermain

1. Upload file Excel, misalnya `vocab_only.xlsx` yang disertakan (252 entri).
2. Pilih durasi dan tingkat kesulitan.
3. Klik **Mulai Quiz**, pilih jawaban, lalu klik **Jawab**.
4. Lihat skor dan riwayat di akhir kuis.

## 📄 Format File Excel

Sheet pertama yang dibaca. Baris pertama adalah judul kolom.

| Bahasa Inggris | Bahasa Indonesia          |
|----------------|---------------------------|
| abandon        | meninggalkan, mengabaikan |
| ability        | kemampuan                 |

Jumlah kata minimal sebanyak soal yang dipilih, dengan sedikitnya 5 arti yang berbeda.

## 📁 Struktur Proyek

```
Project-Quiz-Vocabulary/
├── index.html
├── script.js
├── style.css
├── vocab_only.xlsx   # Contoh data kosakata
└── README.md
```

## ⚠️ Keterbatasan

- Memilih **Tidak** pada konfirmasi setelah soal terakhir membuat kuis tetap di soal tersebut.
- Saat waktu habis, konfirmasi muncul berulang dan kuis tidak otomatis berakhir.
- Tombol **Jawab** yang diklik berulang dapat menambah skor lebih dari sekali.
- Riwayat skor memakai jumlah soal kuis terakhir sebagai pembagi.
