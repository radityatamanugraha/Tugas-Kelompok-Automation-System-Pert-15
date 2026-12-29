# Tugas Kelompok UAS Automation System Pipeline Otomasi Data & Pelaporan <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg" width="45" align="absmiddle">

| Nama | NIM | Kelas | Mata Kuliah |
| :--- | :--- | :--- | :--- |
| **Radityatama Nugraha** | **312310644** | **I.23.1C** | **Automation System** |
| **Arbi Bagaskara Putra** | **312310671** | **I.23.1C** | **Automation System** |

---

## Soal Projek UAS :
- Pipeline Python untuk scraping data produk dari `webscraper.io`, konversi harga ke Rupiah (kurs `16000`), deduplikasi, simpan ke SQLite (`sqlite3`), dan opsi sinkronisasi Google Sheets (otomatis `SKIPPED` jika belum dikonfigurasi).
- Menghasilkan laporan Excel (`Price_Report`, `Summary`, `OCR_Results`), `notification_log.txt`, `hasil_ocr.txt`, serta cadangan di `backup/`.
- Diverifikasi dengan unit test (`unittest`) untuk parsing harga, deduplikasi, database, dan laporan Excel.

---

## Cara Menjalankan Aplikasi :
1. Buka terminal di VS Code (`Ctrl + ~`) lalu masuk ke folder proyek: `cd "UAS_Project_Kelompok_Automation-System"`
2. Aktifkan lingkungan Python proyek (kalau pakai `.venv` di Windows PowerShell): `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned; .\.venv\Scripts\Activate.ps1`
3. Pasang paket yang dibutuhkan (cukup sekali kalau belum ada): `pip install -r requirements.txt`
4. Reset database lama lalu jalankan pipeline utama: `Remove-Item database\project.db -Force -ErrorAction SilentlyContinue; python main.py`
5. Jalankan unit test: `python -m unittest discover -s tests -v`
6. Periksa artefak keluaran & buka `output\laporan.xlsx` di Excel/LibreOffice Calc serta `output\notification_log.txt`.

---

## • Eksekusi Pipeline & Alert (`main.py`)

![gambar](images/ss1-pipeline_2.png)

### Penjelasan :

Menunjukkan reset database, eksekusi pipeline utama, status Google Sheets `SKIPPED`, 3 alert produk unik beserta nominal IDR dan timestamp, serta pesan selesai.

---

## • Hasil Unit Test (`unittest`)

![gambar](UAS_Project_Kelompok_Automation-System/images/ss2-tests.png)

### Penjelasan :

Menunjukkan 3 unit test utama (`test_clean_and_validate_deduplicates`, `test_database_and_excel_report`, `test_parse_price_idr`) lulus dengan status `OK`.

---

## • Daftar Artefak (`output/` & `backup/`)

![gambar](images/ss3-artifacts.png)

### Penjelasan :

Menunjukkan file keluaran di `output/` (`hasil_ocr.txt`, `laporan.xlsx`, `notification_log.txt`) dan cadangan di `backup/` (`backup_data.zip`, `database_backup.db`) beserta waktu pembuatannya.

---

## • Laporan Excel (`laporan.xlsx`)

![gambar](images/ss4-excel.png)

### Penjelasan :

Menunjukkan isi tabel `Price_Report` (SKU, nama produk, toko, harga IDR, waktu ambil, URL) serta tab `Summary` dan `OCR_Results`.

---

## • Log Notifikasi (`notification_log.txt`)

![gambar](images/ss4-log_2.png)

### Penjelasan :

Menunjukkan riwayat alert di `output/notification_log.txt`, dengan baris paling bawah yang sesuai dengan produk dan timestamp pada `laporan.xlsx`.
