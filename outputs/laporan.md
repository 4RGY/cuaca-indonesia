# Prakiraan Cuaca Indonesia

Analisis 19 kota, 397 slot prakiraan 3 jam (5 Des 2026 sampai 7 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-05 02:56 UTC.

## Angka kunci

- Paling basah: **Medan** dengan 21.5 mm dalam 63 jam.
- Paling kering: **Padang** dengan 2.1 mm.
- Suhu tertinggi: **Surabaya** 36 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 17.0 C (selisih harian rata-rata 6.7 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Medan | 21.5 | 48 | 0 | 24-30 | 89 | 8.4 | Berawan |
| Mataram | 20.3 | 39 | 0 | 24-32 | 87 | 27.4 | Cerah Berawan |
| Surabaya | 16.0 | 42 | 0 | 25-36 | 77 | 11.8 | Berawan |
| Kupang | 14.4 | 30 | 0 | 26-31 | 85 | 10.7 | Berawan |
| Ambon | 14.2 | 39 | 0 | 24-31 | 88 | 11.1 | Hujan Ringan |
| Denpasar | 13.7 | 39 | 0 | 26-32 | 82 | 10.6 | Berawan |
| Pontianak | 12.1 | 51 | 0 | 24-32 | 90 | 6.9 | Cerah Berawan |
| Pekanbaru | 10.6 | 54 | 0 | 24-32 | 89 | 7.8 | Berawan |
| Balikpapan | 10.3 | 45 | 0 | 25-30 | 86 | 15.5 | Berawan |
| Palembang | 9.6 | 45 | 0 | 24-32 | 87 | 9.9 | Cerah Berawan |
| Jakarta Pusat | 7.8 | 42 | 0 | 25-32 | 80 | 12.4 | Berawan |
| Semarang | 7.5 | 27 | 0 | 26-33 | 79 | 11.6 | Berawan |
| Bandung | 7.0 | 33 | 0 | 19-28 | 86 | 7.9 | Berawan |
| Manado | 6.8 | 21 | 0 | 24-31 | 86 | 6.9 | Cerah Berawan |
| Makassar | 6.4 | 24 | 0 | 26-32 | 83 | 9.2 | Berawan |
| Bandar Lampung | 6.3 | 48 | 0 | 24-32 | 84 | 17.5 | Berawan |
| Banda Aceh | 5.1 | 36 | 0 | 25-30 | 87 | 8.8 | Cerah Berawan |
| Jayapura | 4.1 | 42 | 0 | 24-28 | 89 | 12.3 | Berawan |
| Padang | 2.1 | 24 | 0 | 25-28 | 82 | 8.2 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 141 | 35.5 | 19 |
| Cerah Berawan | 107 | 27.0 | 19 |
| Cerah | 76 | 19.1 | 17 |
| Hujan Ringan | 55 | 13.9 | 16 |
| Udara Kabur | 14 | 3.5 | 6 |
| Hujan Sedang | 3 | 0.8 | 2 |
| Hujan Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 06 Dec 10:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 05 Dec 13:00: suhu 36 C (Cerah Berawan)
- **Surabaya** 05 Dec 10:00: suhu 35 C (Cerah)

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
