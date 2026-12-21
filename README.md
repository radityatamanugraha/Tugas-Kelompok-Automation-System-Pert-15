# Tugas Kelompok SmartPos Aplikasi Kasir & Manajemen Produk (Flask + SQLite)

|Nama|NIM|Kelas|Mata Kuliah|
|----|---|-----|------|
|**Radityatama Nugraha**|**312310644**|**I.23.1C**|**Automation System**|
|**Arbi Bagaskara Putra**|**312310671**|**I.23.1C**|**Automation System**|

---

## Soal Projek Praktikum :
- Teknologi & Aturan Wajib: Menggunakan Flask dan modul bawaan SQLite (sqlite3) tanpa ORM (tanpa SQLAlchemy, tanpa MySQL/PostgreSQL, dan tanpa framework JS frontend seperti React/Vue/Angular/Node.js). Harga disimpan sebagai INTEGER Rupiah, menggunakan parameterized query (?), antarmuka Bahasa Indonesia, serta komentar pada query SQL penting.
- Pengembangan Nyata: Melakukan pengembangan nyata di luar perubahan warna/teks saja—meliputi penataan antarmuka bertema slate navy berborder tegas, katalog & pengurutan produk sehari-hari, dukungan payload JSON pada checkout kasir, penghapusan transaksi beserta detailnya secara aman, serta perapian tata letak dan autocomplete form.
- Pengujian & Presentasi: Memastikan seluruh skenario wajib berjalan baik (inisialisasi DB & seed tanpa duplikasi, CRUD produk & penolakan kode duplikat, pencarian & filter, transaksi multi-item, pengurangan stok, penolakan saat stok/pembayaran kurang, rollback saat gagal, penyimpanan snapshot harga/nama di detail_transaksi, export Excel, backup & unduh DB, serta navigasi seluruh menu).

---

## Cara Menjalankan Aplikasi :
1. Buka terminal di VS Code (Ctrl + `) lalu masuk ke folder proyek: cd "praktikum\smartpos copy"
2. Aktifkan virtual environment (jika menggunakan .venv di Windows): .venv\Scripts\activate
3. Install dependensi jika belum terpasang: pip install -r requirements.txt
4. Inisialisasi database dan seed data awal (aman dijalankan berulang): python init_db.py
5. Jalankan server Flask lokal: python app.py
6. Buka browser (Chrome/Edge) lalu akses alamat berikut: [http://127.0.0.1:5000](http://127.0.0.1:5000)
