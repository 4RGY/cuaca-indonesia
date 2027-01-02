# Prakiraan Cuaca Indonesia

Analisis 19 kota, 397 slot prakiraan 3 jam (2 Jan 2027 sampai 4 Jan 2027). Sumber: API prakiraan cuaca BMKG. Dibuat 2027-01-02 02:01 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Surabaya** 34 C.
- Suhu terendah: **Bandung** 19 C.
- Rentang suhu antar kota: 15.0 C (selisih harian rata-rata 6.7 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 24-33 | 83 | 12.5 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 86 | 16.7 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-30 | 82 | 18.0 | Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 23-30 | 90 | 11.0 | Berawan |
| Bandung | 0.0 | 0 | 0 | 19-31 | 86 | 10.4 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-33 | 86 | 9.4 | Berawan |
| Jakarta Pusat | 0.0 | 0 | 0 | 24-30 | 85 | 9.5 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 91 | 13.0 | Berawan |
| Kupang | 0.0 | 0 | 0 | 25-32 | 84 | 13.9 | Cerah |
| Makassar | 0.0 | 0 | 0 | 25-29 | 83 | 15.5 | Berawan |
| Manado | 0.0 | 0 | 0 | 24-30 | 81 | 13.4 | Berawan |
| Mataram | 0.0 | 0 | 0 | 24-31 | 89 | 18.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 23-33 | 88 | 6.7 | Berawan |
| Padang | 0.0 | 0 | 0 | 26-29 | 82 | 9.1 | Berawan |
| Palembang | 0.0 | 0 | 0 | 24-30 | 90 | 10.5 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-31 | 87 | 11.6 | Hujan Ringan |
| Pontianak | 0.0 | 0 | 0 | 24-33 | 89 | 8.7 | Berawan |
| Semarang | 0.0 | 0 | 0 | 25-30 | 85 | 11.2 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-34 | 88 | 27.8 | Hujan Ringan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 199 | 50.1 | 19 |
| Cerah Berawan | 71 | 17.9 | 18 |
| Hujan Ringan | 67 | 16.9 | 17 |
| Cerah | 40 | 10.1 | 13 |
| Udara Kabur | 12 | 3.0 | 6 |
| Hujan Petir | 5 | 1.3 | 3 |
| Petir | 2 | 0.5 | 1 |
| Hujan Sedang | 1 | 0.3 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 04 Jan 12:00: suhu 34 C (Berawan)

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
