# Prakiraan Cuaca Indonesia

Analisis 19 kota, 333 slot prakiraan 3 jam (15 Des 2026 sampai 18 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-15 15:29 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 36.3 mm dalam 51 jam.
- Paling kering: **Manado** dengan 0.7 mm.
- Suhu tertinggi: **Denpasar** 33 C.
- Suhu terendah: **Bandung** 21 C.
- Rentang suhu antar kota: 12.0 C (selisih harian rata-rata 5.6 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 51 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 36.3 | 39 | 0 | 21-28 | 91 | 4.9 | Hujan Ringan |
| Bandar Lampung | 27.5 | 42 | 0 | 24-30 | 93 | 14.7 | Hujan Ringan |
| Denpasar | 22.1 | 24 | 0 | 27-33 | 86 | 11.8 | Cerah Berawan |
| Mataram | 16.0 | 42 | 0 | 24-30 | 90 | 9.2 | Berawan |
| Ambon | 14.7 | 30 | 0 | 25-29 | 91 | 8.2 | Cerah Berawan |
| Palembang | 14.1 | 39 | 0 | 25-33 | 92 | 10.2 | Berawan |
| Jakarta Pusat | 13.6 | 36 | 0 | 25-30 | 88 | 7.0 | Berawan |
| Kupang | 12.7 | 27 | 0 | 26-32 | 88 | 22.2 | Berawan |
| Makassar | 11.9 | 33 | 0 | 26-30 | 87 | 10.3 | Berawan |
| Pontianak | 11.3 | 39 | 0 | 25-30 | 94 | 10.1 | Berawan |
| Padang | 11.0 | 48 | 0 | 25-27 | 87 | 6.0 | Berawan |
| Semarang | 10.6 | 27 | 0 | 26-31 | 84 | 19.1 | Berawan |
| Surabaya | 10.2 | 30 | 0 | 24-32 | 90 | 18.5 | Berawan |
| Balikpapan | 8.0 | 48 | 0 | 24-30 | 85 | 22.8 | Berawan |
| Jayapura | 6.9 | 51 | 0 | 24-27 | 91 | 12.1 | Cerah Berawan |
| Medan | 6.6 | 33 | 0 | 24-31 | 90 | 5.3 | Berawan |
| Banda Aceh | 4.0 | 27 | 0 | 24-30 | 88 | 8.9 | Berawan |
| Pekanbaru | 3.3 | 15 | 0 | 24-29 | 93 | 10.1 | Cerah Berawan |
| Manado | 0.7 | 12 | 0 | 26-33 | 81 | 10.3 | Cerah Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 138 | 41.4 | 17 |
| Cerah Berawan | 91 | 27.3 | 17 |
| Hujan Ringan | 71 | 21.3 | 18 |
| Cerah | 14 | 4.2 | 5 |
| Udara Kabur | 10 | 3.0 | 5 |
| Hujan Sedang | 5 | 1.5 | 4 |
| Hujan Petir | 2 | 0.6 | 2 |
| Petir | 2 | 0.6 | 2 |

## Peringatan dini

Tidak ada slot yang melewati ambang pada horizon prakiraan ini.

## Gambar

![total curah hujan 51 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
