# Prakiraan Cuaca Indonesia

Analisis 19 kota, 355 slot prakiraan 3 jam (10 Des 2026 sampai 12 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-10 09:47 UTC.

## Angka kunci

- Paling basah: **Pekanbaru** dengan 11.1 mm dalam 57 jam.
- Paling kering: **Manado** dengan 1.4 mm.
- Suhu tertinggi: **Palembang** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.7 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 57 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Pekanbaru | 11.1 | 24 | 0 | 24-31 | 90 | 7.1 | Cerah Berawan |
| Palembang | 10.4 | 33 | 0 | 25-34 | 90 | 9.9 | Berawan |
| Ambon | 10.3 | 27 | 0 | 23-32 | 90 | 8.8 | Cerah |
| Semarang | 10.3 | 42 | 0 | 25-32 | 85 | 12.0 | Berawan |
| Jakarta Pusat | 10.2 | 39 | 0 | 25-31 | 85 | 11.2 | Hujan Ringan |
| Medan | 9.9 | 51 | 0 | 24-31 | 89 | 7.7 | Cerah Berawan |
| Bandung | 9.8 | 30 | 0 | 20-29 | 85 | 8.2 | Berawan |
| Kupang | 9.8 | 30 | 0 | 25-31 | 83 | 8.2 | Cerah |
| Padang | 7.9 | 39 | 0 | 26-28 | 85 | 5.4 | Berawan |
| Bandar Lampung | 7.5 | 27 | 0 | 24-31 | 88 | 10.2 | Berawan |
| Makassar | 7.4 | 24 | 0 | 26-32 | 84 | 8.3 | Berawan |
| Surabaya | 6.7 | 39 | 0 | 25-34 | 85 | 27.8 | Berawan |
| Pontianak | 5.5 | 27 | 0 | 25-32 | 92 | 11.3 | Cerah Berawan |
| Denpasar | 4.9 | 27 | 0 | 26-33 | 83 | 27.2 | Berawan |
| Mataram | 4.9 | 27 | 0 | 24-32 | 88 | 18.5 | Cerah Berawan |
| Jayapura | 4.7 | 36 | 0 | 24-30 | 90 | 11.7 | Cerah Berawan |
| Banda Aceh | 4.7 | 30 | 0 | 24-30 | 88 | 9.5 | Berawan |
| Balikpapan | 4.6 | 33 | 0 | 26-29 | 88 | 20.2 | Berawan |
| Manado | 1.4 | 15 | 0 | 25-31 | 83 | 9.6 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 124 | 34.9 | 15 |
| Cerah Berawan | 107 | 30.1 | 19 |
| Cerah | 58 | 16.3 | 17 |
| Hujan Ringan | 46 | 13.0 | 16 |
| Udara Kabur | 14 | 3.9 | 5 |
| Petir | 3 | 0.8 | 2 |
| Hujan Petir | 2 | 0.6 | 2 |
| Kabut/Asap | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 12 Dec 10:00: suhu 34 C (Berawan)
- **Palembang** 12 Dec 11:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 11 Dec 10:00: suhu 34 C (Berawan)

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
