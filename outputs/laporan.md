# Prakiraan Cuaca Indonesia

Analisis 19 kota, 400 slot prakiraan 3 jam (24 Des 2026 sampai 26 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-24 01:34 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Pontianak** 34 C.
- Suhu terendah: **Bandung** 21 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 6.2 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-30 | 87 | 10.3 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 24-30 | 86 | 14.7 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 24-31 | 84 | 18.3 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-29 | 93 | 8.4 | Udara Kabur |
| Bandung | 0.0 | 0 | 0 | 21-30 | 91 | 9.7 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-31 | 81 | 14.1 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 25-30 | 88 | 13.7 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-28 | 91 | 14.1 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-32 | 86 | 31.4 | Hujan Ringan |
| Makassar | 0.0 | 0 | 0 | 26-30 | 84 | 15.8 | Hujan Ringan |
| Manado | 0.0 | 0 | 0 | 24-32 | 85 | 12.0 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 24-31 | 83 | 27.8 | Cerah Berawan |
| Medan | 0.0 | 0 | 0 | 23-30 | 87 | 10.0 | Cerah Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 87 | 8.2 | Hujan Ringan |
| Palembang | 0.0 | 0 | 0 | 24-31 | 90 | 13.5 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-31 | 90 | 9.7 | Berawan |
| Pontianak | 0.0 | 0 | 0 | 24-34 | 91 | 12.4 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-29 | 87 | 18.2 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-32 | 86 | 11.4 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 159 | 39.8 | 19 |
| Hujan Ringan | 96 | 24.0 | 17 |
| Cerah Berawan | 86 | 21.5 | 15 |
| Cerah | 27 | 6.8 | 8 |
| Udara Kabur | 25 | 6.2 | 8 |
| Hujan Petir | 2 | 0.5 | 2 |
| Hujan Sedang | 2 | 0.5 | 2 |
| Petir | 2 | 0.5 | 2 |
| Kabut/Asap | 1 | 0.2 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Kupang** 24 Dec 10:00: angin 31 km/jam (Hujan Ringan)
- **Pontianak** 24 Dec 12:00: suhu 34 C (Hujan Ringan)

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
