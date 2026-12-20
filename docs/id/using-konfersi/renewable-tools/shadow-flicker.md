---
title: Shadow Flicker
description: Metode kedipan bayangan turbin angin untuk kondisi terburuk dan realistis, beserta batas acuannya.
tags: [renewable, pltb, wind, shadow-flicker, ifc, lai, era5, compliance]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/visual-impact, using-konfersi/renewable-tools/turbine-noise]
status: published
updated: 2026-12-20
---

Shadow Flicker menghitung berapa jam setahun dan menit sehari bayangan rotor sampai ke setiap rumah, untuk kondisi terburuk (matahari selalu bersinar, rotor selalu berputar dan menghadap matahari) dan kondisi realistis.

## Ambang

| Standar | Ambang | Peran |
|---|---|---|
| IFC Wind EHS (2015), par. 39, ck. 57 | Kondisi terburuk ≤ 30 jam/tahun dan ≤ 30 menit pada hari terburuk; matahari < 3° diabaikan | Batas |
| LAI WKA-Schattenwurfhinweise (2020) | Realistis 8 jam/tahun: setelan sistem penghenti, bukan batas | Konteks |
| Belanda, Bal pasal 4.430i | Realistis: ≤ 17 hari/tahun dengan > 20 menit (sekitar 6 jam/tahun), dalam 12 kali diameter rotor. Aturan sementara untuk taman angin yang sudah ada | Batas, jika berlaku |
| Denmark, VEJ 9317/2022 | Realistis ≤ 10 jam/tahun, sampai sekitar 2.000 m. Pedoman, bukan hukum | Batas, jika berlaku |
| Irlandia, DoEHLG (2006), 5.12 | Kondisi terburuk ≤ 30 jam/tahun atau 30 menit/hari, dalam 500 m. Draf 2019 (nol kedipan) belum berlaku | Batas, jika berlaku |

Jika standar tidak mengatur suatu nilai, dipakai nilai IFC/LAI. Di luar cakupan: melewati jarak hitung standar. Tidak dapat ditentukan: aturan membutuhkan angka yang tidak diberikan perhitungan.

## Metode

1. Posisi matahari setiap menit sepanjang satu tahun kalender; matahari < 3° diabaikan.
2. Rotor sebagai cakram yang menghadap matahari (LAI); bayangan jika garis matahari-rotor mencapai reseptor, sampai jarak hitung standar yang dipilih (lihat di bawah).
3. Garis pandang medan antara matahari, rotor, dan reseptor.
4. Beberapa turbin pada menit yang sama dihitung sekali; total per hari kalender lokal dan per tahun, serta peta pada grid yang Anda pilih (lihat di bawah).
5. Bobot realistis per bulan: penyinaran (radiasi langsung ERA5 dibanding langit cerah, Ineichen-Perez; WMO > 120 W/m²; matahari > 5°); operasi (Weibull angin 100 m, eksponen geser 0,143); orientasi rotor (wind rose 8 sektor); ketersediaan dan curtailment.

**Jarak hitung** menurut standar:

| Standar | Jarak |
|---|---|
| IFC, LAI, Denmark | Jarak saat satu bilah menutupi 20% piringan matahari; butuh lebar bilah setiap turbin (sekitar 2,1 km untuk bilah 3 m) |
| Belanda | 12 kali diameter rotor |
| Irlandia | 10 kali diameter rotor |

Reseptor di luar jarak itu ditandai "di luar jarak hitung", bukan nol.

**Grid peta:** bawaan 50 m, atau 10, 15, 25, 100, atau 200 m. Grid yang lebih rapat butuh waktu lebih lama: grid 10 m punya sekitar 25 kali sel grid 50 m. Sebelum run, kotak run menunjukkan ukuran grid, kelas ukuran yang sesuai, dan perkiraan lama run; selama run berjalan, sisa waktunya. **Pratinjau** memakai grid kasar untuk tinjauan cepat dan tidak punya laporan. [Kelas ukuran run](getting-started.md#1-buat-proyek) proyek membatasi jumlah sel grid: grid yang lebih besar butuh kelas Besar atau kajian khusus.

**Data masukan:** medan: DEMNAS, Copernicus GLO-30 di luar cakupannya; iklim: reanalisis ERA5, rata-rata bulanan 30 tahun, sel 0,25° terdekat.

## Keterbatasan

- Penghalang tidak diperhitungkan; reseptor melihat ke segala arah.
- Satu data iklim untuk seluruh ladang angin.
- Hari dihitung per hari kalender lokal zona waktu tapak.
- Tidak menggantikan pengukuran setelah turbin beroperasi.

## Rujukan

- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- LAI (2020). [WKA-Schattenwurfhinweise](https://www.lai-immissionsschutz.de/documents/wka_schattenwurfhinweise_stand_23_1588595757.01.pdf).
- Belanda (2021). [Bal pasal 4.430i](https://wetten.overheid.nl/jci1.3:c:BWBR0041330&hoofdstuk=4&paragraaf=4.30b&artikel=4.430i).
- Denmark (2022). [VEJ nr. 9317](https://www.retsinformation.dk/eli/retsinfo/2022/9317).
- DoEHLG Irlandia (2006). [Wind Energy Development Guidelines](https://assets.gov.ie/static/documents/wind-energy-development-guidelines-2006.pdf).
- DECC (2011). [UK Shadow Flicker Evidence Base](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/48052/1416-update-uk-shadow-flicker-evidence-base.pdf).
- EMD (2024). [windPRO 4.1 manual, bab 6](https://help.emd.dk/knowledgebase/content/windPRO4.1/c6-UK_windPRO4.1-Environment.pdf).
- WMO-No. 8, Vol. I, bab 8.
- Ineichen dan Perez (2002). *Solar Energy* 73(3).
- Hersbach dkk. (2023). ERA5 hourly data on single levels. C3S. DOI 10.24381/cds.adbb2d47.
