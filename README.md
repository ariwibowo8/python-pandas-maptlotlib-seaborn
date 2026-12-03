# python-pandas-maptlotlib-seaborn

# Eksplorasi Data Penjualan Amazon (EDA)

Analisis eksplorasi data (EDA) pada dataset produk Amazon menggunakan **Python (Pandas, Matplotlib, Seaborn)**. Proyek ini mencakup pembersihan data, analisis rating produk, hubungan harga asli dengan harga diskon, dan sebaran produk per kategori.

## Tujuan

- Membersihkan data mentah agar siap dianalisis
- Memahami sebaran rating produk
- Melihat hubungan antara harga asli dan harga setelah diskon
- Mengetahui kategori dengan jumlah produk terbanyak

## Dataset

- File: [`amazon.csv`](amazon.csv)
- Isi: data produk Amazon (nama produk, kategori, harga asli, harga diskon, persentase diskon, rating, dan jumlah rating)
- Catatan: kolom harga (₹) dan diskon (%) pada data asli bertipe teks, sehingga perlu dibersihkan sebelum dianalisis

## Tools

| Tool | Kegunaan |
|------|----------|
| Python | Bahasa pemrograman utama |
| Pandas | Membersihkan dan mengolah data |
| Matplotlib | Membuat visualisasi |
| Seaborn | Membuat visualisasi statistik |
| Jupyter Notebook | Menjalankan dan mendokumentasikan analisis |

## Langkah Analisis

1. **Memuat data** dari `amazon.csv` dengan Pandas
2. **Memeriksa data**: struktur, tipe kolom, dan nilai yang kosong
3. **Membersihkan data**
   - Menghapus simbol ₹ dan tanda koma dari kolom harga dengan `.str.replace`
   - Menghapus simbol % dari kolom diskon
   - Mengubah tipe kolom menjadi `float64` agar bisa dihitung dan divisualisasikan
4. **Analisis dan visualisasi**
   - Distribusi rating produk
   - Korelasi harga asli dan harga diskon
   - 5 kategori dengan produk terbanyak

## Temuan Utama

- Mayoritas produk memiliki rating yang sangat baik (di atas 4.0)
- Ada korelasi positif antara harga asli dan harga diskon
- Hasil lengkap per kategori dapat dilihat di notebook

## Cara Menjalankan

1. Clone repository ini
   ```bash
   git clone https://github.com/ariwibowo8/python-pandas-maptlotlib-seaborn.git
   cd python-pandas-maptlotlib-seaborn
   ```
2. Install library yang dibutuhkan
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. Jalankan notebook
   ```bash
   jupyter notebook Amazon_Eda.ipynb
   ```

## Struktur Repository

```
.
├── Amazon_Eda.ipynb   # Notebook analisis
├── amazon.csv         # Dataset
└── README.md          # Dokumentasi proyek
```

## Yang Saya Pelajari

- Membersihkan kolom teks (harga dan persentase) menjadi angka dengan Pandas
- Membuat visualisasi dengan Matplotlib dan Seaborn
- Membaca pola dari data untuk menarik kesimpulan

## Kontak

**Ari Wibowo**
- GitHub: [@ariwibowo8](https://github.com/ariwibowo8)
- Portofolio: [ariwibowo8.github.io](https://ariwibowo8.github.io)
