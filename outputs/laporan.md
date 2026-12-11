# Prakiraan Cuaca Indonesia

Analisis 19 kota, 349 slot prakiraan 3 jam (11 Des 2026 sampai 13 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-11 10:56 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 26.5 mm dalam 54 jam.
- Paling kering: **Manado** dengan 2.3 mm.
- Suhu tertinggi: **Surabaya** 36 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 16.0 C (selisih harian rata-rata 6.7 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 54 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 26.5 | 30 | 0 | 20-29 | 87 | 8.6 | Hujan Ringan |
| Medan | 18.3 | 42 | 0 | 24-30 | 91 | 7.6 | Cerah Berawan |
| Semarang | 18.3 | 30 | 0 | 25-33 | 84 | 13.0 | Berawan |
| Ambon | 16.9 | 27 | 0 | 25-32 | 88 | 10.4 | Hujan Ringan |
| Bandar Lampung | 12.3 | 30 | 0 | 24-31 | 90 | 9.9 | Berawan |
| Pekanbaru | 11.4 | 30 | 0 | 24-30 | 90 | 6.5 | Berawan |
| Jakarta Pusat | 9.6 | 36 | 0 | 25-31 | 86 | 9.8 | Berawan |
| Banda Aceh | 9.2 | 45 | 0 | 24-29 | 89 | 12.0 | Berawan |
| Pontianak | 9.0 | 24 | 0 | 24-31 | 92 | 7.0 | Cerah Berawan |
| Kupang | 8.2 | 27 | 0 | 25-34 | 88 | 27.8 | Cerah |
| Padang | 8.1 | 45 | 0 | 25-28 | 86 | 5.8 | Berawan |
| Surabaya | 5.7 | 36 | 0 | 25-36 | 86 | 10.0 | Berawan |
| Mataram | 5.4 | 27 | 0 | 24-33 | 87 | 18.5 | Cerah |
| Balikpapan | 5.0 | 36 | 0 | 25-29 | 86 | 19.1 | Berawan |
| Palembang | 4.6 | 39 | 0 | 25-31 | 89 | 7.5 | Berawan |
| Denpasar | 3.7 | 18 | 0 | 26-35 | 83 | 31.5 | Berawan |
| Jayapura | 3.3 | 42 | 0 | 24-28 | 89 | 11.5 | Berawan |
| Makassar | 3.0 | 24 | 0 | 26-30 | 85 | 9.5 | Berawan |
| Manado | 2.3 | 24 | 0 | 24-32 | 84 | 8.9 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 118 | 33.8 | 18 |
| Cerah Berawan | 84 | 24.1 | 18 |
| Cerah | 71 | 20.3 | 16 |
| Hujan Ringan | 57 | 16.3 | 14 |
| Udara Kabur | 14 | 4.0 | 6 |
| Hujan Sedang | 4 | 1.1 | 2 |
| Hujan Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Denpasar** 12 Dec 13:00: angin 32 km/jam, suhu 35 C (Cerah Berawan)
- **Kupang** 12 Dec 13:00: suhu 34 C (Berawan)
- **Surabaya** 12 Dec 11:00: suhu 36 C (Cerah)
- **Surabaya** 13 Dec 11:00: suhu 35 C (Udara Kabur)
- **Kupang** 13 Dec 13:00: suhu 34 C (Berawan)
- **Kupang** 13 Dec 10:00: suhu 34 C (Cerah Berawan)

## Gambar

![total curah hujan 54 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
