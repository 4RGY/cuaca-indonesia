# Prakiraan Cuaca Indonesia

Analisis 19 kota, 397 slot prakiraan 3 jam (6 Des 2026 sampai 8 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-06 02:26 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 33.0 mm dalam 63 jam.
- Paling kering: **Denpasar** dengan 3.1 mm.
- Suhu tertinggi: **Surabaya** 34 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 15.0 C (selisih harian rata-rata 7.5 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 33.0 | 36 | 0 | 19-29 | 83 | 33.6 | Berawan |
| Medan | 19.4 | 48 | 0 | 23-31 | 88 | 9.1 | Berawan |
| Manado | 19.0 | 33 | 0 | 24-31 | 88 | 8.2 | Cerah Berawan |
| Bandar Lampung | 13.9 | 42 | 0 | 24-32 | 86 | 11.7 | Berawan |
| Jakarta Pusat | 13.3 | 57 | 0 | 26-33 | 81 | 11.7 | Hujan Ringan |
| Ambon | 13.2 | 24 | 0 | 24-33 | 88 | 11.3 | Hujan Ringan |
| Pontianak | 13.0 | 45 | 0 | 24-32 | 90 | 9.6 | Berawan |
| Surabaya | 12.7 | 51 | 0 | 25-34 | 85 | 27.8 | Berawan |
| Mataram | 11.9 | 42 | 0 | 23-31 | 87 | 27.8 | Berawan |
| Semarang | 10.7 | 36 | 0 | 26-34 | 83 | 13.4 | Cerah Berawan |
| Palembang | 9.7 | 45 | 0 | 24-34 | 86 | 10.1 | Berawan |
| Pekanbaru | 8.5 | 27 | 0 | 24-31 | 88 | 8.1 | Berawan |
| Padang | 7.1 | 54 | 0 | 24-29 | 85 | 8.3 | Berawan |
| Balikpapan | 5.6 | 39 | 0 | 25-30 | 85 | 13.2 | Berawan |
| Banda Aceh | 4.7 | 42 | 0 | 25-30 | 87 | 8.4 | Berawan |
| Makassar | 4.6 | 18 | 0 | 26-34 | 83 | 8.6 | Berawan |
| Jayapura | 3.6 | 36 | 0 | 23-28 | 87 | 13.8 | Cerah Berawan |
| Kupang | 3.1 | 24 | 0 | 26-34 | 79 | 27.8 | Berawan |
| Denpasar | 3.1 | 30 | 0 | 25-32 | 83 | 11.5 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 142 | 35.8 | 18 |
| Cerah Berawan | 88 | 22.2 | 17 |
| Cerah | 72 | 18.1 | 18 |
| Hujan Ringan | 68 | 17.1 | 16 |
| Udara Kabur | 21 | 5.3 | 9 |
| Hujan Sedang | 3 | 0.8 | 2 |
| Hujan Petir | 1 | 0.3 | 1 |
| Kabut/Asap | 1 | 0.3 | 1 |
| Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Bandung** 06 Dec 16:00: angin 34 km/jam (Cerah)
- **Semarang** 08 Dec 10:00: suhu 34 C (Cerah Berawan)
- **Surabaya** 06 Dec 10:00: suhu 34 C (Cerah)
- **Makassar** 08 Dec 13:00: suhu 34 C (Cerah)
- **Kupang** 08 Dec 11:00: suhu 34 C (Cerah)
- **Kupang** 08 Dec 14:00: suhu 34 C (Berawan)
- **Palembang** 06 Dec 13:00: suhu 34 C (Cerah Berawan)
- **Makassar** 07 Dec 13:00: suhu 34 C (Cerah)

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
