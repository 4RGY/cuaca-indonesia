# Prakiraan Cuaca Indonesia

Analisis 19 kota, 400 slot prakiraan 3 jam (17 Des 2026 sampai 19 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-17 01:49 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 36.6 mm dalam 63 jam.
- Paling kering: **Pekanbaru** dengan 2.6 mm.
- Suhu tertinggi: **Kupang** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.5 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 36.6 | 42 | 0 | 20-31 | 90 | 9.7 | Berawan |
| Surabaya | 27.1 | 51 | 0 | 24-33 | 87 | 18.5 | Hujan Ringan |
| Bandar Lampung | 21.4 | 48 | 0 | 24-30 | 91 | 8.5 | Berawan |
| Palembang | 19.1 | 60 | 0 | 25-33 | 89 | 8.6 | Berawan |
| Kupang | 16.4 | 39 | 0 | 25-34 | 89 | 14.8 | Berawan |
| Pontianak | 15.8 | 45 | 0 | 24-30 | 93 | 6.6 | Berawan |
| Jayapura | 13.4 | 63 | 0 | 24-27 | 92 | 10.2 | Cerah Berawan |
| Mataram | 12.9 | 51 | 0 | 25-32 | 89 | 18.5 | Berawan |
| Balikpapan | 12.8 | 63 | 0 | 24-30 | 86 | 18.6 | Berawan |
| Medan | 12.6 | 42 | 0 | 24-32 | 90 | 8.0 | Hujan Ringan |
| Padang | 11.2 | 57 | 0 | 26-28 | 85 | 6.6 | Berawan |
| Semarang | 11.1 | 54 | 0 | 26-31 | 84 | 12.5 | Berawan |
| Jakarta Pusat | 9.2 | 45 | 0 | 25-30 | 87 | 6.4 | Berawan |
| Denpasar | 7.7 | 48 | 0 | 26-34 | 84 | 26.2 | Cerah Berawan |
| Makassar | 7.0 | 57 | 0 | 26-30 | 84 | 11.0 | Berawan |
| Banda Aceh | 4.9 | 33 | 0 | 24-30 | 87 | 13.5 | Berawan |
| Ambon | 3.7 | 9 | 0 | 24-34 | 87 | 5.7 | Berawan |
| Manado | 3.2 | 45 | 0 | 26-32 | 81 | 10.8 | Cerah Berawan |
| Pekanbaru | 2.6 | 15 | 0 | 24-29 | 92 | 9.3 | Cerah Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 162 | 40.5 | 18 |
| Cerah Berawan | 106 | 26.5 | 17 |
| Hujan Ringan | 79 | 19.8 | 15 |
| Cerah | 29 | 7.2 | 12 |
| Udara Kabur | 16 | 4.0 | 8 |
| Hujan Petir | 3 | 0.8 | 3 |
| Hujan Sedang | 3 | 0.8 | 2 |
| Petir | 2 | 0.5 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Denpasar** 18 Dec 13:00: suhu 34 C (Cerah Berawan)
- **Kupang** 17 Dec 13:00: suhu 34 C (Hujan Ringan)
- **Kupang** 18 Dec 13:00: suhu 34 C (Hujan Petir)
- **Kupang** 19 Dec 13:00: suhu 34 C (Hujan Ringan)
- **Ambon** 17 Dec 14:00: suhu 34 C (Cerah Berawan)
- **Ambon** 18 Dec 14:00: suhu 34 C (Cerah)
- **Ambon** 19 Dec 14:00: suhu 34 C (Hujan Ringan)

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
