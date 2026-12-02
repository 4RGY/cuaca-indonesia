# Prakiraan Cuaca Indonesia

Analisis 19 kota, 361 slot prakiraan 3 jam (3 Des 2026 sampai 5 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-02 16:51 UTC.

## Angka kunci

- Paling basah: **Balikpapan** dengan 17.9 mm dalam 57 jam.
- Paling kering: **Denpasar** dengan 0.1 mm.
- Suhu tertinggi: **Surabaya** 35 C.
- Suhu terendah: **Bandung** 18 C.
- Rentang suhu antar kota: 17.0 C (selisih harian rata-rata 6.6 C).
- Kota tanpa hujan sama sekali: 0 dari 19.

## Ringkasan per kota

| Kota | Hujan 57 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Balikpapan | 17.9 | 45 | 0 | 25-29 | 87 | 12.8 | Berawan |
| Bandung | 17.8 | 15 | 0 | 18-30 | 85 | 10.7 | Berawan |
| Palembang | 14.7 | 42 | 0 | 24-34 | 89 | 11.6 | Berawan |
| Kupang | 10.8 | 24 | 0 | 24-32 | 83 | 22.2 | Cerah |
| Medan | 10.0 | 30 | 0 | 23-31 | 90 | 13.4 | Cerah Berawan |
| Padang | 9.3 | 48 | 0 | 25-28 | 86 | 7.4 | Berawan |
| Ambon | 8.8 | 24 | 0 | 24-30 | 90 | 11.2 | Cerah Berawan |
| Mataram | 8.2 | 24 | 0 | 24-33 | 84 | 27.8 | Cerah |
| Banda Aceh | 7.5 | 27 | 0 | 24-29 | 88 | 14.7 | Berawan |
| Surabaya | 7.4 | 21 | 0 | 25-35 | 75 | 18.5 | Cerah |
| Pontianak | 7.0 | 33 | 0 | 24-32 | 93 | 8.9 | Berawan |
| Manado | 6.2 | 15 | 0 | 24-29 | 88 | 7.2 | Cerah |
| Semarang | 5.6 | 30 | 0 | 26-32 | 81 | 8.9 | Cerah Berawan |
| Bandar Lampung | 3.9 | 30 | 0 | 24-30 | 88 | 14.3 | Cerah Berawan |
| Jayapura | 3.2 | 30 | 0 | 23-28 | 89 | 12.4 | Cerah Berawan |
| Makassar | 2.9 | 33 | 0 | 27-30 | 81 | 9.5 | Berawan |
| Pekanbaru | 2.7 | 12 | 0 | 24-31 | 90 | 9.8 | Cerah Berawan |
| Jakarta Pusat | 2.5 | 24 | 0 | 26-31 | 85 | 9.5 | Berawan |
| Denpasar | 0.1 | 3 | 0 | 26-31 | 77 | 13.8 | Cerah |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 115 | 31.9 | 18 |
| Cerah Berawan | 103 | 28.5 | 19 |
| Cerah | 85 | 23.5 | 16 |
| Hujan Ringan | 43 | 11.9 | 14 |
| Hujan Petir | 7 | 1.9 | 3 |
| Udara Kabur | 5 | 1.4 | 4 |
| Hujan Sedang | 3 | 0.8 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 04 Dec 12:00: suhu 35 C (Cerah Berawan)
- **Surabaya** 03 Dec 12:00: suhu 35 C (Cerah Berawan)
- **Surabaya** 03 Dec 15:00: suhu 35 C (Cerah)
- **Palembang** 04 Dec 15:00: suhu 34 C (Cerah)
- **Palembang** 03 Dec 15:00: suhu 34 C (Cerah Berawan)

## Gambar

![total curah hujan 57 jam per kota](figures/01_curah_hujan_kota.png)

![peta panas curah hujan harian](figures/02_heatmap_harian.png)

![rentang suhu dan suhu terasa](figures/03_rentang_suhu.png)

![profil hujan kota terbasah](figures/04_profil_hujan_terbasah.png)

## Catatan metode

- Setiap slot mewakili 3 jam. `jam_hujan` = jumlah slot dengan curah hujan > 0 dikali 3.
- Suhu terasa memakai apparent temperature Steadman: `AT = Ta + 0.33e - 0.70ws - 4.00`, dengan `e` tekanan uap air dari suhu dan kelembapan.
- Kategori hujan per slot: kering (< 0,1 mm), ringan (< 5 mm), sedang (< 20 mm), lebat (< 50 mm), sangat lebat.
- Prakiraan BMKG adalah keluaran model, bukan observasi. Angka bisa berubah setiap kali pipeline dijalankan.
