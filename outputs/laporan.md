# Prakiraan Cuaca Indonesia

Analisis 19 kota, 403 slot prakiraan 3 jam (23 Des 2026 sampai 25 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-23 01:28 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Palembang** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.3 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-33 | 83 | 9.7 | Cerah |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 87 | 16.5 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-31 | 82 | 17.8 | Cerah |
| Bandar Lampung | 0.0 | 0 | 0 | 24-29 | 93 | 9.1 | Hujan Ringan |
| Bandung | 0.0 | 0 | 0 | 20-30 | 88 | 10.1 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 24-33 | 81 | 38.7 | Cerah |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-30 | 87 | 13.5 | Hujan Ringan |
| Jayapura | 0.0 | 0 | 0 | 24-33 | 90 | 14.8 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 24-28 | 89 | 20.6 | Hujan Ringan |
| Makassar | 0.0 | 0 | 0 | 26-29 | 84 | 17.2 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 24-30 | 84 | 10.8 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 26-30 | 85 | 18.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-31 | 88 | 9.5 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 86 | 7.7 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-34 | 90 | 12.9 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 23-28 | 92 | 12.9 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-33 | 89 | 8.1 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-30 | 87 | 10.1 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-31 | 89 | 7.6 | Hujan Ringan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 126 | 31.3 | 18 |
| Hujan Ringan | 98 | 24.3 | 16 |
| Cerah Berawan | 96 | 23.8 | 17 |
| Cerah | 54 | 13.4 | 10 |
| Udara Kabur | 18 | 4.5 | 6 |
| Hujan Sedang | 5 | 1.2 | 3 |
| Hujan Petir | 4 | 1.0 | 3 |
| Petir | 2 | 0.5 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Denpasar** 24 Dec 16:00: angin 39 km/jam (Cerah)
- **Denpasar** 23 Dec 19:00: angin 31 km/jam (Cerah Berawan)
- **Palembang** 23 Dec 15:00: suhu 34 C (Berawan)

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
