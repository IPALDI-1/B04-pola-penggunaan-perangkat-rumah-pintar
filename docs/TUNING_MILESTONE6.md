# Tuning Model Milestone 6

Dokumen ini merangkum rancangan tuning dan keputusan model akhir Milestone 6 (Advanced Hyperparameter Tuning and Model Selection). Angka lengkap ada di `results/milestone6/` dan notebook Milestone 6.

## Data dan validasi
- Data: representasi B (12 perangkat dan `hour_sin`, `hour_cos`, `weekend`, 15 fitur), data latih 6.719 jam. Data uji (1.680 jam) hanya dipakai sekali pada model akhir.
- Validasi: `KFold(n_splits=5, shuffle=True, random_state=42)`; praproses (log1p, scaler) berada di dalam Pipeline dan dilatih ulang pada setiap lipatan.
- Metrik: Silhouette (ruang konfigurasi dan ruang acuan), Davies-Bouldin, ukuran cluster terkecil, dan kestabilan (rata-rata ARI antar model lipatan).

## Ruang pencarian (Grid Search penuh)
| Model | Hyperparameter | Nilai | Parameter tetap | Konfigurasi |
|---|---|---|---|---|
| K-Means | k; skala fitur | 2 sampai 6; standard, log1p_standard, robust | `n_init=100`, `random_state=42` | 15 |
| GMM | k; `covariance_type`; skala fitur | 2 sampai 6; full, tied, diag, spherical; 3 skala | `n_init=5`, `max_iter=300`, `random_state=42` | 60 |
| Agglomerative | k; `linkage`; skala fitur | 2 sampai 6; ward, average, complete; 3 skala | data baru ditetapkan ke centroid terdekat | 45 |
| Total | | | | 120 (600 pelatihan) |

## Aturan seleksi
1. Lulus bila cluster terkecil minimal 5% pada setiap lipatan dan kestabilan ARI minimal 0,90.
2. Di antara yang lulus: Silhouette ruang acuan tertinggi, lalu simpangan baku lebih kecil, lalu model lebih sederhana.
3. Silhouette ruang acuan dipakai untuk membandingkan varian skala karena Silhouette pada ruang fitur berbeda tidak sebanding.

## Keputusan
Aturan memilih skala Robust, k=2 untuk ketiga algoritma, tetapi pembagian itu hanya mendeteksi mesin cuci piring yang menyala. Model akhir adalah **K-Means, k=2, StandardScaler, representasi B**: Silhouette CV 0,265 ± 0,012, ARI 0,979, Silhouette data uji 0,252. Ambang aturan tidak diubah setelah melihat hasil.

## Berkas hasil
| Berkas | Isi |
|---|---|
| `01` sampai `03` | Hasil tuning K-Means, GMM, Agglomerative (satu baris per konfigurasi) |
| `04` | Gabungan seluruh 120 konfigurasi dengan status lulus aturan |
| `05`, `06` | Ringkasan tuning dan konfigurasi terbaik tiap model |
| `07`, `08` | Profil cluster kecil skala Robust dan sebarannya menurut blok jam |
| `09` | Matriks perbandingan model |
| `10` | Evaluasi model akhir (data latih dan uji) |
| `konfigurasi_eksperimen.json`, `konfigurasi_terbaik_menurut_aturan.json` | Konfigurasi eksperimen dan konfigurasi terbaik |
| `figures/fig_hasil_tuning.png` | Visualisasi hasil tuning |
