# Prakiraan Cuaca Indonesia

Analisis 19 kota, 340 slot prakiraan 3 jam (12 Des 2026 sampai 14 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-12 11:14 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 26.3 mm dalam 54 jam.
- Paling kering: **Jayapura** dengan 1.5 mm.
- Suhu tertinggi: **Surabaya** 35 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 16.0 C (selisih harian rata-rata 6.1 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 54 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 26.3 | 42 | 0 | 19-27 | 91 | 6.4 | Hujan Ringan |
| Ambon | 17.5 | 30 | 0 | 25-30 | 87 | 12.5 | Cerah |
| Bandar Lampung | 12.8 | 42 | 0 | 24-30 | 92 | 7.4 | Hujan Ringan |
| Surabaya | 12.5 | 42 | 0 | 25-35 | 89 | 27.8 | Hujan Ringan |
| Jakarta Pusat | 11.7 | 48 | 0 | 25-30 | 86 | 8.8 | Berawan |
| Semarang | 10.9 | 39 | 0 | 26-32 | 85 | 18.8 | Berawan |
| Pekanbaru | 9.7 | 42 | 0 | 24-30 | 91 | 7.8 | Berawan |
| Padang | 8.5 | 45 | 0 | 25-28 | 85 | 7.6 | Berawan |
| Makassar | 8.1 | 30 | 0 | 26-31 | 84 | 16.7 | Cerah Berawan |
| Palembang | 6.5 | 48 | 0 | 24-32 | 90 | 8.3 | Berawan |
| Pontianak | 6.5 | 30 | 0 | 24-32 | 92 | 6.5 | Berawan |
| Mataram | 6.4 | 42 | 0 | 24-30 | 88 | 11.9 | Berawan |
| Kupang | 5.8 | 24 | 0 | 25-35 | 86 | 22.2 | Cerah |
| Balikpapan | 5.7 | 51 | 0 | 25-30 | 85 | 18.6 | Berawan |
| Denpasar | 5.4 | 6 | 0 | 26-31 | 86 | 25.4 | Berawan |
| Medan | 5.4 | 42 | 0 | 24-31 | 91 | 5.5 | Berawan |
| Banda Aceh | 4.0 | 36 | 0 | 25-29 | 88 | 12.7 | Berawan |
| Manado | 3.5 | 27 | 0 | 25-30 | 84 | 9.6 | Cerah |
| Jayapura | 1.5 | 9 | 0 | 24-28 | 89 | 12.8 | Cerah Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 142 | 41.8 | 17 |
| Cerah Berawan | 73 | 21.5 | 19 |
| Cerah | 52 | 15.3 | 16 |
| Hujan Ringan | 47 | 13.8 | 15 |
| Udara Kabur | 16 | 4.7 | 5 |
| Hujan Petir | 5 | 1.5 | 4 |
| Petir | 3 | 0.9 | 2 |
| Hujan Sedang | 2 | 0.6 | 2 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 14 Dec 10:00: suhu 35 C (Hujan Ringan)
- **Kupang** 14 Dec 11:00: suhu 35 C (Petir)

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
