# Reproducibility Milestone 7

Dokumen ini mencatat cara mengulang hasil Milestone 7 (model akhir, interpretasi, analisis kesalahan, uji ketahanan).

## Lingkungan (Google Colab)
| Komponen | Versi |
|---|---|
| Python | 3.13.18 |
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| scikit-learn | 1.6.1 |
| matplotlib | 3.10.0 |
| scipy | 1.16.3 |
| kagglehub | 1.0.3 |

Versi yang sama tercatat di `requirements.txt` dan `results/milestone7/ringkasan_milestone7.json`. Versi lain dapat menghasilkan angka yang sedikit berbeda.

## Seed dan parameter
- Pembagian data: acak 80/20 (6.719 jam latih, 1.680 jam uji), `random_state=42`.
- Representasi B: 12 perangkat (tanpa Garage door) dan 3 fitur waktu (`hour_sin`, `hour_cos`, `weekend`).
- Praproses: StandardScaler dilatih hanya pada data latih.
- Model akhir: `KMeans(n_clusters=2, n_init=100, random_state=42)`.
- Validasi silang (Milestone 6): KFold 5 lipatan, shuffle, `random_state=42`.
- Uji ketahanan (Bagian 9): `random_state=0` untuk bootstrap dan derau.

## Pemeriksaan determinisme
Pelatihan ulang dari awal menghasilkan label identik, selisih pusat cluster maksimum 0, dan inersia sama (91.989,069). Data per jam berbentuk (8.399, 22) dengan sidik jari 282869332 (`hash_pandas_object(...).sum() % 10**9`); nilai ini bergantung pada versi pandas.

## Cara menjalankan ulang
1. Buka `B04_PolaPenggunaanPerangkatRumahPintar_Milestone7.ipynb` di Google Colab.
2. Pilih Runtime, Run all. Dataset diunduh otomatis lewat `kagglehub` (tanpa berkas data di repository).
3. Hasil disimpan ke folder `hasil_milestone7` pada sel terakhir dan diunduh sebagai zip. Isinya sama dengan `results/milestone7/`.
4. Lokal: `pip install -r requirements.txt`, lalu buka notebook dengan Jupyter. Waktu jalan keseluruhan beberapa menit; bagian terlama adalah uji ketahanan (sekitar 1 menit di Colab).

## Isi `results/milestone7/`
| Berkas | Isi |
|---|---|
| `evaluasi_final_latih_uji.csv` | Silhouette, Davies-Bouldin, Calinski-Harabasz, proporsi cluster (latih dan uji) |
| `kualitas_per_cluster_data_uji.csv` | Kualitas per cluster pada data uji |
| `profil_daya_perangkat_per_cluster.csv` | Daya rata-rata tiap perangkat per cluster (W) dan rasionya |
| `pola_cluster1_per_jam.csv`, `pola_cluster1_per_bulan.csv` | Porsi jam cluster 1 menurut jam dan bulan |
| `pusat_cluster_satuan_asli.csv` | Pusat cluster dalam satuan asli |
| `analisis_kesalahan_per_cluster.csv`, `jam_bermasalah_vs_cluster_watt.csv` | Analisis jam bermasalah |
| `label_cluster_dan_silhouette_per_jam.csv` | Label cluster dan Silhouette tiap jam |
| `ringkasan_milestone7.json` | Parameter, versi paket, sidik jari data, ringkasan ketahanan |
| `figures/` | Gambar 1 sampai 3 laporan |
