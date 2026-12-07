# Prakiraan Cuaca Indonesia

Analisis 19 kota, 397 slot prakiraan 3 jam (7 Des 2026 sampai 9 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-07 02:40 UTC.

## Angka kunci

- Paling basah: **Bandar Lampung** dengan 17.4 mm dalam 63 jam.
- Paling kering: **Kupang** dengan 0.5 mm.
- Suhu tertinggi: **Semarang** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 6.1 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Bandar Lampung | 17.4 | 39 | 0 | 24-30 | 90 | 11.7 | Berawan |
| Bandung | 17.1 | 33 | 0 | 20-28 | 87 | 9.6 | Berawan |
| Pontianak | 17.0 | 45 | 0 | 24-32 | 91 | 8.5 | Cerah Berawan |
| Manado | 15.3 | 36 | 0 | 25-30 | 88 | 9.1 | Cerah Berawan |
| Jakarta Pusat | 13.5 | 48 | 0 | 26-31 | 85 | 9.4 | Berawan |
| Palembang | 12.9 | 42 | 0 | 25-33 | 88 | 6.4 | Berawan |
| Padang | 12.6 | 51 | 0 | 25-29 | 86 | 9.2 | Berawan |
| Ambon | 12.1 | 21 | 0 | 25-30 | 88 | 10.9 | Cerah |
| Medan | 11.9 | 48 | 0 | 24-30 | 90 | 8.8 | Berawan |
| Semarang | 11.0 | 39 | 0 | 26-34 | 85 | 18.5 | Berawan |
| Pekanbaru | 10.8 | 18 | 0 | 25-31 | 87 | 5.2 | Berawan |
| Mataram | 9.4 | 39 | 0 | 25-33 | 86 | 27.8 | Cerah |
| Banda Aceh | 8.4 | 51 | 0 | 25-30 | 87 | 10.9 | Berawan |
| Makassar | 5.1 | 36 | 0 | 27-30 | 84 | 8.1 | Cerah |
| Balikpapan | 5.0 | 48 | 0 | 25-29 | 86 | 16.3 | Cerah |
| Denpasar | 4.4 | 33 | 0 | 26-33 | 81 | 29.3 | Cerah |
| Surabaya | 4.1 | 48 | 0 | 26-33 | 83 | 27.8 | Berawan |
| Jayapura | 3.8 | 42 | 0 | 23-28 | 88 | 13.5 | Cerah Berawan |
| Kupang | 0.5 | 12 | 0 | 27-34 | 77 | 11.2 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 134 | 33.8 | 19 |
| Cerah Berawan | 93 | 23.4 | 18 |
| Cerah | 81 | 20.4 | 15 |
| Hujan Ringan | 64 | 16.1 | 13 |
| Udara Kabur | 11 | 2.8 | 6 |
| Petir | 7 | 1.8 | 4 |
| Kabut/Asap | 3 | 0.8 | 1 |
| Hujan Petir | 2 | 0.5 | 2 |
| Hujan Sedang | 2 | 0.5 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Semarang** 09 Dec 10:00: suhu 34 C (Cerah Berawan)
- **Kupang** 09 Dec 11:00: suhu 34 C (Cerah)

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
