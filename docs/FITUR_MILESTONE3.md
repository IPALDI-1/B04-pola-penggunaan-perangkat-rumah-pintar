# Dokumentasi Fitur Milestone 3

Seluruh nilai dihitung pada data latih (6.719 jam). Fungsi `rekayasa_fitur` pada notebook tidak mempelajari parameter apa pun dari data, sehingga tidak ada kebocoran informasi dari data uji.

## Fitur asli (Konfigurasi A, 22 fitur)
- 13 fitur daya perangkat (kW): Dishwasher, Furnace 1, Furnace 2, Home office, Fridge, Wine cellar, Garage door, Kitchen 12, Kitchen 14, Barn, Well, Microwave, Living room.
- 6 fitur cuaca: temperature, humidity, windSpeed, cloudCover, pressure, visibility.
- 3 fitur waktu: hour_sin, hour_cos, weekend.

## Perubahan feature engineering (Konfigurasi B, 24 fitur)
| Perubahan | Fitur terlibat | Informasi yang diharapkan tertangkap |
|---|---|---|
| log1p(kW x 1000) | 13 fitur daya | Mengurangi dominasi jam bernilai ekstrem pada jarak Euclidean |
| Heating total = Furnace 1 + Furnace 2 (lalu log1p) | 2 fitur baru | Beban pemanas keseluruhan |
| Kitchen total = Kitchen 12 + Kitchen 14 (lalu log1p) | 2 fitur baru | Aktivitas dapur keseluruhan |

Nama fitur daya berubah dari `[kW]` menjadi `log[W]`. Fitur cuaca dan waktu tidak diubah.

## Seleksi fitur (Konfigurasi C dan D)
Variance Threshold 0,001 pada skala min-max (dilatih pada data latih) membuang **Garage door** (varians 0,0008). Konfigurasi C = A tanpa Garage door (21 fitur). Konfigurasi D = B tanpa Garage door log[W] (23 fitur). Seleksi berbasis korelasi diperiksa tetapi tidak membuang fitur karena tidak ada pasangan dengan |r| >= 0,7.

## Skewness sebelum dan sesudah
| Fitur | Sebelum | Sesudah |
|---|---|---|
| Dishwasher [kW] | 3,80 | 3,26 |
| Furnace 1 [kW] | 1,81 | 0,51 |
| Furnace 2 [kW] | 1,94 | 0,99 |
| Home office [kW] | 3,08 | 1,71 |
| Fridge [kW] | 1,66 | -0,95 |
| Wine cellar [kW] | 1,86 | 0,42 |
| Garage door [kW] | 11,09 | 2,98 |
| Kitchen 12 [kW] | 7,96 | 6,36 |
| Kitchen 14 [kW] | 3,54 | 2,37 |
| Barn [kW] | 5,90 | 3,12 |
| Well [kW] | 3,94 | 1,43 |
| Microwave [kW] | 8,49 | 3,26 |
| Living room [kW] | 2,52 | 1,62 |
| Heating total | 1,54 | 0,57 |
| Kitchen total | 3,46 | 2,17 |

Rata-rata |skewness| 13 fitur daya turun dari 4,43 menjadi 2,23. Tabel mentah: `results/milestone3/m3_fitur_sebelum_sesudah_skewness.csv`.
