# Peramalan Radiasi Surya Multi-Horizon Berbasis Data Meteorologi Multivariat Menggunakan Arsitektur Hibrida 1D CNN-LSTM di Provinsi Banten

Repositori ini berisi kode sumber, dataset hasil ekstraksi otomatis API NASA POWER, serta artefak evaluasi eksperimen peramalan *Global Horizontal Irradiance* (GHI) pada horizon waktu $t+1$, $t+6$, dan $t+24$ jam di Provinsi Banten menggunakan arsitektur *deep learning* hibrida **1D CNN-LSTM**.

## 1. Struktur Repositori
* `*.ipynb` — Notebook Google Colab lengkap (pengambilan data API NASA POWER, *preprocessing*, pelatihan 4 skenario model, visualisasi, dan ekstraksi analisis kesalahan).
* `tabel_ringkasan_model.csv` — Perbandingan jumlah parameter, waktu latih, dan metrik agregat seluruh model.
* `tabel_rincian_per_horizon.csv` — Rincian nilai RMSE, MAE, dan $R^2$ untuk setiap horizon ($t+1$, $t+6$, dan $t+24$ jam).
* `tabel_5_kesalahan_prediksi.csv` — Daftar 5 sampel waktu uji dengan deviasi prediksi terbesar.
* `viz1_kurva_loss.png` — Kurva *Training Loss* vs *Validation Loss* seluruh model.
* `viz2_timeseries_prediksi.png` — Grafik deret waktu GHI aktual vs prediksi model usulan.
* `viz3_bar_rmse_horizon.png` — Diagram batang perbandingan RMSE per horizon waktu.
* `peta_lokasi_banten.png` & `peta_interaktif_banten.html` — Peta titik pengamatan dan cakupan grid satelit NASA POWER ($0,5^\circ \times 0,5^\circ$) di Provinsi Banten.
* `requirements.txt` — Daftar pustaka Python yang dibutuhkan untuk menjalankan ulang eksperimen.

## 2. Dataset & Pengaturan Reproduksibilitas
* **Sumber Data:** API Resmi [NASA POWER](https://nasa.gov) (Resolusi per jam, periode 1 Januari 2022 – 31 Desember 2024, total $26.304$ jam).
* **Lokasi Studi:** Provinsi Banten ($\text{Latitude } -6,1200^\circ\text{ LS}$, $\text{Longitude } 106,1500^\circ\text{ BT}$).
* **Fitur Input (9 Variabel):** `ALLSKY_SFC_SW_DWN` (GHI), `T2M`, `RH2M`, `WS10M`, `PS`, serta fitur siklikal `hour_sin`, `hour_cos`, `day_sin`, dan `day_cos` dengan panjang *sliding window* 24 jam.
* **Pengaturan Eksperimen Tetap:** `SEED = 42`, Optimizer `Adam (lr=0.001)`, Loss `MSE`, Batch Size `64`, dan *Early Stopping* (`patience=7`).

## 3. Cara Menjalankan Ulang Penelitian
1. **Melalui Google Colab (Direkomendasikan):**
   * Buka file `.ipynb` di repositori ini, klik tombol **Open in Colab** (atau unggah manual ke Google Colab), lalu klik **Runtime** → **Run all**. Kode akan otomatis mengunduh data dari server NASA POWER dan mereplikasi seluruh tabel serta grafik.
2. **Melalui Lingkungan Lokal (Python):**
   ```bash
   git clone https://github.com
cd banten-ghi-hybrid-dl
pip install -r requirements.txt
jupyter notebook
