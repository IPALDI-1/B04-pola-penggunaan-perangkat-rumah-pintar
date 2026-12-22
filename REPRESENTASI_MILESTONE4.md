# Dokumentasi Representasi Milestone 4

Dokumen ini menjelaskan dua representasi yang dibandingkan pada Milestone 4 (notebook `B04_PolaPenggunaanPerangkatRumahPintar_Milestone4.ipynb`). Dataset, praproses dasar, dan pembagian data sama dengan Milestone 3.

## Data dasar
- 8.399 observasi per jam (2016-01-01 sampai 2016-12-15), 22 fitur setelah praproses Milestone 3.
- Pembagian acak 80/20 (6.719 latih, 1.680 uji, `random_state=42`). `StandardScaler` dilatih hanya pada data latih.

## Eksperimen A: model terbaik sebelumnya (baseline)
Konfigurasi C Milestone 3: 21 fitur (22 fitur asli tanpa Garage door).

| Kelompok | Fitur | Jumlah |
|---|---|---|
| Perangkat | Dishwasher, Furnace 1, Furnace 2, Home office, Fridge, Wine cellar, Kitchen 12, Kitchen 14, Barn, Well, Microwave, Living room (semua `[kW]`) | 12 |
| Cuaca | temperature, humidity, windSpeed, cloudCover, pressure, visibility | 6 |
| Waktu | hour_sin, hour_cos, weekend | 3 |

## Eksperimen B: representasi berbasis perilaku
15 fitur: kelompok Perangkat (12) dan Waktu (3) dari A. Kelompok Cuaca dikeluarkan dari perhitungan jarak dan hanya dipakai setelah clustering untuk menafsirkan cluster.

Alasan pemilihan:
- Pada A, cuaca menyumbang 28,4% sampai 95,7% pemisahan cluster, sedangkan waktu 0,3% sampai 1,7%.
- Tujuan proyek adalah pola penggunaan perangkat, sehingga cluster sebaiknya dibentuk oleh perilaku perangkat dan waktu.

Fitur yang tidak berubah: skala fitur (`StandardScaler` per fitur), model (K-Means dan Agglomerative ward, k=2 dan k=3), dan protokol evaluasi.

## Pengaturan model
- K-Means: `n_init=100`, `random_state=42` (pada Milestone 4). Bagian diagnosis memakai `n_init=10` agar mereproduksi angka Milestone 3.
- Agglomerative: `linkage="ward"`. Label data uji diperoleh lewat centroid terdekat (`NearestCentroid`).

## Metrik
1. Silhouette dan Davies-Bouldin pada ruang sendiri dan pada ruang silang (A dan B), dihitung pada data uji.
2. Kesesuaian dengan tujuan proyek: kontribusi kelompok fitur terhadap pemisahan pusat cluster, AMI cluster dengan blok jam (4 blok) dan dengan bulan.
3. Kestabilan: simpangan baku antar lipatan, persentase cluster terkecil, dan ARI antara model dari seluruh data latih dengan model dari 80% data (K-Means).
4. Kompleksitas: jumlah fitur dan waktu pelatihan.

## Berkas hasil
Tabel CSV ada di `results/milestone4/` (diberi awalan `m4_t`) dan gambar di `results/milestone4/figures/`.
