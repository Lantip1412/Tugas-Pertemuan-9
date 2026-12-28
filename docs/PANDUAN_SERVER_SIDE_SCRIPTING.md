# Panduan Server-Side Scripting — Tugas Pertemuan 9

Dokumen ini menjelaskan anatomi kode pada [`Index.php`](../Index.php) serta praktik terbaik penulisan PHP dasar.

## 1. Cara Kerja `Index.php`

1. Blok PHP mendeklarasikan tiga variabel string di sisi server:
   - `$nama` — nama contoh (dummy)
   - `$Kelas` — kode kelas contoh (dummy)
   - `$Nim` — nomor induk contoh (dummy)
2. Di dalam elemen `<body>`, PHP menyisipkan nilai masing-masing variabel menggunakan `<?php echo ... ?>` ke dalam elemen `<h1>` dan `<p>`.
3. Saat dibuka melalui browser (*View Page Source*), pengguna hanya melihat tag HTML hasil render — bukan variabel atau sintaks PHP-nya.

## 2. Praktik Terbaik yang Disarankan

- **Posisi Blok PHP:** Tempatkan inisialisasi variabel PHP di bagian paling atas file (sebelum `<!DOCTYPE html>`) agar struktur HTML tetap valid.
- **Sanitasi Output:** Biasakan menggunakan `htmlspecialchars($var, ENT_QUOTES, 'UTF-8')` saat menampilkan data dinamis ke HTML, terutama bila data berasal dari input pengguna atau database.
- **Penamaan File:** Gunakan huruf kecil (`index.php`) agar server web berbasis Linux mengenali file tersebut sebagai halaman indeks bawaan secara otomatis.
- **Privasi Data:** Gunakan data sintetis/dummy untuk contoh kode pada repositori publik.
