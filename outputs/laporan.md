# Prakiraan Cuaca Indonesia

Analisis 19 kota, 401 slot prakiraan 3 jam (28 Des 2026 sampai 30 Des 2026). Sumber: API prakiraan cuaca BMKG. Dibuat 2026-12-28 01:19 UTC.

## Angka kunci

- Paling basah: **Ambon** dengan 0.0 mm dalam 63 jam.
- Paling kering: **Surabaya** dengan 0.0 mm.
- Suhu tertinggi: **Pontianak** 34 C.
- Suhu terendah: **Bandung** 20 C.
- Rentang suhu antar kota: 14.0 C (selisih harian rata-rata 5.8 C).
- Kota tanpa hujan sama sekali: 19 dari 19.

## Ringkasan per kota

| Kota | Hujan 63 jam (mm) | Jam hujan | Slot lebat | Suhu (C) | RH (%) | Angin maks (km/jam) | Kondisi dominan |
|---|---|---|---|---|---|---|---|
| Ambon | 0.0 | 0 | 0 | 25-31 | 87 | 7.2 | Berawan |
| Balikpapan | 0.0 | 0 | 0 | 25-30 | 87 | 19.4 | Berawan |
| Banda Aceh | 0.0 | 0 | 0 | 25-30 | 84 | 19.4 | Cerah Berawan |
| Bandar Lampung | 0.0 | 0 | 0 | 24-30 | 91 | 8.8 | Berawan |
| Bandung | 0.0 | 0 | 0 | 20-28 | 78 | 14.0 | Berawan |
| Denpasar | 0.0 | 0 | 0 | 26-33 | 86 | 34.0 | Hujan Ringan |
| Jakarta Pusat | 0.0 | 0 | 0 | 26-31 | 80 | 15.3 | Berawan |
| Jayapura | 0.0 | 0 | 0 | 24-27 | 89 | 12.4 | Cerah Berawan |
| Kupang | 0.0 | 0 | 0 | 25-30 | 85 | 13.1 | Cerah |
| Makassar | 0.0 | 0 | 0 | 26-29 | 83 | 13.2 | Berawan |
| Manado | 0.0 | 0 | 0 | 24-32 | 85 | 7.9 | Cerah Berawan |
| Mataram | 0.0 | 0 | 0 | 25-30 | 87 | 10.5 | Berawan |
| Medan | 0.0 | 0 | 0 | 24-30 | 89 | 7.1 | Berawan |
| Padang | 0.0 | 0 | 0 | 26-28 | 85 | 9.2 | Cerah |
| Palembang | 0.0 | 0 | 0 | 24-33 | 90 | 13.4 | Berawan |
| Pekanbaru | 0.0 | 0 | 0 | 24-29 | 91 | 13.3 | Berawan |
| Pontianak | 0.0 | 0 | 0 | 25-34 | 92 | 10.4 | Berawan |
| Semarang | 0.0 | 0 | 0 | 26-30 | 86 | 8.5 | Berawan |
| Surabaya | 0.0 | 0 | 0 | 24-34 | 89 | 35.3 | Berawan |

## Kondisi yang diprediksi

| Kondisi | Slot | Porsi (%) | Jumlah kota |
|---|---|---|---|
| Berawan | 181 | 45.1 | 17 |
| Cerah Berawan | 97 | 24.2 | 16 |
| Hujan Ringan | 59 | 14.7 | 17 |
| Cerah | 36 | 9.0 | 9 |
| Udara Kabur | 12 | 3.0 | 5 |
| Hujan Petir | 7 | 1.7 | 3 |
| Hujan Sedang | 5 | 1.2 | 4 |
| Petir | 3 | 0.7 | 3 |
| Hujan Lebat | 1 | 0.2 | 1 |

## Peringatan dini

Slot yang melewati ambang hujan lebat (>= 20 mm/3 jam), angin kencang (>= 30 km/jam), atau suhu ekstrem (>= 34 C):

- **Surabaya** 30 Dec 12:00: angin 35 km/jam, suhu 34 C (Berawan)
- **Surabaya** 30 Dec 15:00: angin 35 km/jam (Hujan Ringan)
- **Denpasar** 29 Dec 13:00: angin 34 km/jam (Hujan Sedang)
- **Surabaya** 29 Dec 15:00: angin 34 km/jam (Hujan Ringan)
- **Surabaya** 28 Dec 15:00: angin 31 km/jam (Hujan Sedang)
- **Denpasar** 28 Dec 13:00: angin 31 km/jam (Berawan)
- **Surabaya** 29 Dec 12:00: suhu 34 C (Berawan)
- **Pontianak** 28 Dec 12:00: suhu 34 C (Berawan)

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
