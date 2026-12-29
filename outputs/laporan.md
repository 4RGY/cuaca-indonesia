# Prakiraan Cuaca Indonesia

Analisis 19 kota, 391 slot prakiraan 3 jam (29 Des 2026 sampai 31 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-29 03:46 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Kupang** 32 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 5.9 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-30 | 85 | 8.2 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 87 | 16.6 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-30 | 83 | 19.0 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 92 | 10.1 | Hujan Ringan |
| Bandung | 0.0 | 0 | 0 | 19-31 | 81 | 10.0 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 25-31 | 85 | 7.5 | Hujan Ringan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-31 | 81 | 11.5 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 91 | 11.8 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-32 | 81 | 10.6 | Cerah |
| Makassar | 0.0 | 0 | 0 | 26-30 | 84 | 12.2 | Berawan |
| Manado | 0.0 | 0 | 0 | 25-30 | 83 | 9.4 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 25-31 | 88 | 27.8 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 89 | 7.2 | Cerah Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 86 | 10.7 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-31 | 89 | 13.7 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-30 | 91 | 9.9 | Cerah Berawan |
| Pontianak | 0.0 | 0 | 0 | 24-32 | 94 | 10.0 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-30 | 87 | 10.3 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-31 | 90 | 10.3 | Hujan Ringan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 150 | 38.4 | 18 |
| Cerah Berawan | 108 | 27.6 | 18 |
| Hujan Ringan | 62 | 15.9 | 14 |
| Cerah | 33 | 8.4 | 11 |
| Udara Kabur | 18 | 4.6 | 6 |
| Hujan Petir | 11 | 2.8 | 6 |
| Petir | 7 | 1.8 | 4 |
| Hujan Sedang | 2 | 0.5 | 2 |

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
