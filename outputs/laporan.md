# Prakiraan Cuaca Indonesia

Analisis 19 kota, 411 slot prakiraan 3 jam (18 Des 2026 sampai 20 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-18 00:45 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 66 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Denpasar** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 5.8 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 66 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 85 | 5.3 | Cerah |
| Balikpapan | 0.0 | 0 | 0 | 24-30 | 86 | 16.9 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-29 | 87 | 10.7 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 92 | 9.8 | Berawan |
| Bandung | 0.0 | 0 | 0 | 20-27 | 90 | 6.9 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 25-34 | 85 | 15.0 | Cerah Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-31 | 87 | 11.1 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-26 | 92 | 8.8 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-33 | 88 | 18.8 | Berawan |
| Makassar | 0.0 | 0 | 0 | 26-30 | 83 | 12.3 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 25-30 | 84 | 10.7 | Cerah |
| Mataram | 0.0 | 0 | 0 | 25-34 | 88 | 27.8 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 92 | 7.7 | Hujan Ringan |
| Padang | 0.0 | 0 | 0 | 25-28 | 87 | 8.1 | Berawan |
| Palembang | 0.0 | 0 | 0 | 25-31 | 90 | 11.0 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-30 | 92 | 7.2 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-30 | 92 | 8.2 | Berawan |
| Semarang | 0.0 | 0 | 0 | 26-30 | 86 | 11.1 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 25-32 | 87 | 9.8 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 178 | 43.3 | 17 |
| Hujan Ringan | 92 | 22.4 | 18 |
| Cerah Berawan | 83 | 20.2 | 17 |
| Cerah | 32 | 7.8 | 9 |
| Udara Kabur | 12 | 2.9 | 4 |
| Hujan Petir | 7 | 1.7 | 3 |
| Hujan Sedang | 6 | 1.5 | 3 |
| Petir | 1 | 0.2 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Mataram** 20 Dec 12:00: suhu 34 C (Cerah Berawan)
- **Denpasar** 20 Dec 14:00: suhu 34 C (Hujan Ringan)
- **Denpasar** 19 Dec 14:00: suhu 34 C (Hujan Ringan)
- **Denpasar** 18 Dec 14:00: suhu 34 C (Hujan Petir)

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
