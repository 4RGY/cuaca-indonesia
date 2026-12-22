# Prakiraan Cuaca Indonesia

Analisis 19 kota, 397 slot prakiraan 3 jam (22 Des 2026 sampai 24 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-22 02:44 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Ambon** 33 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 6.3 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-33 | 79 | 15.1 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 26-31 | 88 | 15.4 | Cerah Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-30 | 83 | 15.6 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 90 | 7.9 | Hujan Ringan |
| Bandung | 0.0 | 0 | 0 | 20-30 | 85 | 13.5 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-31 | 81 | 18.7 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-30 | 83 | 12.7 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 23-31 | 87 | 13.6 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 24-32 | 92 | 27.8 | Hujan Ringan |
| Makassar | 0.0 | 0 | 0 | 26-29 | 83 | 19.3 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 25-30 | 82 | 12.6 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 25-30 | 86 | 18.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-31 | 87 | 9.7 | Cerah Berawan |
| Padang | 0.0 | 0 | 0 | 25-29 | 83 | 8.0 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-31 | 87 | 13.4 | Hujan Ringan |
| Pekanbaru | 0.0 | 0 | 0 | 24-31 | 89 | 10.0 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-31 | 88 | 13.0 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-30 | 87 | 10.4 | Hujan Ringan |
| Surabaya | 0.0 | 0 | 0 | 24-32 | 88 | 20.4 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 147 | 37.0 | 19 |
| Hujan Ringan | 97 | 24.4 | 15 |
| Cerah Berawan | 79 | 19.9 | 18 |
| Cerah | 38 | 9.6 | 15 |
| Udara Kabur | 24 | 6.0 | 8 |
| Hujan Petir | 9 | 2.3 | 2 |
| Petir | 2 | 0.5 | 2 |
| Hujan Sedang | 1 | 0.3 | 1 |

## Peringatan dini

Tidak ada slot yang melewati ambang pada horizon prakiraan ini.

## Gambar

![total curah hujan 63 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
