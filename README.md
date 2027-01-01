# Analisis Data Penjualan Retail (Superstore Dataset) — Cleaning & EDA

**Disusun oleh:** Anas Abi Hamzah (NIM: 2323107002)  
**Program Studi:** Bisnis Digital — Universitas Cendekia Abditama  
**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), Google Colab  

---

## 1. Latar Belakang Proyek
Proyek ini merupakan bagian dari portofolio Data Analyst yang berfokus pada proses pembersihan data (*Data Cleaning*) dan analisis data eksploratif (*Exploratory Data Analysis / EDA*). Tujuan utamanya adalah mengidentifikasi pola penjualan, produk penyumbang kerugian, serta pengaruh kebijakan diskon terhadap profitabilitas bisnis retail.

## 2. Sumber & Lisensi Dataset
* **Nama Dataset:** Superstore Dataset (`Sample - Superstore.csv`)
* **Jumlah Data:** 9.994 baris dan 21 kolom
* **Sumber:** [Kaggle — Superstore Dataset (Vivek Chowdhury)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
* **Lisensi:** CC0: Public Domain (Gratis dan terbuka untuk penggunaan edukasi maupun portofolio publik)

## 3. Langkah Data Cleaning & Feature Engineering
1. **Inspeksi Awal:** Memeriksa struktur tipe data, *missing values*, dan baris duplikat.
2. **Penanganan Duplikat:** Menghapus baris duplikat menggunakan `drop_duplicates()` untuk menjaga akurasi agregasi.
3. **Standardisasi Tipe Data:** Mengonversi kolom `Order Date` dan `Ship Date` ke format `datetime`.
4. **Pembersihan Kolom:** Menghapus kolom `Row ID` yang tidak relevan untuk analisis bisnis.
5. **Feature Engineering:** Menambahkan kolom `Order Year`, `Order Month`, `Shipping Days`, dan `Profit Margin (%)` untuk memperdalam analisis.

---

## 4. Visualisasi Data & Insight Utama

### A. Tren Penjualan & Profit Tahunan
<img width="884" height="484" alt="1_tren_tahunan" src="https://github.com/user-attachments/assets/3e78c3dc-369e-4e00-8365-981345285e40" />

> **Insight:** Total penjualan (*Sales*) dan keuntungan (*Profit*) menunjukkan tren pertumbuhan positif yang konsisten dari tahun 2014 hingga 2017, dengan lonjakan terbesar pada periode 2016–2017.

### B. Perbandingan Sales & Profit per Kategori Produk
<img width="884" height="484" alt="2_kategori_produk" src="https://github.com/user-attachments/assets/0bae5f7a-e30a-4bd2-b7b7-79e5ce4a1fcf" />

> **Insight:** Kategori **Technology** dan **Office Supplies** mendominasi perolehan profit. Sebaliknya, kategori **Furniture** memiliki penjualan tinggi tetapi menyumbang profit paling kecil, mengindikasikan adanya kebocoran margin.

### C. Sub-Kategori Paling Menguntungkan vs Merugikan
<img width="984" height="583" alt="3_subkategori_profit" src="https://github.com/user-attachments/assets/a4bf9919-f7d9-418c-8119-94e54a9c129f" />

> **Insight:** **Copiers**, **Phones**, dan **Accessories** adalah penyumbang profit terbesar. Di sisi lain, **Tables**, **Bookcases**, dan **Supplies** mencatatkan kerugian (*profit* negatif), dengan **Tables** sebagai penyumbang kerugian terdalam.

### D. Pengaruh Diskon terhadap Profitabilitas
<img width="884" height="484" alt="4_diskon_vs_profit" src="https://github.com/user-attachments/assets/5ae4e1aa-2fd8-41dc-8a40-3d4614f4c6dd" />

> **Insight:** Transaksi dengan diskon **di atas 20% (> 0.2)** secara konsisten menghasilkan kerugian (*profit* negatif). Semakin besar diskon yang diberikan (rentang 40%–80%), kerugian yang ditanggung perusahaan semakin besar.

### E. Performa Penjualan per Wilayah & Segmen Pelanggan
<img width="793" height="484" alt="5_heatmap_region" src="https://github.com/user-attachments/assets/894c0c1d-1dc8-4757-b6ec-01c763e57933" />

> **Insight:** Segmen **Consumer** di wilayah **West** dan **East** mendominasi total pendapatan, sedangkan wilayah **South** memiliki penjualan terendah di seluruh segmen.

---

## 5. Ringkasan Temuan Utama (Key Insights)
* **Pertumbuhan Positif:** Penjualan dan profit terus bertumbuh dari tahun 2014 hingga 2017.
* **Ketimpangan Margin Furniture:** Kategori *Furniture* memiliki penjualan tinggi namun profit paling rendah akibat kerugian besar pada sub-kategori **Tables** dan **Bookcases**.
* **Batas Kritis Diskon:** Pemberian diskon di atas **20%** secara konsisten menyebabkan transaksi merugi.
* **Pasar Utama:** Wilayah **West** dan **East** pada segmen **Consumer** adalah mesin pendapatan utama perusahaan.

## 6. Rekomendasi Bisnis
1. **Batasi Diskon Maksimal 20%:** Terapkan persetujuan manajerial khusus untuk diskon di atas 20%, terutama pada kategori *Furniture*.
2. **Evaluasi Sub-Kategori Merugi:** Lakukan negosiasi ulang dengan *supplier* atau evaluasi strategi *bundling* untuk produk **Tables** dan **Bookcases** agar tidak terus menggerus profit.
3. **Fokus Promosi Produk Margin Tinggi:** Alokasikan anggaran pemasaran lebih besar pada sub-kategori **Copiers**, **Phones**, dan **Accessories** di wilayah **South** untuk mendongkrak penjualan regional.

## 7. Transparansi Penggunaan AI
Dalam pengerjaan proyek ini, saya menggunakan asisten AI (Gemini) sebagai rekan diskusi teknis untuk membantu menyusun kerangka kode Python (*cleaning* & visualisasi) dan merapikan struktur dokumentasi. **Kontribusi saya** meliputi pemilihan topik dan dataset, eksekusi dan validasi kode secara langsung di Google Colab, verifikasi hasil grafik terhadap data mentah, serta penyusunan interpretasi dan presentasi proyek.
