# Prakiraan Cuaca Indonesia

Analisis 19 kota, 416 slot prakiraan 3 jam (20 Des 2026 sampai 22 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-19 23:55 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 66 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Denpasar** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.0 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 66 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-32 | 82 | 18.1 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-31 | 84 | 14.6 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-29 | 85 | 14.2 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-28 | 93 | 8.0 | Hujan Ringan |
| Bandung | 0.0 | 0 | 0 | 20-26 | 89 | 6.8 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 25-34 | 87 | 24.3 | Cerah Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-31 | 86 | 12.2 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-29 | 87 | 13.4 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-33 | 91 | 16.3 | Berawan |
| Makassar | 0.0 | 0 | 0 | 25-29 | 85 | 18.5 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 25-30 | 83 | 12.0 | Berawan |
| Mataram | 0.0 | 0 | 0 | 25-33 | 88 | 22.2 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 89 | 9.7 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 86 | 7.9 | Berawan |
| Palembang | 0.0 | 0 | 0 | 25-31 | 90 | 10.9 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-31 | 90 | 9.5 | Berawan |
| Pontianak | 0.0 | 0 | 0 | 24-32 | 90 | 7.7 | Cerah Berawan |
| Semarang | 0.0 | 0 | 0 | 25-29 | 89 | 9.2 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 25-32 | 90 | 9.6 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 193 | 46.4 | 17 |
| Cerah Berawan | 92 | 22.1 | 15 |
| Hujan Ringan | 76 | 18.3 | 15 |
| Cerah | 32 | 7.7 | 8 |
| Udara Kabur | 16 | 3.8 | 6 |
| Hujan Petir | 4 | 1.0 | 4 |
| Hujan Sedang | 2 | 0.5 | 1 |
| Petir | 1 | 0.2 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Denpasar** 20 Dec 14:00: suhu 34 C (Cerah Berawan)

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
