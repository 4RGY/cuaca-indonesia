# Prakiraan Cuaca Indonesia

Analisis 19 kota, 399 slot prakiraan 3 jam (29 Nov 2026 sampai 1 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-11-29 02:14 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 36.2 mm dalam 63 jam.
- Paling kering: **Ambon** dengan 3.0 mm.
- Suhu tertinggi: **Kupang** 34 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 15.0 C (selisih harian rata-rata 6.5 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 36.2 | 33 | 0 | 19-27 | 88 | 43.5 | Berawan |
| Medan | 24.4 | 60 | 0 | 24-30 | 90 | 6.9 | Hujan Ringan |
| Semarang | 21.3 | 33 | 0 | 25-30 | 86 | 11.4 | Hujan Ringan |
| Pekanbaru | 17.8 | 48 | 0 | 24-30 | 91 | 7.7 | Berawan |
| Palembang | 14.9 | 51 | 0 | 24-30 | 89 | 11.2 | Berawan |
| Padang | 14.5 | 54 | 0 | 25-28 | 85 | 9.3 | Berawan |
| Jakarta Pusat | 13.9 | 45 | 0 | 24-30 | 87 | 8.7 | Berawan |
| Bandar Lampung | 13.2 | 45 | 0 | 23-30 | 89 | 9.2 | Berawan |
| Kupang | 12.2 | 30 | 0 | 25-34 | 83 | 14.0 | Cerah |
| Banda Aceh | 11.6 | 51 | 0 | 24-28 | 89 | 6.5 | Berawan |
| Manado | 10.8 | 27 | 0 | 25-30 | 83 | 9.6 | Cerah |
| Surabaya | 10.7 | 51 | 0 | 24-33 | 82 | 18.5 | Berawan |
| Pontianak | 9.7 | 36 | 0 | 24-33 | 91 | 8.2 | Berawan |
| Denpasar | 6.7 | 30 | 0 | 24-34 | 84 | 27.8 | Cerah |
| Jayapura | 6.2 | 48 | 0 | 24-29 | 88 | 16.6 | Cerah Berawan |
| Mataram | 5.1 | 45 | 0 | 24-31 | 84 | 13.4 | Berawan |
| Balikpapan | 4.5 | 21 | 0 | 26-30 | 82 | 12.9 | Cerah |
| Makassar | 3.1 | 36 | 0 | 25-30 | 81 | 9.0 | Berawan |
| Ambon | 3.0 | 21 | 0 | 24-34 | 81 | 9.3 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 135 | 33.8 | 16 |
| Cerah | 98 | 24.6 | 15 |
| Hujan Ringan | 77 | 19.3 | 17 |
| Cerah Berawan | 69 | 17.3 | 19 |
| Udara Kabur | 13 | 3.3 | 5 |
| Hujan Petir | 3 | 0.8 | 1 |
| Hujan Sedang | 3 | 0.8 | 1 |
| Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Bandung** 30 Nov 15:00: angin 44 km/jam (Hujan Sedang)
- **Bandung** 30 Nov 12:00: angin 40 km/jam (Hujan Sedang)
- **Bandung** 29 Nov 15:00: angin 37 km/jam (Hujan Sedang)
- **Denpasar** 29 Nov 13:00: suhu 34 C (Berawan)
- **Denpasar** 30 Nov 13:00: suhu 34 C (Cerah)
- **Denpasar** 01 Dec 13:00: suhu 34 C (Cerah)
- **Ambon** 30 Nov 14:00: suhu 34 C (Cerah Berawan)
- **Kupang** 01 Dec 11:00: suhu 34 C (Hujan Petir)
- **Kupang** 01 Dec 14:00: suhu 34 C (Petir)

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
