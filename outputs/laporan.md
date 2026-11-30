# Prakiraan Cuaca Indonesia

Analisis 19 kota, 397 slot prakiraan 3 jam (30 Nov 2026 sampai 2 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-11-30 02:45 UTC.

## Angka kunci

- Paling basah: **Medan** dengan 25.9 mm dalam 63 jam.
- Paling kering: **Ambon** dengan 0.0 mm.
- Suhu tertinggi: **Surabaya** 34 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 15.0 C (selisih harian rata-rata 6.5 C).
- Kota tanpa hujan sama sekali: 1 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Medan | 25.9 | 57 | 0 | 24-31 | 89 | 8.7 | Berawan |
| Pekanbaru | 21.0 | 45 | 0 | 24-31 | 89 | 8.3 | Hujan Ringan |
| Palembang | 17.7 | 57 | 0 | 24-32 | 90 | 7.3 | Berawan |
| Semarang | 16.7 | 24 | 0 | 25-31 | 85 | 12.5 | Berawan |
| Bandung | 16.3 | 36 | 0 | 19-27 | 87 | 9.6 | Berawan |
| Bandar Lampung | 13.8 | 42 | 0 | 24-31 | 87 | 12.9 | Hujan Ringan |
| Banda Aceh | 10.8 | 51 | 0 | 24-30 | 88 | 12.5 | Berawan |
| Kupang | 10.4 | 27 | 0 | 26-31 | 80 | 12.6 | Cerah |
| Pontianak | 10.0 | 36 | 0 | 24-30 | 91 | 10.4 | Berawan |
| Manado | 8.2 | 48 | 0 | 24-32 | 84 | 11.0 | Cerah |
| Jayapura | 8.0 | 30 | 0 | 23-29 | 90 | 16.4 | Cerah Berawan |
| Jakarta Pusat | 7.8 | 51 | 0 | 24-31 | 84 | 7.9 | Cerah Berawan |
| Surabaya | 6.4 | 39 | 0 | 25-34 | 83 | 27.8 | Cerah Berawan |
| Padang | 6.2 | 36 | 0 | 26-28 | 82 | 8.0 | Cerah |
| Balikpapan | 6.0 | 48 | 0 | 25-30 | 83 | 13.5 | Cerah |
| Mataram | 3.2 | 39 | 0 | 24-31 | 84 | 17.5 | Cerah |
| Makassar | 3.2 | 45 | 0 | 26-30 | 80 | 13.1 | Berawan |
| Denpasar | 1.0 | 12 | 0 | 26-32 | 82 | 27.3 | Cerah |
| Ambon | 0.0 | 0 | 0 | 24-33 | 80 | 13.9 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Cerah | 118 | 29.7 | 18 |
| Berawan | 108 | 27.2 | 19 |
| Cerah Berawan | 90 | 22.7 | 19 |
| Hujan Ringan | 65 | 16.4 | 15 |
| Udara Kabur | 11 | 2.8 | 7 |
| Petir | 3 | 0.8 | 2 |
| Hujan Sedang | 2 | 0.5 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 02 Dec 10:00: suhu 34 C (Cerah)
- **Surabaya** 01 Dec 10:00: suhu 34 C (Cerah)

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
