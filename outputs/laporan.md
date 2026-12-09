# Prakiraan Cuaca Indonesia

Analisis 19 kota, 378 slot prakiraan 3 jam (9 Des 2026 sampai 11 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-09 05:55 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 25.7 mm dalam 60 jam.
- Paling kering: **Jayapura** dengan 1.4 mm.
- Suhu tertinggi: **Surabaya** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.5 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 60 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 25.7 | 36 | 0 | 20-28 | 87 | 35.0 | Berawan |
| Semarang | 20.3 | 48 | 0 | 25-32 | 85 | 9.6 | Berawan |
| Padang | 19.3 | 39 | 0 | 26-28 | 84 | 5.7 | Berawan |
| Surabaya | 15.6 | 42 | 0 | 24-34 | 82 | 9.8 | Berawan |
| Pekanbaru | 12.3 | 48 | 0 | 24-31 | 88 | 8.9 | Berawan |
| Palembang | 11.3 | 42 | 0 | 25-32 | 88 | 5.9 | Berawan |
| Ambon | 10.1 | 24 | 0 | 24-33 | 89 | 7.2 | Hujan Ringan |
| Medan | 10.1 | 30 | 0 | 23-32 | 89 | 10.2 | Cerah Berawan |
| Pontianak | 9.5 | 30 | 0 | 24-32 | 93 | 7.9 | Berawan |
| Bandar Lampung | 9.2 | 42 | 0 | 24-31 | 89 | 9.2 | Berawan |
| Manado | 9.0 | 30 | 0 | 24-30 | 86 | 8.9 | Cerah Berawan |
| Jakarta Pusat | 8.6 | 36 | 0 | 25-31 | 85 | 8.1 | Berawan |
| Makassar | 5.4 | 36 | 0 | 26-29 | 83 | 9.7 | Cerah |
| Banda Aceh | 3.8 | 30 | 0 | 25-30 | 86 | 14.7 | Berawan |
| Denpasar | 3.4 | 36 | 0 | 26-32 | 83 | 17.6 | Cerah Berawan |
| Kupang | 3.4 | 6 | 0 | 25-33 | 84 | 37.0 | Cerah |
| Mataram | 3.2 | 33 | 0 | 24-31 | 86 | 17.8 | Berawan |
| Balikpapan | 2.6 | 18 | 0 | 26-30 | 87 | 15.3 | Berawan |
| Jayapura | 1.4 | 6 | 0 | 23-27 | 91 | 11.0 | Cerah Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 179 | 47.4 | 18 |
| Cerah Berawan | 80 | 21.2 | 18 |
| Hujan Ringan | 57 | 15.1 | 14 |
| Cerah | 53 | 14.0 | 13 |
| Udara Kabur | 5 | 1.3 | 3 |
| Hujan Petir | 2 | 0.5 | 1 |
| Hujan Sedang | 1 | 0.3 | 1 |
| Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Kupang** 11 Dec 11:00: angin 37 km/jam (Hujan Ringan)
- **Bandung** 10 Dec 16:00: angin 35 km/jam (Hujan Ringan)
- **Kupang** 09 Dec 17:00: angin 37 km/jam (Cerah)
- **Kupang** 10 Dec 17:00: angin 37 km/jam (Cerah Berawan)
- **Kupang** 11 Dec 14:00: angin 37 km/jam (Cerah Berawan)
- **Surabaya** 10 Dec 10:00: suhu 34 C (Cerah)

## Gambar

![total curah hujan 60 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
