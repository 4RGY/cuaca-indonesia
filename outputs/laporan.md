# Prakiraan Cuaca Indonesia

Analisis 19 kota, 355 slot prakiraan 3 jam (14 Des 2026 sampai 16 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-14 09:33 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 27.4 mm dalam 57 jam.
- Paling kering: **Balikpapan** dengan 1.7 mm.
- Suhu tertinggi: **Denpasar** 33 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 5.6 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 57 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 27.4 | 27 | 0 | 20-30 | 91 | 7.3 | Berawan |
| Ambon | 21.8 | 36 | 0 | 25-30 | 90 | 8.0 | Hujan Ringan |
| Bandar Lampung | 19.1 | 39 | 0 | 24-30 | 92 | 10.9 | Berawan |
| Semarang | 13.2 | 39 | 0 | 26-30 | 86 | 11.8 | Berawan |
| Mataram | 12.6 | 42 | 0 | 25-31 | 90 | 27.8 | Berawan |
| Pontianak | 11.6 | 42 | 0 | 24-32 | 94 | 8.9 | Berawan |
| Kupang | 10.7 | 12 | 0 | 25-32 | 88 | 27.8 | Cerah |
| Denpasar | 9.3 | 45 | 0 | 26-33 | 87 | 13.6 | Berawan |
| Palembang | 9.1 | 48 | 0 | 24-30 | 90 | 8.1 | Berawan |
| Jakarta Pusat | 6.7 | 42 | 0 | 25-30 | 86 | 10.4 | Berawan |
| Medan | 6.5 | 39 | 0 | 23-31 | 89 | 7.2 | Berawan |
| Manado | 6.1 | 27 | 0 | 25-30 | 87 | 8.0 | Cerah |
| Banda Aceh | 5.4 | 30 | 0 | 24-30 | 89 | 7.2 | Berawan |
| Pekanbaru | 5.1 | 42 | 0 | 24-31 | 90 | 8.2 | Berawan |
| Surabaya | 4.9 | 21 | 0 | 25-31 | 89 | 10.2 | Berawan |
| Padang | 4.3 | 36 | 0 | 26-27 | 86 | 6.8 | Berawan |
| Makassar | 3.5 | 36 | 0 | 26-29 | 86 | 9.3 | Berawan |
| Jayapura | 2.5 | 12 | 0 | 24-27 | 91 | 13.0 | Cerah Berawan |
| Balikpapan | 1.7 | 9 | 0 | 25-29 | 88 | 17.1 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 186 | 52.4 | 19 |
| Cerah Berawan | 67 | 18.9 | 17 |
| Hujan Ringan | 51 | 14.4 | 15 |
| Cerah | 26 | 7.3 | 10 |
| Udara Kabur | 20 | 5.6 | 6 |
| Hujan Petir | 3 | 0.8 | 2 |
| Hujan Sedang | 1 | 0.3 | 1 |
| Petir | 1 | 0.3 | 1 |

## Peringatan dini

Tidak ada slot yang melewati ambang pada horizon prakiraan ini.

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
