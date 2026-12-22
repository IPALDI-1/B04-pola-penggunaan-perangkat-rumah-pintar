# B04 - Pola Penggunaan Perangkat Rumah Pintar

Repository ini memuat artefak project mata kuliah **IF2116 Pembelajaran Mesin**: **UTS Milestone 1**, **Milestone 2**, **Milestone 3**, dan **Milestone 4**.

| | |
|---|---|
| **Project ID** | B04 |
| **Nama Kelompok** | Group 10 |
| **Kelas** | IF-B PAGI |
| **Dosen** | Al Hamidy |
| **Anggota** | Ipaldi Sembiring (231112081), Mikkael Raynala Tampubolon (231112313), Muhammad Dhani Irvansyah (231112747) |

## Deskripsi Masalah
Pola penggunaan perangkat listrik pada sebuah rumah pintar berbeda-beda menurut waktu dan kondisi cuaca, tetapi pola tersebut belum terlihat jelas dari data konsumsi mentah. Project ini mengelompokkan jam-jam penggunaan listrik ke dalam cluster dengan karakteristik konsumsi perangkat yang serupa, lalu menafsirkannya sebagai pola penggunaan perangkat.

- **Jenis masalah:** unsupervised learning (clustering), tanpa target atau label.
- **Metode:** K-Means (baseline), Gaussian Mixture Model dan Agglomerative Clustering (kandidat), PCA (uji reduksi dimensi). Milestone 2 menambahkan **DBSCAN**. Milestone 3 menguji **feature engineering dan feature selection** pada K-Means dan Agglomerative. Milestone 4 menguji **representasi berbasis perilaku** (tanpa cuaca pada perhitungan jarak) dibandingkan model terbaik Milestone 3.
- **Unit observasi:** satu jam (agregasi rata-rata dari data per menit), 8.399 observasi dan 22 fitur.
- **Evaluasi:** hold-out 80/20 dan 5-Fold Cross-Validation dengan Silhouette, Davies-Bouldin, dan Calinski-Harabasz. Semua hasil memakai `random_state = 42`.

## Isi Repository
| Berkas atau folder | Keterangan |
|---|---|
| `B04_PolaPenggunaanPerangkatRumahPintar_UTS_Milestone1.ipynb` | Notebook Milestone 1 (bagian A sampai W) |
| `B04_PolaPenggunaanPerangkatRumahPintar_Milestone2.ipynb` | Notebook Milestone 2: model tambahan DBSCAN, perbandingan, uji stabilitas |
| `B04_PolaPenggunaanPerangkatRumahPintar_Milestone3.ipynb` | Notebook Milestone 3: analisis fitur, feature engineering, feature selection, perbandingan konfigurasi fitur |
| `B04_PolaPenggunaanPerangkatRumahPintar_Milestone4.ipynb` | Notebook Milestone 4: diagnosis model, representasi berbasis perilaku, eksperimen A vs B, rekomendasi model |
| `report/Laporan_UTS_Milestone1_B04.pdf` | Laporan UTS Milestone 1 |
| `report/Laporan_Milestone2_B04.pdf` | Laporan Milestone 2 |
| `report/Laporan_Milestone3_B04.pdf` | Laporan Milestone 3 |
| `report/Laporan_Milestone4_B04.pdf` | Laporan Milestone 4 |
| `docs/FITUR_MILESTONE3.md` | Dokumentasi fitur sebelum dan sesudah feature engineering dan feature selection |
| `docs/REPRESENTASI_MILESTONE4.md` | Dokumentasi representasi yang dipakai pada Milestone 4 (eksperimen A dan B) |
| `docs/DATASET.md` | Dokumentasi sumber dan karakteristik dataset |
| `results/` | Tabel hasil Milestone 1 (CSV) dan grafik (`results/figures/`) |
| `results/milestone2/` | Tabel hasil Milestone 2 (CSV) dan grafik (`results/milestone2/figures/`) |
| `results/milestone3/` | Tabel hasil Milestone 3 (CSV) dan grafik (`results/milestone3/figures/`) |
| `results/milestone4/` | Tabel hasil Milestone 4 (CSV) dan grafik (`results/milestone4/figures/`) |
| `requirements.txt` | Versi library yang tercatat saat eksperimen |

## Petunjuk Penggunaan
1. Buka notebook di **Google Colab** (unggah file `.ipynb` lewat *File, Upload notebook*, atau buka dari tab GitHub).
2. Pilih **Runtime, Run all**. Tidak perlu mengunggah dataset karena sel kode pertama mengunduhnya otomatis dari Kaggle lewat `kagglehub` (butuh koneksi internet).
3. Eksekusi penuh membutuhkan beberapa menit. Angka pada notebook, laporan, dan folder `results/` berasal dari eksekusi yang sama.

Untuk menjalankan secara lokal: `pip install -r requirements.txt`, lalu jalankan notebook dengan Jupyter.

