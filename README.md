# Tugas Pertemuan 9 — Pengenalan Server-Side Scripting dengan PHP

Latihan dasar **Server-Side Scripting** menggunakan **PHP** untuk mendeklarasikan variabel di sisi server dan merender konten dinamis ke dalam dokumen HTML.

## Ringkasan Konsep

*Server-Side Scripting* adalah mekanisme pemrograman web di mana kode dijalankan pada server web (seperti PHP, Python, atau Node.js) sebelum hasilnya dikirim ke browser pengguna dalam bentuk HTML, JSON, atau format respons lainnya.

### Alur Kerja Singkat
1. **Permintaan Pengguna:** Browser mengirim request HTTP ke server web.
2. **Pemrosesan di Server:** Interpreter PHP mengeksekusi blok `<?php ... ?>` di sisi server.
3. **Menghasilkan Respons:** Server menyusun dokumen HTML akhir dengan nilai variabel yang telah diproses.
4. **Pengiriman ke Browser:** Browser menerima dan menampilkan HTML murni tanpa memperlihatkan kode sumber PHP.

## Struktur Repositori

```text
.
├── Index.php                                # Contoh skrip PHP untuk merender data variabel ke HTML
├── README.md                                # Ringkasan materi & panduan menjalankan
├── .gitignore                               # Daftar pengecualian file lokal
└── docs/
    └── PANDUAN_SERVER_SIDE_SCRIPTING.md     # Penjelasan rinci kode, konsep, & praktik terbaik PHP
```

## Cara Menjalankan Secara Lokal

### Opsi 1 — PHP Built-in Server

```bash
git clone https://github.com/Lantip1412/Tugas-Pertemuan-9.git
cd Tugas-Pertemuan-9
php -S localhost:8000
```

Buka `http://localhost:8000/Index.php` di browser.

### Opsi 2 — XAMPP / Laragon

1. Salin folder ke `htdocs/Tugas-Pertemuan-9` (XAMPP) atau `www/Tugas-Pertemuan-9` (Laragon).
2. Jalankan layanan **Apache**, lalu buka `http://localhost/Tugas-Pertemuan-9/Index.php`.

## Catatan Privasi

Nilai variabel `$nama`, `$Kelas`, dan `$Nim` pada `Index.php` menggunakan **data dummy/placeholder** agar tidak mengekspos data pribadi di repositori publik.

## Dokumentasi Tambahan

Penjelasan rinci cara kerja skrip dan rekomendasi penulisan HTML/PHP yang rapi tersedia di [`docs/PANDUAN_SERVER_SIDE_SCRIPTING.md`](docs/PANDUAN_SERVER_SIDE_SCRIPTING.md).
