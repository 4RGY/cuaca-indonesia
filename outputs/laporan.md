# Prakiraan Cuaca Indonesia

Analisis 19 kota, 401 slot prakiraan 3 jam (30 Des 2026 sampai 1 Jan 2027). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-30 01:55 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Kupang** 34 C.
- Suhu terendah: **Bandung** 21 C.
- Rentang suhu antar kota: 13.0 C (selisih harian rata-rata 5.7 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 83 | 12.9 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 87 | 18.6 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-29 | 85 | 18.7 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 91 | 8.3 | Berawan |
| Bandung | 0.0 | 0 | 0 | 21-28 | 84 | 10.9 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 24-32 | 87 | 32.5 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 26-31 | 84 | 10.7 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 91 | 11.6 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 26-34 | 82 | 27.8 | Cerah |
| Makassar | 0.0 | 0 | 0 | 25-31 | 84 | 15.5 | Berawan |
| Manado | 0.0 | 0 | 0 | 25-30 | 83 | 10.6 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 25-31 | 86 | 20.4 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 91 | 7.4 | Berawan |
| Padang | 0.0 | 0 | 0 | 25-28 | 86 | 9.7 | Berawan |
| Palembang | 0.0 | 0 | 0 | 25-31 | 91 | 10.2 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-30 | 91 | 10.3 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-32 | 93 | 9.0 | Cerah Berawan |
| Semarang | 0.0 | 0 | 0 | 25-29 | 87 | 12.7 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-30 | 89 | 6.9 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 175 | 43.6 | 18 |
| Cerah Berawan | 89 | 22.2 | 17 |
| Hujan Ringan | 80 | 20.0 | 18 |
| Cerah | 33 | 8.2 | 10 |
| Udara Kabur | 10 | 2.5 | 5 |
| Hujan Petir | 8 | 2.0 | 5 |
| Hujan Sedang | 3 | 0.7 | 2 |
| Petir | 2 | 0.5 | 1 |
| Hujan Lebat | 1 | 0.2 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Denpasar** 30 Dec 13:00: angin 32 km/jam (Berawan)
- **Denpasar** 01 Jan 13:00: angin 30 km/jam (Berawan)
- **Denpasar** 01 Jan 16:00: angin 30 km/jam (Berawan)
- **Kupang** 30 Dec 13:00: suhu 34 C (Cerah)
- **Kupang** 31 Dec 13:00: suhu 34 C (Berawan)
- **Kupang** 01 Jan 13:00: suhu 34 C (Cerah)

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
