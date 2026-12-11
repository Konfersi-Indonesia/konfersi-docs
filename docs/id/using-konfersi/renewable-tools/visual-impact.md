---
title: Visual Impact
description: Metode viewshed ZTV dan metrik visual untuk turbin angin dan panel PV, beserta ambang acuannya.
tags: [renewable, pltb, plts, visual-impact, ztv, zvi, wireframe, photomontage, lvia]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/glint-glare]
status: published
updated: 2026-12-11
---

Visual Impact memetakan dari mana turbin atau array PV terlihat (ZTV, kumulatif, dan malam) dan seberapa menonjol di setiap reseptor; signifikansinya tetap penilaian profesional.

## Ambang

| Standar | Ambang | Peran |
|---|---|---|
| IFC Wind EHS (2015), 1.1.1 | Peta ZVI, wireframe, dan fotomontase dari titik pandang utama; kumulatif | Persyaratan |
| NatureScot v2.2 (2017) | Radius menurut ujung bilah: ≤ 50 m 15 km; 51–70 20; 71–85 25; 86–100 30; 101–130 35; 131–150 40; > 150 m 45 km. Pengamat 2,0 m, kamera 1,5 m. Visual malam > 150 m | Metode |
| MoE Jepang (2013) | Penanda sudut vertikal 0,5° (di bawahnya tanpa gangguan), 1°, 2° | Penyaringan |
| Suplemen angin NSW (2024) | Penanda jarak aman 9°; ≤ 2° tidak dihitung. Magnitudo (sel 1° × 10°): 1–7 sangat rendah, 8–14 rendah, 15–25 sedang, 26–36 tinggi, > 37 sangat tinggi | Penyaringan |
| NSW (2024), Tabel 6–7 | Sensitivitas × magnitudo → dampak | Panduan |
| LITGN-2024-01 | Signifikansi negligible sampai major, dengan justifikasi tertulis | Penilai |
| DREAL Hauts-de-France / Normandie (2024) | Permukiman dalam 10 km: horizon terisi > 120° atau sudut bebas < 160° | Penyaringan |
| Praktik proyek di Indonesia | Penyangga sekitar 500 m ke rumah, 300 m ke desa | Konteks |

Radius kajian angin di Indonesia: yang lebih besar antara NatureScot dan jarak 0,5° (114,6 × tinggi ujung bilah), dibatasi 60 km di darat dan 74 km di lepas pantai (BOEM). PV: 5 km (NSW surya). Dokumen lingkungan menurut Permen LHK 4/2021 (SPPL, UKL-UPL, AMDAL) hanya indikasi.

## Metode

1. Target: ujung bilah, hub, atas nacelle (hub + 2 m, asumsi), atau titik PV setinggi panel.
2. Viewshed: sinar dari setiap target di atas medan; sel terlihat jika ada sampel yang melihatnya (cenderung melebihkan).
3. Lengkung bumi dan refraksi: penurunan d²(1 − k)/2R, k = 0,13, R = 6.371 km (NatureScot: k = 0,075, R = 6.367 km, bentuk 1 − 2k).
4. Metrik reseptor pada 1,5 m: jarak, sudut vertikal atan(H/d), bidang horizontal rotor yang terlihat.
5. Magnitudo NSW: menara dan cakram rotor pada raster 0,05°; sel dihitung jika memuat menara atau sapuan ≥ 25 %. Kejenuhan Prancis pada 0–5 dan 5–10 km.
6. Wireframe: bingkai 53,5° × 18,2° (50 mm, 820 × 260 mm) dan panorama 180°. Montase dari foto yang belum diverifikasi bersifat indikatif, bukan Tipe 3 atau 4 LI TGN 06/19.

**Data masukan:** medan: DEMNAS, Copernicus GLO-30 di luar cakupannya, atau model proyek; tanah terbuka.

## Keterbatasan

- Tanpa vegetasi dan bangunan: keterlihatan dilebihkan. GLO-30 sebagian memuat keduanya.
- Rute memberi porsi yang terlihat, bukan pengalaman berurutan.
- Beberapa nilai adalah praktik atau asumsi, dan diberi tanda.

## Rujukan

- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- World Bank Group (2026). [EHS Guidelines for Solar Power, draf](https://www.ifc.org/content/dam/ifc/doc/2026/2026-consultation-draft-solar-power-ehs-guidelines-en.pdf).
- SNH (2017). [Visual Representation of Wind Farms v2.2](https://tethys.pnnl.gov/sites/default/files/publications/SNH-2017-VisualWindfarms.pdf).
- SNH (2012). [Cumulative Impact of Onshore Wind](https://tethys.pnnl.gov/sites/default/files/publications/SNH-2012-CumulativeOnshoreWind.pdf).
- Landscape Institute (2019). TGN 06/19; [TGN 2/19](https://www.shropshire.gov.uk/media/27460/cd-89-li-tgn-02-19-residential-visual-amenity-assessment.pdf).
- Landscape Institute (2024). [LITGN-2024-01](https://www.landscapeinstitute.org/technical-resource/glvia3-notes-and-clarifications/).
- NSW (2024). [Wind visual technical supplement](https://www.planning.nsw.gov.au/sites/default/files/2024-11/wind-energy-guideline-visual-technical-supplement.pdf).
- NSW (2022). [Solar LCVIA supplement](https://www.planning.nsw.gov.au/sites/default/files/2024-11/large-scale-solar-energy-guideline-visual-technical-supplement.pdf).
- MoE Jepang (2013). [Fasilitas angin di taman nasional](https://www.env.go.jp/press/files/jp/21843.pdf).
- DREAL Hauts-de-France (2024). [Méthodologie saturation v4](https://www.hauts-de-france.developpement-durable.gouv.fr/IMG/pdf/2024-02-14_methodo_saturation_v4.pdf); DREAL Normandie (2024).
- BOEM (2021). [OCS Study 2021-032](https://espis.boem.gov/final%20reports/BOEM_2021-032.pdf).
- FAA (2026). AC 70/7460-1N, bab 13.
- NZILA (2022). [Te Tangi a te Manu](https://nzila.co.nz/media/uploads/2022_09/Te_Tangi_a_te_Manu_Version_01.pdf).
- Permen LHK No. 4 Tahun 2021.
- BIG. [DEMNAS](https://tanahair.indonesia.go.id/demnas/); [Copernicus DEM GLO-30](https://registry.opendata.aws/copernicus-dem/).
