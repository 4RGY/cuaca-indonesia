# Prakiraan Cuaca Indonesia

Analisis 19 kota, 355 slot prakiraan 3 jam (13 Des 2026 sampai 15 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-13 09:10 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 31.1 mm dalam 57 jam.
- Paling kering: **Jayapura** dengan 3.2 mm.
- Suhu tertinggi: **Pontianak** 33 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 5.9 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 57 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 31.1 | 36 | 0 | 20-30 | 91 | 6.1 | Berawan |
| Bandar Lampung | 23.4 | 48 | 0 | 24-30 | 92 | 9.8 | Berawan |
| Pekanbaru | 19.1 | 42 | 0 | 24-30 | 91 | 7.1 | Berawan |
| Palembang | 17.8 | 45 | 0 | 24-31 | 89 | 11.1 | Berawan |
| Mataram | 15.6 | 24 | 0 | 25-32 | 90 | 18.5 | Berawan |
| Pontianak | 13.4 | 39 | 0 | 24-33 | 93 | 8.3 | Berawan |
| Kupang | 11.4 | 27 | 0 | 25-30 | 87 | 8.0 | Cerah |
| Denpasar | 11.2 | 24 | 0 | 25-31 | 87 | 17.8 | Berawan |
| Semarang | 11.1 | 30 | 0 | 26-33 | 85 | 18.5 | Berawan |
| Jakarta Pusat | 9.4 | 36 | 0 | 25-29 | 87 | 8.0 | Berawan |
| Padang | 8.6 | 57 | 0 | 25-27 | 85 | 8.0 | Berawan |
| Surabaya | 7.8 | 36 | 0 | 25-32 | 90 | 6.0 | Berawan |
| Makassar | 6.9 | 36 | 0 | 26-29 | 86 | 12.1 | Berawan |
| Medan | 6.9 | 33 | 0 | 23-30 | 90 | 7.3 | Berawan |
| Ambon | 6.4 | 15 | 0 | 24-33 | 90 | 9.5 | Berawan |
| Banda Aceh | 6.1 | 36 | 0 | 24-29 | 89 | 8.7 | Berawan |
| Balikpapan | 5.2 | 42 | 0 | 25-29 | 86 | 18.3 | Berawan |
| Manado | 5.1 | 30 | 0 | 25-30 | 85 | 8.8 | Cerah |
| Jayapura | 3.2 | 45 | 0 | 24-28 | 89 | 12.6 | Cerah Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 179 | 50.4 | 19 |
| Hujan Ringan | 60 | 16.9 | 16 |
| Cerah Berawan | 57 | 16.1 | 16 |
| Cerah | 32 | 9.0 | 9 |
| Udara Kabur | 16 | 4.5 | 6 |
| Hujan Petir | 4 | 1.1 | 2 |
| Hujan Sedang | 4 | 1.1 | 3 |
| Petir | 3 | 0.8 | 2 |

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
