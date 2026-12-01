# Prakiraan Cuaca Indonesia

Analisis 19 kota, 353 slot prakiraan 3 jam (1 Des 2026 sampai 3 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-01 09:58 UTC.

## Angka kunci

- Paling basah: **Palembang** dengan 16.7 mm dalam 57 jam.
- Paling kering: **Denpasar** dengan 0.0 mm.
- Suhu tertinggi: **Kupang** 36 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 17.0 C (selisih harian rata-rata 6.9 C).
- Kota tanpa hujan sama sekali: 1 dari 19.

## Ringkasan per kota

| Kota | Hujan 57 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Palembang | 16.7 | 36 | 0 | 24-32 | 90 | 7.2 | Udara Kabur |
| Medan | 11.3 | 33 | 0 | 24-31 | 88 | 8.4 | Cerah Berawan |
| Bandung | 9.8 | 15 | 0 | 19-32 | 84 | 10.0 | Berawan |
| Manado | 8.7 | 30 | 0 | 25-28 | 86 | 11.3 | Cerah Berawan |
| Pontianak | 7.9 | 33 | 0 | 24-31 | 93 | 8.5 | Cerah Berawan |
| Banda Aceh | 6.1 | 27 | 0 | 24-30 | 88 | 12.0 | Cerah Berawan |
| Jayapura | 5.7 | 42 | 0 | 23-27 | 92 | 7.9 | Cerah Berawan |
| Bandar Lampung | 5.2 | 27 | 0 | 24-32 | 86 | 13.8 | Berawan |
| Pekanbaru | 4.7 | 15 | 0 | 24-31 | 89 | 5.8 | Berawan |
| Padang | 4.1 | 48 | 0 | 25-28 | 84 | 6.3 | Berawan |
| Kupang | 3.7 | 24 | 0 | 25-36 | 78 | 29.6 | Cerah |
| Jakarta Pusat | 3.5 | 27 | 0 | 25-31 | 85 | 10.2 | Cerah Berawan |
| Ambon | 3.4 | 6 | 0 | 25-33 | 86 | 12.1 | Cerah |
| Surabaya | 3.4 | 21 | 0 | 25-35 | 78 | 27.8 | Cerah |
| Makassar | 3.2 | 9 | 0 | 26-33 | 83 | 10.9 | Cerah Berawan |
| Semarang | 2.5 | 24 | 0 | 25-33 | 84 | 18.5 | Cerah |
| Balikpapan | 2.0 | 15 | 0 | 25-29 | 87 | 12.2 | Berawan |
| Mataram | 0.4 | 9 | 0 | 25-30 | 82 | 13.3 | Cerah |
| Denpasar | 0.0 | 0 | 0 | 26-32 | 77 | 27.8 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Cerah | 108 | 30.6 | 19 |
| Cerah Berawan | 106 | 30.0 | 19 |
| Berawan | 99 | 28.0 | 17 |
| Hujan Ringan | 29 | 8.2 | 12 |
| Udara Kabur | 9 | 2.5 | 3 |
| Hujan Sedang | 2 | 0.6 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Kupang** 02 Dec 12:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 02 Dec 11:00: suhu 34 C (Cerah)
- **Surabaya** 03 Dec 11:00: suhu 35 C (Cerah)
- **Surabaya** 03 Dec 14:00: suhu 35 C (Cerah)
- **Kupang** 03 Dec 12:00: suhu 36 C (Cerah)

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
