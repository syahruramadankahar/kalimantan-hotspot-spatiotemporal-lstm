# Prediksi Titik Panas (Hotspot) Kebakaran Hutan di Pulau Kalimantan Menggunakan Stacked LSTM Multivariate

Repositori ini berisi kode program dan dataset untuk memprediksi jumlah titik panas (*hotspot*) serta arah pergeseran lokasinya di Pulau Kalimantan menggunakan metode *deep learning* **Stacked Long Short-Term Memory (LSTM) Multivariate**.

## Tentang Proyek Ini

Kebakaran hutan dan lahan (karhutla) di lahan gambut Pulau Kalimantan perlu dipantau sejak dini agar tidak meluas. Proyek ini membangun model kecerdasan buatan yang mempelajari pola titik panas harian dari data satelit selama lebih dari 11 tahun, lalu mengujinya dalam dua skenario utama:

1. **Prediksi Esok Hari (Main Experiment / H+1):**
   Memprediksi koordinat lokasi titik pusat api (`lat_pusat`, `lon_pusat`) dan jumlah titik panas untuk keesokan harinya, lalu mencocokkannya dengan **28 kabupaten/kota rawan karhutla** di Pulau Kalimantan menggunakan jarak *Euclidean*.

2. **Prediksi Jangka Panjang 1 sampai 30 Hari (Extended Experiment / Multi-Horizon):**
   Menguji ketahanan model dalam memprediksi jumlah titik panas secara langsung untuk 1 hingga 30 hari ke depan sekaligus, serta melihat seberapa jauh tingkat kesalahan prediksi meningkat seiring bertambahnya jarak hari.

## Struktur Folder

Sesuai dengan isi folder proyek (`EKSPERIMEN FINAL`), berikut adalah daftar file yang ada di dalamnya:

```text
EKSPERIMEN FINAL/
├── dataset_kalimantan_spasial_harian.csv   # Dataset harian bersih (4.199 hari) siap latih
├── eksperimen.ipynb                        # Notebook utama berisi seluruh kode program dan grafik
├── fire_archive_SV-C2_831865.rar           # Dataset mentah arsip satelit dari NASA FIRMS
└── README.md                               # Dokumentasi panduan proyek ini
```

*Catatan: Saat notebook dijalankan hingga sel pemetaan, file peta batas wilayah (`ne_10m_admin_1_states_provinces.zip`) dan file gambar hasil visualisasi akan otomatis tersimpan di dalam folder ini.*

## Sumber dan Penjelasan Dataset

* **Sumber Data Satelit:** NASA FIRMS (*Fire Information for Resource Management System*), menggunakan satelit Suomi NPP sensor VIIRS Collection 2 (C2) dengan resolusi spasial 375 meter.
  * Tautan resmi data: <https://www.earthdata.nasa.gov/data/instruments/viirs/viirs-i-band-375-m-active-fire-data>
* **File Data Mentah (`fire_archive_SV-C2_831865.csv`):**
  * Berisi **2.415.650 baris** rekaman titik panas untuk seluruh Indonesia dari **1 Januari 2015 sampai 30 Juni 2026**.
* **File Data Harian Siap Latih (`dataset_kalimantan_spasial_harian.csv`):**
  * Merupakan hasil penyaringan khusus wilayah daratan Pulau Kalimantan (*latitude* -4,5 sampai +4,5 derajat dan *longitude* 108,5 sampai 119,5 derajat) dengan membuang deteksi berkepercayaan rendah (`confidence != 'l'`).
  * Tersusun dalam **4.199 hari kalender** berturut-turut tanpa tanggal yang terlewat, dengan 5 fitur utama:
    * `total_hotspot`: Jumlah titik panas per hari (jika tidak ada titik panas, diisi `0`).
    * `lat_pusat` dan `lon_pusat`: Titik tengah koordinat lintang dan bujur harian (hari kosong diisi dengan interpolasi linear).
    * `mean_brightness`: Rata-rata suhu kecerahan permukaan dalam satuan Kelvin (hari kosong diisi nilai median historis).
    * `mean_frp`: Rata-rata kekuatan energi radiasi api atau *Fire Radiative Power* dalam satuan Megawatt (hari kosong diisi `0.0`).

## Ringkasan Hasil Evaluasi Model

Model dilatih menggunakan pembagian data secara berurutan: **80% data latih (3.359 hari)** dan **20% data uji (840 hari)**, memakai jendela pengamatan 30 hari ke belakang (*look-back window*), transformasi **Log-MinMax Scaling**, dan fungsi kerugian **Huber Loss**.

