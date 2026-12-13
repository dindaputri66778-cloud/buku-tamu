# Buku Tamu Kampus

## Deskripsi
Buku Tamu Kampus merupakan aplikasi web sederhana
yang digunakan untuk menerima isian dari pengunjung
berupa nama, email, dan pesan.

## Tujuan
Mempelajari pembuatan form HTML dan memahami
proses pengiriman data dari browser ke server.

## Teknologi
- HTML
- CSS
- PHP 8.2.12
- XAMPP

## Cara Menjalankan
1. Aktifkan Apache melalui XAMPP.
2. Simpan folder proyek di dalam htdocs.
3. Buka browser.
4. Akses http://localhost/buku-tamu/index.php.
   
## Struktur File
- index.php: halaman form buku tamu.
- proses.php: memproses dan memvalidasi data yang dikirim.
- style.css: mengatur tampilan halaman.
- latihan.php: file latihan PHP.
- cek-lingkungan.php: memeriksa lingkungan server.
- README.md: dokumentasi proyek.

## Hasil Pengujian Minggu 9
- W9-01: Validasi nama wajib diisi — Berhasil.
- W9-02: Validasi format email — Berhasil.
- W9-03: Fungsi label — Berhasil.
- W9-04: Navigasi keyboard Tab — Berhasil.
- W9-05: Tampilan responsif 360 px — Berhasil.

## Catatan
Pada tahap minggu 9, data belum diproses oleh PHP
dan belum disimpan secara permanen.


## Praktikum Minggu 10

### Hasil Pengujian
- W10-01: Latihan PHP menampilkan jumlah pesan 1 dan status Form siap.
- W10-02: Jumlah pesan berhasil diubah menjadi 3 dan status Form siap.
- W10-03: Status form berubah menjadi Form ditutup.

### Pemeriksaan Server
- Halaman latihan.php berhasil dibuka.
- Halaman proses.php berhasil dibuka.
- Versi PHP: 8.2.12.
- mbstring: tersedia.

### Checkpoint Git
- Seluruh 6 file berhasil ditambahkan.
- Commit berhasil dibuat.
- Branch: master.
- Status Git: working tree clean.

### Catatan
Pada praktikum minggu 10, PHP berhasil dijalankan dan halaman penerima berhasil dibuka. Namun, data dari form belum ditampilkan pada halaman penerima.

### Catatan Praktikum
Pada minggu 10, saya mempelajari penggunaan
variabel, echo, dan percabangan if pada PHP.
Saya juga membuat halaman penerima proses.php
dan melakukan pemeriksaan lingkungan server.

Hasil pengujian menunjukkan PHP berjalan
dengan baik dan ekstensi mbstring tersedia.
Halaman proses.php sudah dapat dibuka,
tetapi belum membaca data yang dikirimkan
oleh form.


## Praktikum Minggu 11

### Hasil Pengujian
- W11-05: Nama, email, dan pesan berhasil ditampilkan.
- W11-06: Output HTML ditampilkan sebagai teks biasa menggunakan htmlspecialchars().
- W11-07: Pesan beberapa baris berhasil ditampilkan.
- W11-08: Akses langsung proses.php ditolak dengan pesan Gunakan form untuk mengirim data.

### Catatan
Pada praktikum minggu 11, saya mempelajari
pengolahan data form menggunakan metode POST.
Data nama, email, dan pesan berhasil diterima
dan ditampilkan pada halaman respons.

Saya juga mempelajari validasi tipe data,
penggunaan trim(), serta htmlspecialchars()
untuk mengamankan output dari kode HTML.

## Praktikum Minggu 12

### Hasil Pengujian
- W12-01: Pengiriman data normal berhasil.
- W12-02: Nama kosong atau spasi ditolak.
- W12-03: Email tidak valid ditolak.
- W12-04: Pesan kosong atau spasi ditolak.
- W12-05: Pengujian batas panjang nama.
- W12-06: Pesan 500 karakter diterima dan 501 karakter ditolak.
- W12-07: Email 120 karakter diterima dan 121 karakter ditolak.
- W12-08: Tag HTML ditampilkan sebagai teks biasa.
- W12-09: Akses langsung ke proses.php ditolak.

### Catatan
Pada praktikum minggu 12, saya mempelajari validasi data menggunakan PHP, pengujian batas panjang input, serta pengamanan output menggunakan htmlspecialchars(). Saya juga menguji akses langsung ke proses.php dan mengembalikan atribut validasi form seperti semula.

## Batasan Aplikasi
- Data hanya ditampilkan dan tidak disimpan secara permanen.
- Aplikasi belum menggunakan database.
- Aplikasi belum memiliki fitur pengiriman email.
