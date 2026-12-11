# SUPERSTORE SALES ANALYSIS
### Business Intelligence & Data Analytics Portfolio Project

<p align="center">
  **Sales Performance Analysis Using Microsoft Power BI**
</p>

---

## 1. Project Overview

Superstore Sales Analysis merupakan proyek Business Intelligence yang bertujuan menganalisis data transaksi penjualan untuk memahami performa bisnis dan menghasilkan insight yang mendukung pengambilan keputusan.

Proyek ini menggunakan Microsoft Power BI untuk melakukan pengolahan data, perhitungan metrik bisnis, analisis penjualan, serta pembuatan dashboard interaktif.

Analisis mencakup tren penjualan tahunan, kategori produk, profitabilitas, performa wilayah, jumlah pesanan, dan rata-rata nilai transaksi.

## 2. Business Objectives

Tujuan proyek ini adalah:

- Menganalisis perkembangan penjualan dari tahun ke tahun.
- Mengidentifikasi kategori produk dengan kontribusi penjualan tertinggi.
- Mengevaluasi keuntungan berdasarkan kategori produk.
- Mengetahui wilayah dengan performa penjualan terbaik.
- Mengukur jumlah pesanan dan rata-rata nilai transaksi.
- Menghasilkan rekomendasi bisnis berdasarkan data.

## 3. Dataset Description

Dataset yang digunakan adalah **Sample - Superstore.csv**.

Dataset berisi informasi transaksi penjualan yang mencakup:

| Column | Description |
|---|---|
| Order ID | Identitas pesanan |
| Order Date | Tanggal pemesanan |
| Customer Name | Nama pelanggan |
| Product Name | Nama produk |
| Category | Kategori produk |
| Sales | Nilai penjualan |
| Quantity | Jumlah produk |
| Discount | Diskon |
| Profit | Keuntungan |
| Region | Wilayah penjualan |

Dataset: [`Sample - Superstore.csv`](dataset/Sample%20-%20Superstore.csv)

## 4. Data Cleaning & Preparation

Proses persiapan data dilakukan menggunakan Power Query pada Microsoft Power BI.

Tahapan meliputi pemeriksaan tipe data, nilai kosong, duplikasi, konsistensi format, serta persiapan tabel untuk analisis.

Dokumentasi lengkap: [Data Cleaning & Preparation](documentation/data-cleaning.md)

## 5. Dashboard Visualization

Dashboard dikembangkan menggunakan Microsoft Power BI untuk menampilkan informasi penjualan secara interaktif.

### Dashboard Preview

![Superstore Sales Dashboard](dashboard/dashboard.png)

Dashboard menyediakan informasi utama berupa:

- Total Sales
- Total Orders
- Average Order Value (AOV)
- Sales by Year
- Sales by Product Category
- Sales by Region

## 6. Business Analysis

Enam analisis utama yang dilakukan dalam proyek ini:

| No. | Analysis | Objective |
|---|---|---|
| 1 | Sales Performance by Year | Menganalisis tren penjualan tahunan |
| 2 | Sales by Product Category | Membandingkan penjualan setiap kategori |
| 3 | Profit by Category | Mengevaluasi keuntungan setiap kategori |
| 4 | Sales by Region | Membandingkan performa wilayah |
| 5 | Total Orders | Mengukur jumlah pesanan |
| 6 | Average Order Value | Mengukur rata-rata nilai pesanan |

Dokumentasi: [Business Analysis](documentation/business-analysis.md)

## 7. Key Business Findings

Berdasarkan hasil analisis, diperoleh beberapa temuan utama:

### Sales Performance by Year

| Year | Total Sales |
|---|---:|
| 2014 | $480,000 |
| 2015 | $470,000 |
| 2016 | $610,000 |
| 2017 | $730,000 |

Tahun 2017 memiliki penjualan tertinggi selama periode analisis.

### Sales by Product Category

| Category | Total Sales |
|---|---:|
| Furniture | $741,999.80 |
| Office Supplies | $719,047.03 |
| Technology | $836,154.03 |

Technology merupakan kategori dengan kontribusi penjualan tertinggi.

### Profit by Category

| Category | Total Profit |
|---|---:|
| Furniture | $18,451.27 |
| Office Supplies | $122,490.80 |
| Technology | $145,454.95 |

Technology menghasilkan keuntungan tertinggi, sedangkan Furniture menghasilkan keuntungan terendah.

### Sales by Region

| Region | Total Sales |
|---|---:|
| Central | $501,239.89 |
| East | $678,781.24 |
| South | $391,721.91 |
| West | $725,457.82 |

West menjadi wilayah dengan penjualan tertinggi, sedangkan South memiliki penjualan terendah.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Orders | 5,000 |
| Average Order Value | $458.61 |

Dokumentasi: [Business Findings](documentation/business-findings.md)

## 8. Business Recommendations

Berdasarkan hasil analisis, beberapa rekomendasi bisnis yang dapat dipertimbangkan:

1. **Sales Growth:** Mempertahankan pertumbuhan penjualan dan mengevaluasi periode dengan penjualan rendah.
2. **Product Strategy:** Mengoptimalkan kategori Technology yang memberikan kontribusi penjualan dan keuntungan tertinggi.
3. **Profitability:** Mengevaluasi profitabilitas kategori Furniture untuk meningkatkan keuntungan.
4. **Regional Strategy:** Mengembangkan strategi pemasaran di wilayah South dan mempertahankan performa wilayah West.
5. **Transaction Value:** Mengembangkan strategi bundling dan cross-selling untuk meningkatkan nilai transaksi pelanggan.

Dokumentasi: [Business Recommendations](documentation/business-recommendations.md)

## 9. Conclusion

Proyek Superstore Sales Analysis menunjukkan bagaimana data transaksi dapat digunakan untuk mengevaluasi performa bisnis melalui pendekatan Business Intelligence.

Dengan Microsoft Power BI, data penjualan dapat diolah menjadi informasi visual yang membantu mengidentifikasi tren penjualan, kontribusi kategori produk, keuntungan, dan performa wilayah.

Hasil analisis dapat digunakan sebagai dasar untuk menyusun strategi bisnis dan mendukung pengambilan keputusan berbasis data.

## 10. Tools & Technologies

| Tools | Usage |
|---|---|
| Microsoft Power BI | Dashboard dan visualisasi data |
| Power Query | Data cleaning dan transformation |
| DAX | Perhitungan dan business metrics |
| CSV | Dataset |
| GitHub | Dokumentasi dan portfolio project |

---

**Project:** Superstore Sales Analysis  
**Category:** Business Intelligence & Data Analytics  
**Tools:** Power BI, Power Query, DAX, GitHub  
**Project Status:** Dashboard & Analysis Completed

