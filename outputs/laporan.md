# Prakiraan Cuaca Indonesia

Analisis 19 kota, 402 slot prakiraan 3 jam (31 Des 2026 sampai 2 Jan 2027). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-31 01:46 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Ambon** 33 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 6.2 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-33 | 83 | 11.7 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-29 | 87 | 15.6 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-30 | 85 | 12.4 | Cerah Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 91 | 9.3 | Berawan |
| Bandung | 0.0 | 0 | 0 | 20-31 | 84 | 9.5 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 25-32 | 86 | 26.8 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-31 | 83 | 10.8 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-28 | 90 | 14.1 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-33 | 83 | 15.2 | Berawan |
| Makassar | 0.0 | 0 | 0 | 26-29 | 84 | 12.2 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 25-30 | 83 | 11.8 | Cerah |
| Mataram | 0.0 | 0 | 0 | 24-32 | 88 | 18.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 23-30 | 91 | 8.4 | Berawan |
| Padang | 0.0 | 0 | 0 | 26-28 | 84 | 8.6 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-30 | 89 | 9.3 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-30 | 90 | 9.7 | Berawan |
| Pontianak | 0.0 | 0 | 0 | 24-32 | 92 | 10.6 | Hujan Ringan |
| Semarang | 0.0 | 0 | 0 | 26-33 | 86 | 18.5 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-30 | 91 | 9.1 | Udara Kabur |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 157 | 39.1 | 18 |
| Cerah Berawan | 86 | 21.4 | 16 |
| Hujan Ringan | 80 | 19.9 | 16 |
| Cerah | 42 | 10.4 | 12 |
| Udara Kabur | 20 | 5.0 | 7 |
| Petir | 8 | 2.0 | 2 |
| Hujan Petir | 7 | 1.7 | 4 |
| Hujan Sedang | 2 | 0.5 | 2 |

## Peringatan dini

Tidak ada slot yang melewati ambang pada horizon prakiraan ini.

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