| Skenario Uji | Target / Horison Prediksi | MAE | RMSE | sMAPE (%) |
| :--- | :--- | :---: | :---: | :---: |
| **Main Experiment (H+1)** | Koordinat Lintang / Latitude (derajat) | 0,6677 | 0,8823 | 17,35* |
| **Main Experiment (H+1)** | Koordinat Bujur / Longitude (derajat) | 1,4336 | 1,8035 | 1,26 |
| **Main Experiment (H+1)** | Jumlah Titik Panas (titik) | 63,92 | 213,92 | 26,22† |
| **Extended Experiment** | Hari ke-1 (H+1) | 71,40 | 232,93 | 28,30† |
| **Extended Experiment** | Hari ke-3 (H+3) | 76,10 | 242,86 | 30,99† |
| **Extended Experiment** | Hari ke-7 (H+7) | 78,67 | 247,87 | 31,98† |
| **Extended Experiment** | Hari ke-30 (H+30) | 81,46 | 248,81 | 34,21† |

*\*Dihitung dengan pergeseran datum +4,5 derajat agar terhindar dari pembagian mendekati nol di sekitar garis khatulistiwa.*
*†Dihitung menggunakan skala logaritmik tergeser $\ln(1 + x) + 1$.*

**Kesimpulan Praktis:**
* Model paling akurat digunakan untuk peringatan dini jangka pendek (**1 sampai 3 hari ke depan**) dengan pembaruan data setiap hari.
* Proyeksi jangka menengah (**7 sampai 30 hari ke depan**) lebih cocok dipakai untuk memantau arah tren umum kenaikan atau penurunan titik panas, bukan untuk menebak angka pastinya.

## Pustaka (Dependensi) yang Dibutuhkan

Pastikan komputer Anda sudah terinstal **Python 3.10 atau versi lebih baru**, beserta pustaka berikut:

* `numpy` (pengolahan array numerik)
* `pandas` (pengolahan tabel dan deret waktu)
* `matplotlib` (pembuatan grafik)
* `scikit-learn` (normalisasi data dan perhitungan metrik evaluasi)
* `tensorflow` (pembangunan dan pelatihan model Stacked LSTM)
* `geopandas` (pembuatan peta vektor Pulau Kalimantan)
* `jupyter` atau `ipykernel` (untuk menjalankan file `.ipynb`)

## Cara Menjalankan Program

Ikuti langkah-langkah berikut agar program berjalan lancar di komputer Anda:

1. **Buka folder proyek `EKSPERIMEN FINAL`** melalui terminal atau aplikasi editor kode seperti VS Code.

2. **Buat dan aktifkan lingkungan virtual Python (opsional namun disarankan):**
   ```bash
   python -m venv .venv-lstm
   # Untuk pengguna Windows:
   .venv-lstm\Scripts\activate
   # Untuk pengguna macOS / Linux:
   source .venv-lstm/bin/activate
   ```

3. **Instal seluruh pustaka yang diperlukan:**
   ```bash
   pip install numpy pandas matplotlib scikit-learn tensorflow geopandas jupyter ipykernel
   ```

4. **Buka dan jalankan file `eksperimen.ipynb`:**
   * Jika menggunakan **VS Code**: buka `eksperimen.ipynb`, pilih kernel Python yang sudah diinstal pustaka di atas, lalu klik tombol **Run All**.
   * Jika menggunakan **Jupyter Notebook** lewat terminal:
     ```bash
     jupyter notebook eksperimen.ipynb
     ```
   * Jalankan setiap sel kode secara berurutan dari **Tahap 1** sampai **Tahap 3**.
   * *Tips:* Karena file `dataset_kalimantan_spasial_harian.csv` sudah tersedia di dalam folder, notebook akan langsung membacanya tanpa perlu mengulang ekstraksi dari file mentah. Pastikan juga perangkat terhubung ke internet saat menjalankan sel peta pertama kali agar file peta batas provinsi dapat terunduh otomatis.

## Pengaturan Reproduksibilitas

* Nilai acak (*random seed*) dikunci pada angka `42` (`SEED = 42`) agar hasil pelatihan model konsisten setiap kali dijalankan ulang.
* Proses normalisasi (`MinMaxScaler`) hanya dihitung dari data latih agar tidak terjadi kebocoran informasi dari data uji (*data leakage*).
