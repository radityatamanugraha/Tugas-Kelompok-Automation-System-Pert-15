# Tugas Kelompok SmartPos Aplikasi Kasir & Manajemen Produk <img src="https://upload.wikimedia.org/wikipedia/commons/6/61/HTML5_logo_and_wordmark.svg" width="50" align="absmiddle"> <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg" width="50" align="absmiddle">

| Nama | NIM | Kelas | Mata Kuliah |
| :--- | :--- | :--- | :--- |
| Radityatama Nugraha | 312310644 | I.23.1C | Automation System |
| Arbi Bagaskara Putra | 312310671 | I.23.1C | Automation System |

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

## • Tampilan Dashboard SmartPOS

![gambar](ss1-automation-system-pert-15.png)

### Penjelasan :
Halaman utama ini berfungsi sebagai ringkasan kondisi toko secara real-time setelah server lokal aktif. Di bagian atas ada tombol pintas untuk langsung memulai transaksi baru, mengelola produk, atau membuka riwayat. Empat kartu metrik merangkum jumlah jenis produk, total stok tersedia, transaksi hari ini, dan pendapatan hari ini. Di bagian bawah, panel Stok Rendah (<= 5) membantu kasir/admin melihat barang yang hampir habis beserta kategorinya, sedangkan panel Transaksi Terakhir menampilkan transaksi terbaru dengan tinggi kotak yang dijaga proporsional agar tidak memanjang kosong.

---

## • Tampilan Kasir SmartPOS

![gambar](ss2-automation-system-pert-15.png)

### Penjelasan :
Halaman transaksi dua kolom yang dirancang untuk mempercepat proses kasir. Kolom kiri menampilkan katalog produk dengan kotak pencarian serta indikator angka stok pada ikon keranjang (warna merah menandakan stok menipis). Kolom kanan berfungsi sebagai keranjang belanja yang menghitung total item, total harga Rupiah, dan kembalian secara otomatis, menyediakan tombol Kosongkan, menerima input Jumlah Bayar, serta mengirim data checkout ke backend untuk divalidasi ulang sebelum stok dipotong.

---

## • Tampilan Produk SmartPOS

![gambar](ss3-automation-system-pert-15.png)

### Penjelasan :
Halaman pengelolaan master barang (CRUD) yang mendukung tambah produk baru, pencarian berdasarkan kode atau nama, filter kategori, pengurutan (default berdasarkan kode produk), serta centang Stok rendah. Tabel menampilkan kode, nama, kategori, harga dalam Rupiah, indikator stok, dan tombol Edit/Hapus. Validasi kode unik mencegah duplikasi barang saat data disimpan.

---

## • Tampilan Kategori SmartPOS

![gambar](ss4-automation-system-pert-15.png)

### Penjelasan :
Halaman ini dipakai untuk mengelompokkan katalog agar lebih terstruktur. Pengguna dapat menambahkan kategori baru lewat form di sisi kiri (dengan autocomplete dimatikan agar tidak mengganggu input), lalu mengubah nama kategori langsung di tabel, melihat jumlah produk yang terhubung, atau menghapus kategori yang tidak dipakai.

---

## • Tampilan Riwayat Transaksi SmartPOS

![gambar](ss5-automation-system-pert-15.png)

### Penjelasan :
Halaman rekap penjualan untuk menelusuri transaksi berdasarkan kode transaksi maupun rentang tanggal, lengkap dengan tombol Export Excel untuk kebutuhan laporan. Setiap baris menampilkan kode, waktu transaksi, total, nominal bayar, dan kembalian. Tombol Detail dipakai untuk melihat rincian item (snapshot nama dan harga saat transaksi), sedangkan tombol Hapus menghapus detail transaksi terlebih dahulu sebelum transaksi utama agar relasi database tetap aman.

---

## • Tampilan Backup Database SmartPOS

![gambar](ss6-automation-system-pert-15.png)

### Penjelasan :
Halaman pencadangan data yang membuat salinan konsisten file SQLite menggunakan SQLite Connection.backup(), sehingga lebih aman dibanding menyalin file database aktif secara mentah. Daftar backup menampilkan nama file ber-timestamp, informasi waktu pembuatan, ukuran file, dan tombol Download untuk mengunduh arsip cadangan.

---

## Pembahasan Teknis Singkat (Untuk Evaluasi & Tanya Jawab) :
- Keamanan Query & Integritas Data: Seluruh query SQL memakai parameterized query (?) untuk mencegah SQL injection, sedangkan proses checkout dan penghapusan transaksi dijalankan dalam transaksi database agar bisa di-rollback jika terjadi kesalahan.
- Snapshot Harga & Nama: Penyimpanan nama dan harga satuan di tabel detail_transaksi menjaga agar nota dan rekap lama tidak berubah ketika harga master produk diedit di kemudian hari.
- Kesiapan Pengembangan Lanjutan: Jika dikembangkan ke sistem multi-kasir, tahap berikutnya adalah menambahkan pencatatan akun/kasir per transaksi, hak akses menu, serta penanganan konkurensi yang lebih ketat.
