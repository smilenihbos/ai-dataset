# Prediksi Harga dan Kelayakan Beli Laptop Mahasiswa Kendari

Komparasi Ridge Regression dan CatBoost berbasis Forward Chaining dan Certainty Factor.

Proyek Final (UAS) Kecerdasan Buatan
Muhammad Akbar Al Badawi (E1E125085), Teknik Informatika, Universitas Halu Oleo

## Cara kerja
1. Data laptop dibersihkan dari 7 berkas CSV daring (9.995 baris setelah praproses).
2. Ridge Regression dan CatBoost dilatih dan dibandingkan (80:20 dan validasi silang 5-lipatan).
3. CatBoost memprediksi harga wajar.
4. Harga wajar dan input pengguna diproses oleh 19 aturan Forward Chaining dengan Certainty Factor.
5. Status kelayakan beli ditampilkan lewat antarmuka Gradio.

## Cara menjalankan
1. Buka `Proyek_KB_Laptop_Kendari_FINAL.ipynb` di Google Colab.
2. Pilih Runtime > Run all. Notebook mengambil data secara otomatis.
3. Buka tautan Gradio yang muncul (tautan sementara).

## Hasil pada data uji
| Metrik | Ridge | CatBoost |
|---|---|---|
| MAE | Rp5,07 juta | Rp4,20 juta |
| RMSE | Rp8,04 juta | Rp6,05 juta |
| R² | 0,612 | 0,780 |
| MdAPE | 29,1% | 23,3% |
| F1-macro segmen harga | 0,594 | 0,649 |

## Data dan lisensi
Salinan data: https://github.com/smilenihbos/ai-dataset

| Berkas | Sumber asli | Lisensi |
|---|---|---|
| Cleaned_Laptop_data_2022.csv | Kaggle / Flipkart India 2022 | CC0: Public Domain |
| laptops_cleaned_v1_maret 25.csv | Flipkart India Marketplace | DbCL v1.0 |
| laptops_desember 2025.csv | Kaggle / India Laptops | CC0: Public Domain |
| april 2024.csv | Kaggle / eBay US Scraping | CC0 / ODbL |
| raw_ebay_april 2024.csv | Kaggle / eBay US Raw | CC0 / ODbL |
| laptops_2023.csv | Kaggle / Muhammet Varici | CC BY-SA 4.0 |
| laptop_scrap_data_april 2026.csv | BestBuy & Amazon US Scraping | CC BY 4.0 |

## Keterbatasan
- Data bukan harga pasar Kendari, dan konversi memakai kurs tetap asumsi.
- Aturan dan nilai CF belum divalidasi pakar.
- Galat terbesar pada segmen Terjangkau (MdAPE 30,0%).

Penggunaan AI dijelaskan di `PERNYATAAN_AI.md`.
