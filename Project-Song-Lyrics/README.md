# 🎵 Song Lyrics

Halaman web sederhana yang memutar satu lagu sambil menampilkan liriknya baris demi baris dengan animasi.

## ✨ Fitur

- Lirik muncul bergantian dengan efek *fade* dan geser ke atas.
- Waktu tampil tiap baris diatur lewat CSS.
- Latar belakang layar penuh dan favicon animasi.

## 🛠️ Teknologi

HTML5 (`<audio>`), CSS3 (animasi `@keyframes`), dan JavaScript (vanilla). Tanpa library tambahan.

## 🚀 Cara Menjalankan

```bash
git clone https://github.com/teguhalf/Website-Development-Projects.git
cd Website-Development-Projects/Project-Song-Lyrics
```

Buka `lyrics.html` di browser, lalu **segera klik halaman** untuk memutar lagu. Browser umumnya memblokir audio otomatis sebelum ada interaksi.

## 🎨 Kustomisasi

| Yang diubah     | Lokasi                                                |
|-----------------|-------------------------------------------------------|
| Lagu            | atribut `src` pada `<audio>` di `lyrics.html`         |
| Teks lirik      | elemen `.line` di `lyrics.html`                       |
| Waktu tiap baris | `animation-delay` dan durasi di `style.css`          |
| Latar belakang  | `bg.jpg`                                              |

Jika menambah baris lirik, tambahkan juga aturan `.line:nth-child(n)` di `style.css`.

## 📁 Struktur Proyek

```
Project-Song-Lyrics/
├── lyrics.html   # Halaman utama
├── style.css     # Tampilan dan animasi
├── tantee.mp3    # Audio
├── bg.jpg        # Latar belakang
├── wave.gif      # Favicon
└── README.md
```

## ⚠️ Keterbatasan

- Animasi lirik berjalan sejak halaman dibuka, sedangkan audio baru diputar setelah diklik, sehingga keduanya bisa tidak sinkron. Muat ulang halaman untuk mengulang.
- `style.css` merujuk font `Brooklyn-Regular.otf` yang tidak ada di folder, sehingga font cadangan yang dipakai.
- `bg.jpg` berukuran sekitar 23 MB dan lambat dimuat.
