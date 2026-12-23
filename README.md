# Peramalan Permintaan Sewa Sepeda per Jam

## Ujian Akhir Semester (UAS)
**Mata Kuliah:** Sains Data dan Pembelajaran Mesin (21S4104)  
**Program Studi:** Manajemen Rekayasa  
**Institut Teknologi Del**

## 1. Deskripsi Proyek

Proyek ini membahas peramalan jumlah permintaan sewa sepeda per jam (*hourly bike rental demand forecasting*) menggunakan pendekatan machine learning dan deep learning.

Peramalan dilakukan untuk memperkirakan jumlah penyewaan sepeda berdasarkan informasi waktu, kalender, dan kondisi cuaca. Hasil peramalan diharapkan dapat mendukung pengambilan keputusan operasional, seperti redistribusi sepeda, penjadwalan pemeliharaan, dan kesiapan petugas.

## 2. Dataset

Dataset yang digunakan adalah **Bike Sharing Dataset** dari UCI Machine Learning Repository.

- Sumber: https://archive.ics.uci.edu/dataset/275
- Lokasi: Washington, D.C.
- Periode data: 2011–2012
- Jumlah observasi: 17.379 data per jam
- Variabel target: `cnt` (total jumlah penyewaan sepeda).

Variabel `casual` dan `registered` tidak digunakan sebagai fitur prediktor karena keduanya merupakan komponen pembentuk variabel target `cnt`.

## 3. Metode dan Model

Model yang dibandingkan dalam penelitian ini meliputi:

1. Ridge Regression
2. Random Forest
3. Multilayer Perceptron (MLP)
4. Long Short-Term Memory (LSTM)
5. Gated Recurrent Unit (GRU)
6. Convolutional Neural Network 1D (CNN1D)

Data dibagi secara kronologis menjadi data training, validation, dan testing dengan proporsi 70%, 15%, dan 15%.

Evaluasi regresi menggunakan MAE, RMSE, dan R². Evaluasi deteksi periode permintaan tinggi menggunakan precision dan recall.

## 4. Struktur Repository

Repository ini memuat berkas pendukung pengerjaan proyek UAS, termasuk arsip proyek yang telah diunggah.

## 5. Hasil dan Pemanfaatan

Hasil peramalan digunakan sebagai dasar analisis kebutuhan operasional penyewaan sepeda, terutama untuk mengidentifikasi periode permintaan tinggi dan rendah.

## 6. Batasan Penelitian

- Dataset hanya mencakup satu kota, yaitu Washington, D.C.
- Data yang digunakan berasal dari periode 2011–2012.
- Penelitian menggunakan data agregat per jam dan tidak mencakup persediaan sepeda pada setiap stasiun.
- Hasil penelitian perlu diuji lebih lanjut menggunakan data operasional aktual.

## 7. Referensi

Fanaee-T, H. (2013). *Bike Sharing Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894
