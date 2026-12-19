# Prakiraan Cuaca Indonesia

Analisis 19 kota, 410 slot prakiraan 3 jam (19 Des 2026 sampai 21 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-19 00:39 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 66 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Semarang** 34 C.
- Suhu terendah: **Bandung** 21 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 6.2 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 66 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 83 | 14.5 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-31 | 86 | 14.1 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-29 | 88 | 17.9 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-29 | 91 | 13.4 | Berawan |
| Bandung | 0.0 | 0 | 0 | 21-28 | 90 | 6.0 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-33 | 85 | 25.7 | Hujan Ringan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-30 | 87 | 11.6 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 90 | 9.4 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 26-32 | 89 | 21.0 | Berawan |
| Makassar | 0.0 | 0 | 0 | 25-32 | 84 | 20.0 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 24-31 | 83 | 10.9 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 24-30 | 88 | 18.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 23-30 | 91 | 8.0 | Hujan Ringan |
| Padang | 0.0 | 0 | 0 | 25-29 | 86 | 8.0 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-31 | 90 | 12.5 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-30 | 92 | 10.6 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-31 | 91 | 7.0 | Cerah Berawan |
| Semarang | 0.0 | 0 | 0 | 25-34 | 90 | 10.0 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-32 | 89 | 14.5 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 166 | 40.5 | 18 |
| Hujan Ringan | 115 | 28.0 | 17 |
| Cerah Berawan | 69 | 16.8 | 15 |
| Cerah | 27 | 6.6 | 10 |
| Udara Kabur | 20 | 4.9 | 7 |
| Hujan Sedang | 5 | 1.2 | 3 |
| Hujan Petir | 4 | 1.0 | 3 |
| Petir | 4 | 1.0 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Semarang** 21 Dec 14:00: suhu 34 C (Berawan)

## Gambar

![total curah hujan 66 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
