# Prakiraan Cuaca Indonesia

Analisis 19 kota, 410 slot prakiraan 3 jam (27 Des 2026 sampai 29 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-27 00:55 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 66 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Denpasar** 32 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 12.0 C (selisih harian rata-rata 5.5 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 66 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 85 | 6.7 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 85 | 17.1 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-30 | 86 | 15.1 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 91 | 9.0 | Berawan |
| Bandung | 0.0 | 0 | 0 | 20-28 | 83 | 12.2 | Cerah Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-32 | 85 | 12.7 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 24-31 | 81 | 15.2 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 90 | 11.8 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-30 | 85 | 14.4 | Cerah |
| Makassar | 0.0 | 0 | 0 | 26-29 | 84 | 15.2 | Berawan |
| Manado | 0.0 | 0 | 0 | 24-31 | 84 | 8.5 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 25-30 | 88 | 11.0 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-29 | 93 | 9.9 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 85 | 8.2 | Cerah Berawan |
| Palembang | 0.0 | 0 | 0 | 24-30 | 88 | 10.8 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-29 | 92 | 10.6 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-32 | 93 | 11.7 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-30 | 86 | 9.6 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 25-32 | 89 | 35.4 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 171 | 41.7 | 19 |
| Cerah Berawan | 98 | 23.9 | 18 |
| Hujan Ringan | 68 | 16.6 | 19 |
| Cerah | 38 | 9.3 | 10 |
| Udara Kabur | 20 | 4.9 | 9 |
| Hujan Petir | 6 | 1.5 | 2 |
| Petir | 4 | 1.0 | 3 |
| Hujan Lebat | 2 | 0.5 | 1 |
| Hujan Sedang | 2 | 0.5 | 1 |
| Kabut/Asap | 1 | 0.2 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 28 Dec 14:00: angin 35 km/jam (Berawan)
- **Surabaya** 28 Dec 17:00: angin 33 km/jam (Berawan)
- **Surabaya** 27 Dec 17:00: angin 32 km/jam (Hujan Ringan)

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
