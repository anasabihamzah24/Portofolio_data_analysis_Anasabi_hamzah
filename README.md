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

## 4. Ringkasan Temuan Utama (Key Insights)
* **Pertumbuhan Positif:** Penjualan dan profit terus bertumbuh dari tahun 2014 hingga 2017.
* **Ketimpangan Margin Furniture:** Kategori *Furniture* memiliki penjualan tinggi namun profit paling rendah akibat kerugian besar pada sub-kategori **Tables** dan **Bookcases**.
* **Batas Kritis Diskon:** Pemberian diskon di atas **20%** secara konsisten menyebabkan transaksi merugi.
* **Pasar Utama:** Wilayah **West** dan **East** pada segmen **Consumer** adalah mesin pendapatan utama perusahaan.

## 5. Rekomendasi Bisnis
1. **Batasi Diskon Maksimal 20%:** Terapkan persetujuan manajerial khusus untuk diskon di atas 20%, terutama pada kategori *Furniture*.
2. **Evaluasi Sub-Kategori Merugi:** Lakukan negosiasi ulang dengan *supplier* atau evaluasi strategi *bundling* untuk produk **Tables** dan **Bookcases** agar tidak terus menggerus profit.
3. **Fokus Promosi Produk Margin Tinggi:** Alokasikan anggaran pemasaran lebih besar pada sub-kategori **Copiers**, **Phones**, dan **Accessories** di wilayah **South** untuk mendongkrak penjualan regional.

## 6. Transparansi Penggunaan AI
Dalam pengerjaan proyek ini, saya menggunakan asisten AI (Gemini) sebagai rekan diskusi teknis untuk membantu menyusun kerangka kode Python (*cleaning* & visualisasi) dan merapikan struktur dokumentasi. **Kontribusi saya** meliputi pemilihan topik dan dataset, eksekusi dan validasi kode secara langsung di Google Colab, verifikasi hasil grafik terhadap data mentah, serta penyusunan interpretasi dan presentasi proyek.
