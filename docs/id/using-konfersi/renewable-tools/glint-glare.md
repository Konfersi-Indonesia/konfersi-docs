---
title: Glint & Glare
description: Metode SGHAT untuk pantulan modul PV ke rumah, jalan, dan aviasi, beserta kriterianya.
tags: [renewable, plts, solar, glint, glare, sghat, ocular-hazard, aviation, kkop]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/visual-impact]
status: published
updated: 2026-12-11
---

Glint & Glare mencari kapan modul PV memantulkan sinar matahari ke rumah, jalan, rel, menara ATC, dan jalur pendaratan, berapa lama, dan seberapa berbahaya bagi mata.

Kelas bahaya okular (Sandia): **hijau** potensi after-image rendah; **kuning** berpotensi after-image; **merah** berpotensi luka bakar retina.

## Ambang

Belum ada peraturan Indonesia yang menetapkan metode atau ambang silau. Semua kriteria berperan sebagai penyaringan.

| Standar | Ambang | Peran |
|---|---|---|
| Pager Power, edisi ke-4 (2022), rumah | Rendah: ≤ 3 bulan/tahun (91 hari) dan ≤ 60 menit/hari, atau panel > 1 km. Tinggi: keduanya terlampaui tanpa faktor peringan. Selebihnya kajian ahli | Penyaringan |
| NSW Large-Scale Solar Energy Guideline, rumah | Silau kuning: tinggi > 30 menit/hari atau 30 jam/tahun; sedang > 10 menit/hari atau 10 jam/tahun | Penyaringan |
| Pager Power (2022), jalan | Jalan lokal rendah. Regional ke atas: silau dalam ±50° dari arah gerak perlu kajian ahli | Penyaringan |
| Rogers dkk. (2015), jalan | Silau kuning dalam ±25° dari arah gerak: tinggi | Penyaringan |
| FAA Interim Policy (2013), menara ATC | Tanpa silau | Penyaringan |
| FAA Interim Policy (2013), jalur pendaratan | Tanpa silau kuning atau merah; 2 mil dari 50 kaki di atas threshold, glide path 3° | Penyaringan |
| UU 1/2009 Ps. 206, 210; CASR 139.043 (PM 95/2021) | Di dalam KKOP: kajian silau dan izin otoritas bandara | Penyaringan |
| UK CAA CAST (2023) | ≤ 5 km dari aerodrome: kajian aviasi; 5–10 km: konsultasi; lebih jauh: umumnya tidak perlu | Penyaringan |

Kebijakan FAA 2021 menggantikan versi 2013 dan hanya mencakup PLTS di dalam bandara (kabin menara). Kriteria 2013 tetap menjadi acuan numerik aviasi yang umum.

## Metode

Persamaan SGHAT (Ho dkk. 2011; SAND2014-18360):

1. Posisi matahari setiap menit sepanjang tahun, hanya siang hari.
2. Normal panel dari tilt/azimut tetap, tracker satu sumbu (backtracking), atau tracker dua sumbu.
3. Kerucut pantulan dengan beam spread menurut permukaan (kaca halus berlapis antipantul: 110 mrad); reflektansi menurut sudut datang.
4. Bahaya okular dari E_r = (ρ·DNI/β²)·(d_p²·τ/f²) dan sudut sumber; pupil 2 mm, f 17 mm, τ 0,5, matahari 9,3 mrad. Luminansi < 5.000 cd/m² tidak dihitung.
5. Bidang pandang ±50° dari arah gerak. Tinggi mata: mobil 1,1 m, truk/bus 2,4 m (Austroads), sepeda motor 1,4 m (asumsi). Jalur pendaratan disampel tiap ¼ mil.
6. Garis pandang di atas medan dan penghalang, dengan lengkung bumi dan refraksi (tidak ada di SGHAT). Opsional: abaikan silau dalam 10° dari matahari (LAI).

Hasil utama: langit cerah setiap hari. Durasi ekspektasi: setiap menit diberi bobot radiasi langsung ERA5 dibanding langit cerah (penyinaran WMO: > 120 W/m²); hanya pendukung.

**Data masukan:** medan: DEMNAS, Copernicus GLO-30 di luar cakupannya, atau model proyek; iklim: reanalisis ERA5, rata-rata per jam sepuluh tahun.

## Keterbatasan

- Kondisi terburuk langit cerah; grid ERA5 sekitar 28 km.
- Permukaan generik SGHAT; celah modul, rangka, dan penuaan lapisan tidak dimodelkan.
- Outline KKOP dua dimensi, tanpa ketinggian permukaan.
- Untuk pengajuan ke otoritas bandara, cek silang dengan perangkat berbasis SGHAT.

## Rujukan

- Ho, Sims, Yellowhair, Bush. SGHAT Technical Reference Manual, SAND2014-18360. Sandia.
- Ho, Ghanbari, Diver (2011). *J. Solar Energy Eng.* 133(3).
- Yellowhair dan Ho (2015). [ASME PowerEnergy2015-49481](https://www.sandia.gov/app/uploads/sites/167/2025/09/ASME_PE2015_PV_Roughness_Sandia_49481.pdf).
- FAA (2013). [Interim Policy, 78 FR 63276](https://www.govinfo.gov/content/pkg/FR-2013-10-23/html/2013-24729.htm).
- FAA (2021). [Policy, 86 FR 25801](https://www.govinfo.gov/content/pkg/FR-2021-05-11/html/2021-09862.htm).
- UK CAA CAST (2023). [Solar photovoltaic developments](https://www.caa.co.uk/media/hlsmmmoi/cast-renewable-energy-developments-solar-july-2023.pdf).
- Pager Power (2022). Solar PV Glint and Glare Guidance, edisi ke-4.
- NSW DPE. Large-Scale Solar Energy Guideline.
- Rogers dkk. (2015). Evaluation of Glare as a Hazard for General Aviation Pilots on Final Approach. FAA.
- LAI (2015). [Lichtimmissionen, Anhang 2](https://umwelt.niedersachsen.de/download/91553).
- World Bank Group (2026). [EHS Guidelines for Solar Power, draf](https://www.ifc.org/content/dam/ifc/doc/2026/2026-consultation-draft-solar-power-ehs-guidelines-en.pdf).
- UU No. 1 Tahun 2009 tentang Penerbangan; PM 95 Tahun 2021 (CASR Part 139).
- Austroads (2021). Guide to Road Design Part 3.
- WMO-No. 8, Vol. I, bab 8.
- Hersbach dkk. (2023). ERA5 hourly data on single levels. C3S. DOI 10.24381/cds.adbb2d47.