## Sumber Dataset
*Smart Home Dataset with Weather Information* (Kaggle, pengunggah taranvee), file `HomeC.csv`:
https://www.kaggle.com/datasets/taranvee/smart-home-dataset-with-weather-information

Dataset tidak disertakan dalam repository (ukuran sekitar 125 MB). Cara memperolehnya dijelaskan di `docs/DATASET.md`.

## Ringkasan Hasil Awal
Silhouette pada 5-Fold Cross-Validation (rata-rata ± simpangan baku antar fold). Tabel lengkap ada di `results/tabel_hasil_eksperimen.csv`.

| Model | k = 2 | k = 3 |
|---|---|---|
| K-Means (baseline) | 0,100 ± 0,006 | 0,099 ± 0,005 |
| GMM (kandidat 1) | 0,100 ± 0,019 | 0,051 ± 0,042 |
| Agglomerative (kandidat 2) | 0,169 ± 0,023 | 0,138 ± 0,028 |

- Tidak ada model yang unggul pada semua metrik, dan semua nilai Silhouette rendah, sehingga struktur cluster belum tegas.
- Ketiga model membentuk kelompok yang sangat berbeda (K-Means memisahkan musim dan pemanas, GMM memisahkan jam aktif dan jam sepi, Agglomerative memisahkan jam berawan).
- Model final belum diputuskan pada Milestone 1.

## Milestone 2: Model Tambahan (DBSCAN)
Konfigurasi DBSCAN: eps = 3,5 dan min_samples = 10, dipilih dari 21 konfigurasi pada data latih (`results/milestone2/grid_dbscan_m2.csv`). Silhouette dihitung hanya pada titik non-noise DBSCAN; perbandingan dengan model lain dilakukan pada himpunan titik yang sama.

| Model | Silhouette 5-fold acak | Silhouette 5 blok waktu |
|---|---|---|
| DBSCAN (eps 3,5 / min 10) | 0,406 ± 0,095 | 0,420 ± 0,143 |
| K-Means k=2 (baseline) | 0,110 ± 0,006 | 0,095 ± 0,037 |
| GMM k=2 | 0,086 ± 0,009 | 0,102 ± 0,026 |
| Agglomerative k=2 | 0,141 ± 0,014 | 0,165 ± 0,029 |

- Skor tinggi DBSCAN tidak berarti lebih baik: sekitar 90% jam masuk satu cluster besar. DBSCAN lebih tepat dibaca sebagai penanda jam yang tidak biasa (noise sekitar 10%).
- ARI antara DBSCAN dan model lain berada di sekitar nol (-0,012 sampai 0,021).
- Di antara model lama, Agglomerative k=2 terbaik pada metrik internal; K-Means paling stabil.
- Variasi GMM (jenis kovarian dan jumlah komponen) belum dijalankan dan masuk rencana tahap berikutnya.

## Milestone 3: Feature Engineering dan Feature Selection
Dataset dan rumusan masalah tidak berubah. Model kandidat: K-Means (baseline) dan Agglomerative (ward), k = 2 dan k = 3. Empat konfigurasi fitur dibandingkan dengan hold-out 80/20, 5-fold acak, dan 5 blok waktu (semua praproses dilatih hanya pada bagian latih).

| Konfigurasi | Isi | Jumlah fitur |
|---|---|---|
| A (Original) | 22 fitur asli | 22 |
| B (Engineered) | A, daya perangkat di-log1p (satuan watt), ditambah Heating total dan Kitchen total | 24 |
| C (Selected) | A tanpa Garage door (Variance Threshold 0,001 pada skala min-max) | 21 |
| D (Engineered + Selected) | B tanpa Garage door | 23 |

Silhouette / Davies-Bouldin rata-rata dari tiga skema, dihitung di ruang acuan (22 fitur asli terstandar) agar konfigurasi dapat dibandingkan. Tabel lengkap: `results/milestone3/m3_ringkasan_tiga_skema.csv`.

| Model | A | B | C | D |
|---|---|---|---|---|
| Agglomerative k=2 | 0,143 / 2,740 | 0,169 / 3,464 | 0,141 / 2,629 | 0,169 / 3,456 |
| Agglomerative k=3 | 0,122 / 2,960 | 0,070 / 3,423 | 0,127 / 2,917 | 0,071 / 3,365 |
| K-Means k=2 | 0,097 / 3,348 | 0,098 / 3,498 | 0,100 / 3,365 | 0,097 / 3,499 |
| K-Means k=3 | 0,096 / 2,819 | 0,081 / 3,268 | 0,099 / 2,830 | 0,081 / 3,265 |

