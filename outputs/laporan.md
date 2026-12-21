# Prakiraan Cuaca Indonesia

Analisis 19 kota, 410 slot prakiraan 3 jam (21 Des 2026 sampai 23 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-21 00:29 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 66 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Palembang** 33 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.1 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 66 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 26-32 | 77 | 16.6 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-31 | 88 | 17.7 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-30 | 84 | 16.1 | Cerah |
| Bandar Lampung | 0.0 | 0 | 0 | 24-29 | 92 | 7.6 | Berawan |
| Bandung | 0.0 | 0 | 0 | 19-30 | 81 | 17.1 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-30 | 86 | 18.4 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-31 | 83 | 14.4 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 23-29 | 86 | 9.9 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-31 | 92 | 27.8 | Hujan Ringan |
| Makassar | 0.0 | 0 | 0 | 27-29 | 83 | 19.3 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 25-31 | 83 | 13.9 | Berawan |
| Mataram | 0.0 | 0 | 0 | 24-31 | 87 | 16.4 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 88 | 9.1 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 85 | 7.8 | Berawan |
| Palembang | 0.0 | 0 | 0 | 25-33 | 92 | 12.2 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-31 | 89 | 9.5 | Cerah Berawan |
| Pontianak | 0.0 | 0 | 0 | 24-31 | 89 | 11.5 | Berawan |
| Semarang | 0.0 | 0 | 0 | 24-30 | 88 | 9.9 | Hujan Ringan |
| Surabaya | 0.0 | 0 | 0 | 24-31 | 90 | 8.8 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 177 | 43.2 | 18 |
| Hujan Ringan | 82 | 20.0 | 17 |
| Cerah Berawan | 71 | 17.3 | 14 |
| Cerah | 43 | 10.5 | 11 |
| Udara Kabur | 17 | 4.1 | 7 |
| Hujan Petir | 10 | 2.4 | 2 |
| Hujan Sedang | 6 | 1.5 | 4 |
| Petir | 3 | 0.7 | 3 |
| Kabut/Asap | 1 | 0.2 | 1 |

## Peringatan dini

Tidak ada slot yang melewati ambang pada horizon prakiraan ini.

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
