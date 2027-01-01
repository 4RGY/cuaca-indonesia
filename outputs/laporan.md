# Prakiraan Cuaca Indonesia

Analisis 19 kota, 399 slot prakiraan 3 jam (1 Jan 2027 sampai 3 Jan 2027). Sumber: API prakiraan cuaca BMKG. Dibuat 2027-01-01 01:56 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Denpasar** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.6 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 81 | 12.2 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-28 | 89 | 17.4 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-31 | 83 | 16.9 | Cerah |
| Bandar Lampung | 0.0 | 0 | 0 | 23-30 | 90 | 9.7 | Cerah Berawan |
| Bandung | 0.0 | 0 | 0 | 20-28 | 84 | 10.8 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 25-34 | 86 | 27.8 | Cerah |
| Jakarta Pusat | 0.0 | 0 | 0 | 24-31 | 85 | 8.6 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 23-26 | 91 | 12.1 | Berawan |
| Kupang | 0.0 | 0 | 0 | 25-34 | 84 | 37.0 | Cerah |
| Makassar | 0.0 | 0 | 0 | 26-29 | 85 | 11.8 | Berawan |
| Manado | 0.0 | 0 | 0 | 25-32 | 83 | 11.3 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 24-32 | 86 | 18.5 | Cerah Berawan |
| Medan | 0.0 | 0 | 0 | 23-30 | 90 | 7.0 | Berawan |
| Padang | 0.0 | 0 | 0 | 26-29 | 84 | 8.8 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-34 | 88 | 13.3 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-31 | 90 | 7.2 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-31 | 92 | 6.4 | Cerah Berawan |
| Semarang | 0.0 | 0 | 0 | 25-30 | 86 | 9.2 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-34 | 89 | 26.2 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 159 | 39.8 | 19 |
| Cerah Berawan | 87 | 21.8 | 18 |
| Hujan Ringan | 73 | 18.3 | 18 |
| Cerah | 64 | 16.0 | 15 |
| Udara Kabur | 8 | 2.0 | 5 |
| Hujan Petir | 4 | 1.0 | 4 |
| Hujan Sedang | 2 | 0.5 | 2 |
| Petir | 2 | 0.5 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Kupang** 01 Jan 13:00: angin 37 km/jam, suhu 34 C (Berawan)
- **Kupang** 02 Jan 13:00: angin 37 km/jam, suhu 34 C (Hujan Ringan)
- **Denpasar** 01 Jan 13:00: suhu 34 C (Berawan)
- **Denpasar** 02 Jan 13:00: suhu 34 C (Cerah)
- **Denpasar** 03 Jan 13:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 02 Jan 12:00: suhu 34 C (Cerah Berawan)
- **Kupang** 03 Jan 13:00: suhu 34 C (Berawan)
- **Denpasar** 01 Jan 10:00: suhu 34 C (Cerah)
- **Denpasar** 02 Jan 10:00: suhu 34 C (Cerah)
- **Palembang** 02 Jan 12:00: suhu 34 C (Berawan)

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
