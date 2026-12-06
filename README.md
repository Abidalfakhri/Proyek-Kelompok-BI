# Retail Sales & Customer Behavior Analysis

Proyek Business Intelligence ini menggunakan dataset **Dunnhumby – The Complete Journey** untuk menganalisis performa penjualan dan perilaku pelanggan pada data ritel. Analisis dilakukan menggunakan Python pada Jupyter Notebook, kemudian hasil pengolahannya digunakan untuk membangun dashboard interaktif di Microsoft Power BI.

## Tujuan Proyek

Proyek ini bertujuan untuk memahami pola penjualan, produk yang berkontribusi terhadap penjualan, perilaku transaksi pelanggan, penggunaan promosi dan diskon, serta karakteristik demografi rumah tangga.

## Ruang Lingkup Analisis

Analisis dibagi menjadi lima bagian:

1. **Sales Performance** – perkembangan penjualan dan transaksi berdasarkan periode waktu, aktivitas penjualan per jam, serta performa toko.
2. **Product & Category** – performa department, kategori/komoditas, dan produk berdasarkan penjualan, termasuk perbandingan National Brand dan Private Brand.
3. **Customer Behavior** – karakteristik basket/transaksi dan ringkasan aktivitas belanja rumah tangga.
4. **Promotion & Discount** – penggunaan diskon, penukaran kupon, serta perbandingan penjualan berdasarkan catatan promosi display dan mailer.
5. **Customer Demographics** – perbandingan pengeluaran berdasarkan pendapatan, ukuran rumah tangga, jumlah anak, dan kelompok usia.

Dashboard Power BI disusun dalam enam halaman:

- Executive Overview
- Sales Performance
- Product & Category
- Customer Behavior
- Promotion & Discount
- Customer Demographics

## Dataset

Sumber dataset: [Dunnhumby – The Complete Journey (Kaggle)](https://www.kaggle.com/datasets/frtgnn/dunnhumby-the-complete-journey)

Dataset berisi data transaksi ritel dan informasi pendukung, seperti produk, demografi rumah tangga, kampanye, kupon, serta data promosi. Notebook menggunakan file CSV berikut:

- `transaction_data.csv`
- `product.csv`
- `hh_demographic.csv`
- `campaign_desc.csv`
- `campaign_table.csv`
- `coupon.csv`
- `coupon_redempt.csv`
- `causal_data.csv`

Dataset mencakup sekitar 2.500 rumah tangga dan kurang lebih 2,6 juta baris transaksi. Data demografi hanya tersedia untuk sebagian rumah tangga. Selain itu, `DAY` dan `WEEK_NO` merupakan indeks waktu dalam dataset, bukan tanggal kalender.

**Catatan:** File dataset mentah tidak disertakan dalam repository. Unduh dataset melalui Kaggle atau jalankan notebook agar dataset diunduh menggunakan `kagglehub`.

## Struktur Repository

```text
retail-sales-customer-behavior-analysis/
├── Dunnhumby Analysis.ipynb
├── Dunnhumby_Dashboard.pbix
├── README.md
├── requirements.txt
└── output/
    ├── kpi_summary.csv
    ├── sales_monthly.csv
    ├── sales_weekly.csv
    ├── sales_by_hour.csv
    ├── sales_by_department.csv
    ├── sales_by_commodity.csv
    ├── top_products.csv
    ├── basket_level.csv
    ├── household_summary.csv
    ├── discount_monthly.csv
    ├── campaign_redemption.csv
    └── promo_display_mailer.csv  (jika tersedia)
```

Folder `output/` berisi hasil analisis dalam format CSV yang diekspor oleh notebook dan digunakan sebagai sumber data dashboard Power BI. File `promo_display_mailer.csv` dibuat jika data promosi berhasil diproses.

## Teknologi yang Digunakan

- Python
- Jupyter Notebook
- Pandas dan NumPy
- Matplotlib dan Seaborn
- SciPy
- KaggleHub
- Microsoft Power BI

## Cara Menjalankan Notebook

### 1. Clone repository

```bash
git clone https://github.com/Abidalfakhri/Proyek-Kelompok-BI.git
cd Proyek-Kelompok-BI
```

Ganti `USERNAME` dan `NAMA-REPOSITORY` sesuai alamat repository GitHub yang digunakan.

### 2. Install library

Pastikan Python sudah terpasang, kemudian jalankan:

```bash
pip install -r requirements.txt
```

### 3. Jalankan notebook

Buka file `Dunnhumby Analysis.ipynb` menggunakan Jupyter Notebook, JupyterLab, atau Google Colab. Jalankan cell secara berurutan dari atas ke bawah.

Notebook akan mencoba mengunduh dataset dari Kaggle menggunakan `kagglehub`. Jika pengunduhan otomatis tidak berhasil, unduh dataset dari tautan Kaggle di atas, ekstrak file CSV, lalu sesuaikan variabel `DATA_DIR` pada notebook dengan lokasi folder dataset.

### 4. Hasil analisis

Setelah seluruh cell berhasil dijalankan, notebook akan membuat folder `output/` yang berisi tabel hasil analisis dalam format CSV. Notebook juga membuat arsip `dunnhumby_output.zip` yang berisi folder output.

## Menggunakan Data pada Power BI

1. Buka file `Dunnhumby_Dashboard.pbix` menggunakan Microsoft Power BI Desktop.
2. Jika Power BI meminta lokasi file sumber, arahkan kembali sumber data ke file CSV yang sesuai di folder `output/`.
3. Pilih **Refresh** untuk memperbarui data setelah sumber CSV terhubung.
4. Gunakan navigasi halaman dashboard untuk melihat ringkasan dan masing-masing bagian analisis.

Jika repository dipindahkan ke komputer lain, lokasi sumber CSV pada Power BI mungkin perlu disesuaikan kembali melalui pengaturan data source.

## Metrik Utama

Notebook menghitung metrik utama berikut:

- Total Sales
- Total Transactions
- Total Households
- Total Quantity
- Average Basket Value
- Avg Items / Basket
- Total Discount
- Coupon Redemption Rate

## Catatan dan Keterbatasan

- Data demografi hanya mencakup sebagian rumah tangga (sekitar 801 dari sekitar 2.500 rumah tangga). Oleh karena itu, hasil analisis demografi tidak dapat dianggap mewakili seluruh rumah tangga dalam dataset.
- `DAY` dan `WEEK_NO` merupakan indeks waktu, sehingga tidak boleh langsung dianggap sebagai tanggal kalender.
- Analisis display dan mailer bersifat deskriptif. Perbedaan penjualan antarjenis promosi tidak dengan sendirinya membuktikan hubungan sebab-akibat.
- Hasil numerik yang ditampilkan bergantung pada proses preprocessing dan eksekusi notebook.

## Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | Ahmad Fazri Berutu | 241401015 |
| 2 | M Abid Alfakhri Seniawan | 241401084 |
| 3 | Zulfikri Harahap | 241401123 |
| 4 | Rekhi Wirya Adjie | 241401099 |
| 5 | Juan Carlos Simanungkalit | 241401117 |

---

Proyek ini dibuat untuk memenuhi tugas Proyek Akhir mata kuliah Business Intelligence.
