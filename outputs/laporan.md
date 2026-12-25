# Prakiraan Cuaca Indonesia

Analisis 19 kota, 399 slot prakiraan 3 jam (25 Des 2026 sampai 27 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-25 01:26 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Semarang** 34 C.
- Suhu terendah: **Bandung** 21 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 6.1 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 24-31 | 86 | 10.4 | Cerah Berawan |
| Balikpapan | 0.0 | 0 | 0 | 24-31 | 84 | 17.8 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-30 | 85 | 16.0 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 93 | 5.7 | Hujan Ringan |
| Bandung | 0.0 | 0 | 0 | 21-26 | 88 | 17.5 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 25-32 | 81 | 21.9 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-29 | 86 | 13.9 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 91 | 14.1 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 26-33 | 84 | 12.9 | Berawan |
| Makassar | 0.0 | 0 | 0 | 25-32 | 84 | 16.2 | Berawan |
| Manado | 0.0 | 0 | 0 | 24-30 | 85 | 7.4 | Cerah |
| Mataram | 0.0 | 0 | 0 | 25-32 | 84 | 18.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 90 | 9.8 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 87 | 9.4 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-29 | 92 | 10.2 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-28 | 93 | 10.1 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-31 | 92 | 10.7 | Cerah Berawan |
| Semarang | 0.0 | 0 | 0 | 25-34 | 88 | 18.5 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-33 | 88 | 12.8 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 185 | 46.4 | 18 |
| Cerah Berawan | 87 | 21.8 | 14 |
| Hujan Ringan | 86 | 21.6 | 16 |
| Cerah | 25 | 6.3 | 10 |
| Udara Kabur | 8 | 2.0 | 5 |
| Hujan Petir | 3 | 0.8 | 2 |
| Hujan Sedang | 3 | 0.8 | 3 |
| Petir | 2 | 0.5 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Semarang** 25 Dec 12:00: suhu 34 C (Berawan)
- **Semarang** 26 Dec 12:00: suhu 34 C (Hujan Ringan)
- **Semarang** 27 Dec 12:00: suhu 34 C (Berawan)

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
