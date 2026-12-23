# Diagnosis Model Milestone 5

Dokumen ini menjelaskan definisi dan konfigurasi yang dipakai pada Milestone 5 (Advanced Evaluation and Diagnostic Analysis). Angka lengkap ada di `results/milestone5/` dan notebook Milestone 5.

## Model yang didiagnosis
| Model | Representasi | k | Keterangan |
|---|---|---|---|
| B k=2 (model utama) | B: 15 fitur (12 perangkat, 3 waktu) | 2 | Kandidat terbaik Milestone 4 |
| B k=3 (pembanding) | B: 15 fitur | 3 | Pembanding Milestone 4 |
| A k=2 (baseline M3) | A: 21 fitur (12 perangkat, 6 cuaca, 3 waktu) | 2 | Model terbaik Milestone 3 |

Semua model: K-Means, `n_init=100`, `random_state=42`, dilatih pada data latih (6.719 jam). Data uji (1.680 jam) belum dipakai pada Milestone 5.

## Definisi "kesalahan" pada clustering
Clustering tidak memiliki label kebenaran. Sebuah jam disebut **jam bermasalah** jika nilai Silhouette-nya negatif, yaitu jam tersebut lebih dekat ke cluster lain daripada ke clusternya sendiri. Ini ukuran kecocokan terhadap cluster, bukan benar atau salah terhadap kelas sebenarnya.

## Eksperimen yang dikerjakan
| No | Area | Isi | Berkas hasil |
|---|---|---|---|
| 1 | Error Distribution | Jam bermasalah per cluster, blok jam, bulan, serta karakteristik dan contoh kasus | `02` sampai `06` |
| 2 | Segment Analysis | Kualitas cluster per blok jam, jenis hari, dan musim | `07` |
| 3 | Sensitivitas parameter | k = 2 sampai 8: Silhouette, Davies-Bouldin, ukuran cluster, kestabilan seed (ARI) | `08`, `fig_sensitivitas_k.png` |
| 4 | Diagnostic Curves | Silhouette analysis per cluster | `09`, `fig_silhouette_analysis.png` |
| 6 | Robustness dan Stability | Variasi seed, bootstrap, noise Gaussian | `10` sampai `14` |

Learning Curve (area 5) tidak dikerjakan karena clustering tanpa label tidak memiliki skor latih dan validasi.

## Parameter eksperimen
- Eksperimen 3: stabilitas dari 5 seed (0 sampai 4), `n_init=10`.
- Eksperimen 6: 20 seed (0 sampai 19) dengan `n_init=1`; 30 bootstrap (`np.random.RandomState(0)`, seed model 0 sampai 29, `n_init=10`); noise Gaussian sd 0,1; 0,25; 0,5 dengan 10 ulangan.
- Metrik: Silhouette, Davies-Bouldin, Adjusted Rand Index (ARI), inertia, persen jam bermasalah.
