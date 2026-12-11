---
title: Kebisingan turbin
description: Metode ISO 9613-2 untuk tingkat bunyi turbin angin, beserta kriteria IFC, Indonesia, dan internasional.
tags: [renewable, pltb, wind, noise, iso-9613-2, ifc, kepmenlh-48-1996, la90, compliance]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/visual-impact]
status: published
updated: 2026-12-11
---

Kebisingan turbin (Turbine Noise) memprediksi tingkat bunyi turbin yang tetap dan terburuk di setiap reseptor dan sebagai peta kontur, lalu membandingkannya dengan metrik setiap kriteria.

## Ambang

| Standar | Ambang | Peran |
|---|---|---|
| IFC Wind EHS (2015), 1.1.2 | 35 dB LA90 dalam 2 km; di atasnya perlu kajian rinci | Penyaringan |
| IFC General EHS (2007), Tabel 1.7.1 | LAeq,1 jam: permukiman 55 siang / 45 malam dB(A); industri 70 / 70 | Batas |
| IFC General EHS (2007), 1.7 | ≤ 3 dB di atas latar hasil ukur | Batas, jika ada data latar |
| KepMenLH 48/1996 (LSM, toleransi +3 dB(A)) | Perumahan, sekolah, rumah sakit, tempat ibadah 55; fasilitas umum 60; ruang terbuka hijau 50; perkantoran dan perdagangan 65; perdagangan dan jasa 70; industri 70 | Batas |
| Klausul PPA PLN (ESIA ladang angin yang dipublikasikan) | 50 dB(A) malam di permukiman; periksa PPA proyek sendiri | Batas, jika berlaku |
| WHO (2018) | 45 dB Lden (bersyarat) | Konteks |
| UK DESNZ (2026) | 43 dB LA90 malam | Konteks |

Konversi: LA90 = LAeq − 2 dB; LSM = LAeq + 2,4 dB (dengan tambahan malam +5 dB; salinan KepMenLH berbeda, ini pembacaan yang konservatif); Lden = LAeq + 6,4 dB.

## Metode

1. Sumber: LwA pada kecepatan angin paling bising (IEC 61400-11), pita oktaf 63 Hz–8 kHz; spektrum generik LAI jika tidak ada; 106 dB(A) jika tanpa data (diberi tanda).
2. Tambah ketidakpastian 2 dB (IOA; 0 untuk nilai bergaransi, hingga 5) dan penalti tonal hingga 5 dB.
3. ISO 9613-2 pita oktaf: Lp = Lw − Adiv − Aatm − Agr, Adiv = 20 lg d + 11.
4. Udara 10 °C / 70 % RH; G = 0,5; penerima 4 m; hilir angin untuk setiap jalur. Suku tanah ISO 9613-2:2024: perubahan < 0,1 dB.
5. Medan IOA: +3 dB untuk tanah cekung; −2 dB jika medan menutup ujung bilah.

**Data masukan:** medan: DEMNAS, Copernicus GLO-30 di luar cakupannya.

## Keterbatasan

- Satu tingkat per reseptor; tanpa kurva per kecepatan angin atau kurva latar.
- Tanpa frekuensi rendah, infrasonik, atau modulasi amplitudo.
- ISO 9613-2: ±3 dB hingga 1 km; tanpa akurasi resmi di luar itu atau untuk sumber setinggi hub. Validasi ladang angin: sekitar 1 dB di tanah datar dengan G = 0,5.
- Satu faktor tanah untuk seluruh area.

## Rujukan

- ISO 9613-2:1996; [ISO 9613-2:2024](https://www.iso.org/standard/78768.html).
- Odeh, Khayyat, Kocsis (2025). [Key updates in ISO 9613-2:2024](https://dael.euracoustics.org/confs/fa2025/data/articles/000511.pdf).
- IOA (2013). Good Practice Guide to ETSU-R-97; [pernyataan IOA, Des 2024](https://www.ioa.org.uk/sites/default/files/IOA%20Statement%20-%20Wind%20Farm%20Noise%20Assessment%20Dec%202024.pdf).
- IFC/WBG (2007). [General EHS Guidelines](https://www.ifc.org/content/dam/ifc/doc/2023/ifc-general-ehs-guidelines.pdf).
- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- [KepMenLH No. 48/1996](https://id.wikisource.org/wiki/Keputusan_Menteri_Negara_Lingkungan_Hidup_Republik_Indonesia_Nomor_48_Tahun_1996).
- WHO Europe (2018). [Environmental Noise Guidelines](https://www.who.int/publications/i/item/9789289053563).
- DESNZ (2026). [Assessment and Rating of Wind Turbine Noise](https://assets.publishing.service.gov.uk/media/6a32b670e590e5e061c9a16b/wind-turbine-noise-guidance.pdf).
- IEC 61400-11.
- Evans dan Cooper (2012). *Acoustics Australia* 40(1).
