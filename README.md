# Tugas Kelompok SmartPos Aplikasi Kasir & Manajemen Produk <img src="https://upload.wikimedia.org/wikipedia/commons/6/61/HTML5_logo_and_wordmark.svg" width="50" align="absmiddle"> <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg" width="50" align="absmiddle">

|Nama|NIM|Kelas|Mata Kuliah|
|----|---|-----|------|
|**Radityatama Nugraha**|**312310644**|**I.23.1C**|**Automation System**|
|**Arbi Bagaskara Putra**|**312310671**|**I.23.1C**|**Automation System**|

---

## Soal Projek Praktikum :
- Teknologi & Aturan Wajib: Aplikasi kasir ini dibuat memakai Flask dan database bawaan SQLite (sqlite3) tanpa ORM (tanpa SQLAlchemy, tanpa MySQL/PostgreSQL, dan tanpa framework frontend seperti React/Vue/Angular/Node.js). Harga disimpan dalam angka bulat Rupiah, query memakai parameter aman (?), tampilan Bahasa Indonesia, dan ada komentar di query SQL penting.
- Pengembangan Nyata: Selain ganti tampilan ke warna biru keabu-abuan dengan garis tegas, ada juga daftar barang sehari-hari yang urutannya rapi, proses bayar kasir yang mendukung format JSON, hapus riwayat transaksi beserta rinciannya dengan aman, serta tata letak dan isian form yang lebih nyaman.
- Pengujian & Presentasi: Semua alur penting sudah dicek agar jalan lancar—mulai dari bikin database dan data awal tanpa ganda, tambah/edit/hapus barang plus cegah kode kembar, cari dan saring barang, belanja banyak item, potong stok otomatis, tolak kalau stok atau uang kurang, batalkan perubahan kalau gagal, simpan nama & harga saat transaksi terjadi, ekspor Excel, backup & unduh database, sampai pindah antar menu.

---

## Cara Menjalankan Aplikasi :
1. Buka terminal di VS Code (Ctrl + `) lalu masuk ke folder proyek: cd "praktikum\smartpos copy"
2. Aktifkan lingkungan Python proyek (kalau pakai .venv di Windows): .venv\Scripts\activate
3. Pasang paket yang dibutuhkan (cukup sekali kalau belum ada): pip install -r requirements.txt
4. Siapkan database dan data contoh awal (aman dijalankan ulang): python init_db.py
5. Nyalakan server aplikasinya: python app.py
6. Buka browser (Chrome/Edge) lalu masuk ke: http://127.0.0.1:5000

---

##  • Tampilan Dashboard SmartPOS

![gambar](Screenshot-Website-Project-Automation-System-Pert-15/ss1-automation-system-pert-15.png)

### Penjelasan :
```
Gambar di atas menampilkan halaman utama Dashboard SmartPOS dengan tombol pintas transaksi/produk/riwayat, ringkasan statistik (total jenis produk, total stok, transaksi hari ini, pendapatan hari ini), daftar stok rendah (<= 5), dan panel transaksi terakhir.
```

---

##  • Tampilan Kasir SmartPOS

![gambar](Screenshot-Website-Project-Automation-System-Pert-15/ss2-automation-system-pert-15.png)

### Penjelasan :
```
Gambar di atas menampilkan halaman Kasir dua kolom untuk memilih dan mencari produk, melihat indikator stok pada ikon keranjang, mengatur keranjang, menghitung total serta kembalian, memasukkan jumlah bayar, dan menyimpan transaksi.
```

---

##  • Tampilan Produk SmartPOS

![gambar](Screenshot-Website-Project-Automation-System-Pert-15/ss3-automation-system-pert-15.png)

### Penjelasan :
```
Gambar di atas menampilkan halaman manajemen Produk dengan fitur tambah produk, pencarian kode/nama, filter kategori, pengurutan kode, centang stok rendah, serta tabel harga Rupiah, badge stok, dan tombol edit/hapus.
```

---

##  • Tampilan Kategori SmartPOS

![gambar](Screenshot-Website-Project-Automation-System-Pert-15/ss4-automation-system-pert-15.png)

### Penjelasan :
```
Gambar di atas menampilkan halaman Kategori untuk menambah kategori baru serta mengelola daftar kategori yang ada (edit nama langsung, lihat jumlah produk, dan hapus kategori).
```

---

##  • Tampilan Riwayat Transaksi SmartPOS

![gambar](Screenshot-Website-Project-Automation-System-Pert-15/ss5-automation-system-pert-15.png)

### Penjelasan :
```
Gambar di atas menampilkan halaman Riwayat Transaksi dengan fitur ekspor Excel, pencarian kode transaksi, filter tanggal, serta tabel transaksi lengkap dengan tombol detail dan hapus.
```

---

##  • Tampilan Backup Database SmartPOS

![gambar](Screenshot-Website-Project-Automation-System-Pert-15/ss6-automation-system-pert-15.png)

### Penjelasan :
```
Gambar di atas menampilkan halaman Backup Database untuk membuat salinan konsisten menggunakan SQLite Connection.backup() serta melihat daftar file backup beserta ukuran dan tombol unduh.
```
