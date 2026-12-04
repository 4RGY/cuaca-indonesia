# Prakiraan Cuaca Indonesia

Analisis 19 kota, 346 slot prakiraan 3 jam (4 Des 2026 sampai 6 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-04 10:41 UTC.

## Angka kunci

- Paling basah: **Semarang** dengan 32.9 mm dalam 54 jam.
- Paling kering: **Ambon** dengan 1.3 mm.
- Suhu tertinggi: **Kupang** 36 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 17.0 C (selisih harian rata-rata 7.1 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 54 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Semarang | 32.9 | 24 | 0 | 26-32 | 80 | 10.3 | Cerah |
| Medan | 22.4 | 36 | 0 | 24-33 | 91 | 7.8 | Berawan |
| Bandung | 12.4 | 24 | 0 | 19-29 | 85 | 7.3 | Cerah |
| Mataram | 10.3 | 27 | 0 | 24-30 | 89 | 11.3 | Berawan |
| Kupang | 9.3 | 27 | 0 | 25-36 | 84 | 29.6 | Cerah Berawan |
| Manado | 7.6 | 24 | 0 | 25-31 | 89 | 7.5 | Cerah |
| Pontianak | 6.5 | 39 | 0 | 24-32 | 92 | 7.0 | Berawan |
| Jakarta Pusat | 6.3 | 36 | 0 | 24-32 | 84 | 9.0 | Berawan |
| Palembang | 5.7 | 33 | 0 | 24-32 | 90 | 10.5 | Berawan |
| Pekanbaru | 4.7 | 33 | 0 | 25-32 | 90 | 6.9 | Berawan |
| Makassar | 3.6 | 24 | 0 | 27-30 | 83 | 9.1 | Berawan |
| Bandar Lampung | 3.0 | 18 | 0 | 24-31 | 81 | 16.0 | Berawan |
| Balikpapan | 2.8 | 27 | 0 | 25-32 | 86 | 16.4 | Berawan |
| Denpasar | 2.7 | 3 | 0 | 25-32 | 81 | 10.4 | Cerah Berawan |
| Banda Aceh | 2.6 | 27 | 0 | 24-29 | 88 | 8.1 | Cerah Berawan |
| Surabaya | 1.7 | 15 | 0 | 25-36 | 73 | 10.6 | Berawan |
| Padang | 1.6 | 24 | 0 | 25-28 | 83 | 7.8 | Berawan |
| Jayapura | 1.4 | 24 | 0 | 24-28 | 87 | 11.7 | Cerah Berawan |
| Ambon | 1.3 | 3 | 0 | 25-34 | 88 | 10.7 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 109 | 31.5 | 17 |
| Cerah Berawan | 103 | 29.8 | 19 |
| Cerah | 92 | 26.6 | 17 |
| Hujan Ringan | 32 | 9.2 | 13 |
| Udara Kabur | 6 | 1.7 | 4 |
| Hujan Petir | 3 | 0.9 | 2 |
| Hujan Sedang | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Kupang** 05 Dec 13:00: suhu 35 C (Hujan Petir)
- **Kupang** 06 Dec 13:00: suhu 35 C (Hujan Ringan)
- **Ambon** 06 Dec 14:00: suhu 34 C (Cerah)
- **Surabaya** 05 Dec 12:00: suhu 36 C (Berawan)
- **Kupang** 06 Dec 10:00: suhu 36 C (Hujan Ringan)
- **Ambon** 05 Dec 14:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 05 Dec 09:00: suhu 34 C (Berawan)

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
