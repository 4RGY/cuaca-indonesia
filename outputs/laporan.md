# Prakiraan Cuaca Indonesia

Analisis 19 kota, 353 slot prakiraan 3 jam (16 Des 2026 sampai 18 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-16 09:32 UTC.

## Angka kunci

- Paling basah: **Palembang** dengan 26.4 mm dalam 57 jam.
- Paling kering: **Manado** dengan 2.8 mm.
- Suhu tertinggi: **Palembang** 35 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 15.0 C (selisih harian rata-rata 6.3 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 57 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Palembang | 26.4 | 54 | 0 | 24-35 | 91 | 7.3 | Berawan |
| Bandung | 24.2 | 24 | 0 | 20-32 | 91 | 8.0 | Berawan |
| Pekanbaru | 23.3 | 36 | 0 | 24-29 | 93 | 5.6 | Hujan Ringan |
| Ambon | 20.1 | 39 | 0 | 24-30 | 90 | 9.2 | Hujan Ringan |
| Padang | 16.8 | 54 | 0 | 25-27 | 86 | 5.9 | Berawan |
| Pontianak | 14.8 | 45 | 0 | 24-31 | 95 | 7.2 | Cerah Berawan |
| Bandar Lampung | 14.4 | 45 | 0 | 24-29 | 92 | 10.4 | Berawan |
| Kupang | 12.6 | 24 | 0 | 25-33 | 88 | 22.2 | Berawan |
| Jakarta Pusat | 12.5 | 51 | 0 | 25-30 | 88 | 12.2 | Berawan |
| Medan | 11.7 | 33 | 0 | 24-31 | 91 | 5.3 | Berawan |
| Surabaya | 8.9 | 45 | 0 | 25-32 | 89 | 9.1 | Berawan |
| Makassar | 8.7 | 27 | 0 | 26-30 | 85 | 10.0 | Berawan |
| Denpasar | 7.3 | 21 | 0 | 24-30 | 85 | 27.2 | Cerah Berawan |
| Banda Aceh | 7.1 | 30 | 0 | 24-30 | 89 | 9.0 | Cerah Berawan |
| Balikpapan | 6.3 | 30 | 0 | 25-29 | 86 | 17.2 | Berawan |
| Jayapura | 6.1 | 24 | 0 | 24-30 | 91 | 13.3 | Cerah Berawan |
| Mataram | 5.8 | 42 | 0 | 25-30 | 89 | 10.2 | Cerah Berawan |
| Semarang | 5.7 | 45 | 0 | 26-30 | 86 | 12.6 | Berawan |
| Manado | 2.8 | 24 | 0 | 24-33 | 82 | 7.5 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 133 | 37.7 | 19 |
| Cerah Berawan | 92 | 26.1 | 18 |
| Hujan Ringan | 78 | 22.1 | 18 |
| Cerah | 26 | 7.4 | 9 |
| Udara Kabur | 15 | 4.2 | 5 |
| Hujan Petir | 7 | 2.0 | 4 |
| Hujan Sedang | 1 | 0.3 | 1 |
| Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Palembang** 17 Dec 14:00: suhu 35 C (Hujan Petir)

## Gambar

![total curah hujan 57 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
