# Prakiraan Cuaca Indonesia

Analisis 19 kota, 407 slot prakiraan 3 jam (26 Des 2026 sampai 28 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-26 01:18 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Surabaya** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 5.9 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 85 | 8.5 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 84 | 15.2 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-29 | 90 | 19.5 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-29 | 93 | 9.0 | Berawan |
| Bandung | 0.0 | 0 | 0 | 20-27 | 83 | 36.2 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-33 | 84 | 37.0 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-31 | 83 | 15.8 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 23-28 | 89 | 14.6 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-32 | 85 | 29.6 | Hujan Ringan |
| Makassar | 0.0 | 0 | 0 | 26-30 | 84 | 14.1 | Berawan |
| Manado | 0.0 | 0 | 0 | 24-30 | 85 | 7.9 | Cerah |
| Mataram | 0.0 | 0 | 0 | 24-33 | 87 | 27.8 | Berawan |
| Medan | 0.0 | 0 | 0 | 23-29 | 93 | 7.8 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 87 | 8.2 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-30 | 91 | 10.5 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-30 | 93 | 8.7 | Berawan |
| Pontianak | 0.0 | 0 | 0 | 24-30 | 92 | 9.3 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-29 | 88 | 11.3 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 25-34 | 89 | 24.6 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 193 | 47.4 | 19 |
| Hujan Ringan | 93 | 22.9 | 18 |
| Cerah Berawan | 76 | 18.7 | 18 |
| Cerah | 29 | 7.1 | 12 |
| Udara Kabur | 11 | 2.7 | 5 |
| Hujan Petir | 3 | 0.7 | 2 |
| Hujan Sedang | 2 | 0.5 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Denpasar** 27 Dec 10:00: angin 37 km/jam (Berawan)
- **Denpasar** 27 Dec 13:00: angin 37 km/jam (Berawan)
- **Denpasar** 27 Dec 16:00: angin 36 km/jam (Berawan)
- **Bandung** 26 Dec 14:00: angin 36 km/jam (Hujan Ringan)
- **Surabaya** 26 Dec 11:00: suhu 34 C (Hujan Ringan)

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
