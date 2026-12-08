# Prakiraan Cuaca Indonesia

Analisis 19 kota, 371 slot prakiraan 3 jam (8 Des 2026 sampai 10 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-08 07:09 UTC.

## Angka kunci

- Paling basah: **Bandung** dengan 26.1 mm dalam 60 jam.
- Paling kering: **Jayapura** dengan 3.6 mm.
- Suhu tertinggi: **Surabaya** 36 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 16.0 C (selisih harian rata-rata 6.4 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 60 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandung | 26.1 | 33 | 0 | 20-28 | 89 | 10.3 | Berawan |
| Medan | 15.3 | 33 | 0 | 23-31 | 89 | 7.6 | Berawan |
| Pekanbaru | 12.8 | 24 | 0 | 25-31 | 91 | 7.0 | Berawan |
| Jakarta Pusat | 11.9 | 45 | 0 | 25-30 | 88 | 7.6 | Berawan |
| Ambon | 11.6 | 24 | 0 | 25-31 | 88 | 11.7 | Cerah |
| Denpasar | 11.5 | 33 | 0 | 26-34 | 84 | 20.3 | Cerah |
| Pontianak | 9.9 | 39 | 0 | 24-32 | 93 | 7.5 | Berawan |
| Semarang | 9.8 | 39 | 0 | 25-32 | 83 | 11.7 | Berawan |
| Makassar | 9.7 | 33 | 0 | 26-31 | 84 | 9.6 | Berawan |
| Banda Aceh | 8.2 | 33 | 0 | 25-30 | 86 | 15.3 | Berawan |
| Palembang | 7.1 | 30 | 0 | 25-30 | 90 | 6.1 | Berawan |
| Padang | 6.6 | 27 | 0 | 25-28 | 86 | 6.1 | Berawan |
| Balikpapan | 6.5 | 54 | 0 | 25-29 | 86 | 16.0 | Berawan |
| Bandar Lampung | 6.4 | 33 | 0 | 23-31 | 90 | 8.4 | Berawan |
| Mataram | 6.2 | 33 | 0 | 25-31 | 87 | 11.9 | Cerah |
| Manado | 5.5 | 48 | 0 | 25-30 | 87 | 8.1 | Cerah Berawan |
| Surabaya | 5.2 | 45 | 0 | 24-36 | 83 | 27.8 | Berawan |
| Kupang | 4.7 | 24 | 0 | 25-33 | 78 | 10.9 | Cerah |
| Jayapura | 3.6 | 45 | 0 | 24-28 | 89 | 11.0 | Cerah Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 159 | 42.9 | 18 |
| Cerah | 72 | 19.4 | 13 |
| Cerah Berawan | 59 | 15.9 | 18 |
| Hujan Ringan | 59 | 15.9 | 18 |
| Udara Kabur | 16 | 4.3 | 7 |
| Hujan Petir | 3 | 0.8 | 2 |
| Hujan Sedang | 1 | 0.3 | 1 |
| Kabut/Asap | 1 | 0.3 | 1 |
| Petir | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 09 Dec 11:00: suhu 36 C (Cerah Berawan)
- **Surabaya** 10 Dec 11:00: suhu 36 C (Cerah Berawan)
- **Denpasar** 09 Dec 13:00: suhu 34 C (Cerah)
- **Surabaya** 08 Dec 14:00: suhu 34 C (Berawan)

## Gambar

![total curah hujan 60 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
