# Prakiraan Cuaca Indonesia

Analisis 19 kota, 323 slot prakiraan 3 jam (4 Des 2026 sampai 6 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-03 21:02 UTC.

## Angka kunci

- Paling basah: **Pontianak** dengan 18.0 mm dalam 51 jam.
- Paling kering: **Jayapura** dengan 1.0 mm.
- Suhu tertinggi: **Surabaya** 36 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 17.0 C (selisih harian rata-rata 6.8 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 51 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Pontianak | 18.0 | 36 | 0 | 24-33 | 91 | 8.8 | Cerah Berawan |
| Semarang | 12.5 | 24 | 0 | 26-33 | 78 | 14.0 | Berawan |
| Kupang | 10.2 | 18 | 0 | 25-32 | 80 | 10.4 | Berawan |
| Padang | 8.7 | 33 | 0 | 24-28 | 85 | 7.3 | Berawan |
| Palembang | 8.1 | 39 | 0 | 24-31 | 90 | 11.9 | Berawan |
| Mataram | 7.9 | 21 | 0 | 24-31 | 85 | 18.5 | Cerah |
| Pekanbaru | 5.7 | 33 | 0 | 24-31 | 92 | 8.8 | Berawan |
| Medan | 5.5 | 24 | 0 | 24-31 | 90 | 8.1 | Berawan |
| Banda Aceh | 5.3 | 24 | 0 | 24-30 | 87 | 9.4 | Cerah Berawan |
| Manado | 4.2 | 21 | 0 | 24-32 | 87 | 7.6 | Cerah |
| Balikpapan | 3.3 | 18 | 0 | 25-29 | 86 | 11.4 | Cerah |
| Jakarta Pusat | 3.2 | 33 | 0 | 25-31 | 84 | 10.2 | Cerah |
| Bandung | 2.6 | 27 | 0 | 19-28 | 85 | 7.9 | Berawan |
| Denpasar | 2.4 | 12 | 0 | 26-32 | 77 | 27.8 | Berawan |
| Bandar Lampung | 2.3 | 15 | 0 | 24-30 | 81 | 17.2 | Cerah |
| Makassar | 2.3 | 18 | 0 | 26-30 | 83 | 12.6 | Berawan |
| Surabaya | 1.7 | 15 | 0 | 25-36 | 73 | 26.6 | Berawan |
| Ambon | 1.3 | 3 | 0 | 24-34 | 88 | 9.8 | Cerah |
| Jayapura | 1.0 | 18 | 0 | 24-29 | 85 | 12.9 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Cerah | 99 | 30.7 | 18 |
| Berawan | 92 | 28.5 | 15 |
| Cerah Berawan | 86 | 26.6 | 19 |
| Hujan Ringan | 29 | 9.0 | 15 |
| Udara Kabur | 12 | 3.7 | 4 |
| Hujan Sedang | 2 | 0.6 | 2 |
| Petir | 2 | 0.6 | 1 |
| Hujan Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 04 Dec 13:00: suhu 35 C (Berawan)
- **Ambon** 05 Dec 15:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 04 Dec 10:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 05 Dec 13:00: suhu 36 C (Cerah)
- **Ambon** 04 Dec 15:00: suhu 34 C (Hujan Ringan)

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