- 15 dari 22 fitur sangat miring (|skewness| > 1), termasuk seluruh 13 fitur daya. Korelasi antar fitur rendah (tertinggi 0,522), sehingga tidak ada fitur redundan. Hanya Garage door yang hampir konstan.
- Feature engineering menaikkan skor di ruang fitur sendiri, tetapi tidak lebih baik daripada A di ruang acuan pada skema mana pun bila Silhouette dan Davies-Bouldin dilihat bersamaan. Pemeriksaan silang (`results/milestone3/m3_evaluasi_silang_ruang.csv`) menunjukkan kenaikan pada K-Means terutama berasal dari ruang fitur, bukan cluster yang lebih baik.
- Seleksi fitur (membuang Garage door) tidak mengubah hasil secara bermakna (ARI K-Means terhadap A 0,987 sampai 0,993).
- Keputusan: tahap berikutnya memakai Konfigurasi C dengan K-Means sebagai model utama dan Agglomerative sebagai pembanding.
- Pengaruh kelompok fitur cuaca belum diuji dan masuk rencana tahap berikutnya.

## Milestone 4: Pengembangan Model Lanjutan dan Representasi Spesifik Domain
Dataset dan rumusan masalah tidak berubah. **Eksperimen A** adalah model terbaik Milestone 3 (Konfigurasi C, 21 fitur, dengan cuaca). **Eksperimen B** adalah representasi berbasis perilaku (15 fitur: 12 perangkat dan 3 waktu); cuaca dikeluarkan dari perhitungan jarak dan dipakai setelah clustering untuk interpretasi. Model: K-Means dan Agglomerative (ward), k = 2 dan k = 3. Protokol evaluasi sama dengan Milestone 3 (hold-out 80/20, 5-fold acak, 5 blok waktu). K-Means pada Milestone 4 memakai `n_init=100` karena `n_init=10` terbukti berhenti pada optimum lokal pada B k=3 (dijelaskan di notebook bagian 4.1).

Diagnosis model Milestone 3: struktur cluster lemah (Silhouette tertinggi 0,105) dan pemisahan cluster didominasi cuaca atau musim; fitur waktu hanya 0,3% sampai 1,7% dari pemisahan. Dokumentasi representasi ada di `docs/REPRESENTASI_MILESTONE4.md`.

Hasil 5-fold acak (rata-rata dari 5 lipatan). Sil A = Silhouette label dinilai di ruang A (21 fitur), yang menjadi ruang acuan bersama.

| Model | Eksp | Sil A | AMI jam | AMI bulan | Cluster terkecil (%) |
|---|---|---|---|---|---|
| K-Means k=2 | A | 0,105 | 0,008 | 0,168 | 34,0 |
| K-Means k=2 | B | 0,195 | 0,058 | 0,001 | 17,6 |
| K-Means k=3 | A | 0,104 | 0,005 | 0,159 | 15,3 |
| K-Means k=3 | B | 0,098 | 0,049 | 0,087 | 14,6 |
| Agglomerative k=2 | A | 0,134 | 0,002 | 0,015 | 15,6 |
| Agglomerative k=2 | B | 0,190 | 0,054 | 0,001 | 21,6 |
| Agglomerative k=3 | A | 0,132 | 0,032 | 0,014 | 11,6 |
| Agglomerative k=3 | B | 0,177 | 0,068 | 0,003 | 3,4 |

- Representasi B menghilangkan keterkaitan cluster K-Means k=2 dengan bulan (AMI 0,168 menjadi 0,001). Cluster kecil dapat ditafsirkan sebagai jam beraktivitas rumah tangga, terutama pagi hari.
- Silhouette di ruang A lebih baik pada B di 3 dari 3 skema untuk tiga dari empat model; Davies-Bouldin hasilnya campuran (`results/milestone4/m4_t11_jumlah_skema_B_lebih_baik.csv`).
- Pembagian cluster K-Means pada B lebih stabil (ARI 0,984 dan 0,980) daripada pada A (0,937 dan 0,974).
- Keterkaitan cluster dengan jam naik di semua perbandingan, tetapi nilainya kecil (maksimum sekitar 0,07). K-Means B k=3 memunculkan lagi cluster pemanas musim dingin; Agglomerative B k=3 menghasilkan cluster sangat kecil (3,4% pada 5-fold).
- **Rekomendasi untuk tahap berikutnya (P12):** K-Means pada representasi B dengan k=2 (`n_init=100`), dengan K-Means B k=3 sebagai pembanding.
- Experiment C (kombinasi) belum dijalankan.

## Keterbatasan
- Interval 1 baris = 1 menit dan zona waktu UTC-5 adalah asumsi dari pola data, bukan keterangan resmi dataset.
- Pembagian data dan Cross-Validation dilakukan secara acak pada data deret waktu.
- Evaluasi data uji Agglomerative memakai centroid terdekat sehingga tidak sepenuhnya sebanding dengan model lain.
- Tidak ada label kebenaran, sehingga evaluasi hanya memakai metrik internal dan interpretasi manual.
- Data hanya mencakup 1 Januari sampai 15 Desember 2016 (satu tahun, tidak ada musim yang berulang), sehingga kestabilan pola antar tahun belum dapat diuji.
- Perbandingan A dan B memakai ruang fitur yang berbeda; metrik pada ruang A dan ruang B masing-masing menguntungkan salah satu eksperimen.
