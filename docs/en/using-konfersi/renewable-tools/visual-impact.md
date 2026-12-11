---
title: Visual Impact
description: The ZTV viewshed method and visual metrics for wind turbines and PV arrays, with the reference thresholds.
tags: [renewable, pltb, plts, visual-impact, ztv, zvi, wireframe, photomontage, lvia]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/glint-glare]
status: published
updated: 2026-12-11
---

Visual Impact maps where turbines or PV arrays are visible from (ZTV, cumulative and night) and how prominent they are at each receptor; significance stays a professional judgement.

## Thresholds

| Standard | Threshold | Role |
|---|---|---|
| IFC Wind EHS (2015), 1.1.1 | ZVI maps, wireframes and photomontages from key viewpoints; cumulative | Requirement |
| NatureScot v2.2 (2017) | Radius by tip: ≤ 50 m 15 km; 51–70 20; 71–85 25; 86–100 30; 101–130 35; 131–150 40; > 150 m 45 km. Viewer 2.0 m, camera 1.5 m. Night visuals > 150 m | Method |
| Japan MoE (2013) | Vertical angle flags 0.5° (no impairment below), 1°, 2° | Screening |
| NSW wind supplement (2024) | 9° setback flag; ≤ 2° not counted. Magnitude (1° × 10° cells): 1–7 very low, 8–14 low, 15–25 moderate, 26–36 high, > 37 very high | Screening |
| NSW (2024), Tables 6–7 | Sensitivity × magnitude → impact | Guidance |
| LITGN-2024-01 | Significance negligible to major, with written justification | Assessor |
| DREAL Hauts-de-France / Normandie (2024) | Settlements within 10 km: horizon occupied > 120° or free angle < 160° | Screening |
| Indonesian project practice | Buffers about 500 m to dwellings, 300 m to villages | Context |

Wind study radius in Indonesia: the larger of NatureScot and the 0.5° distance (114.6 × tip height), capped 60 km onshore, 74 km offshore (BOEM). PV: 5 km (NSW solar). The environmental document under Permen LHK 4/2021 (SPPL, UKL-UPL, AMDAL) is indicative only.

## Method

1. Targets: blade tip, hub, nacelle top (hub + 2 m, assumed), or PV points at panel height.
2. Viewshed: rays from each target over the terrain; a cell is visible if any sample sees it (errs towards visibility).
3. Curvature and refraction: drop d²(1 − k)/2R, k = 0.13, R = 6,371 km (NatureScot: k = 0.075, R = 6,367 km, form 1 − 2k).
4. Receptor metrics at 1.5 m: distance, vertical angle atan(H/d), horizontal field of visible rotors.
5. NSW magnitude: towers and rotor discs on a 0.05° raster; a cell counts with a tower or ≥ 25 % swept area. French saturation over 0–5 and 5–10 km.
6. Wireframes: 53.5° × 18.2° frame (50 mm, 820 × 260 mm) and 180° panorama. Montages from unverified photos are indicative, not LI TGN 06/19 Type 3 or 4.

**Input data:** terrain: DEMNAS, Copernicus GLO-30 outside its coverage, or a project model; bare earth.

## Limitations

- No vegetation or buildings: visibility is overstated. GLO-30 partly includes them.
- Routes give the share in sight, not a sequential experience.
- Some values are practice or assumptions, and are marked.

## References

- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- World Bank Group (2026). [EHS Guidelines for Solar Power, draft](https://www.ifc.org/content/dam/ifc/doc/2026/2026-consultation-draft-solar-power-ehs-guidelines-en.pdf).
- SNH (2017). [Visual Representation of Wind Farms v2.2](https://tethys.pnnl.gov/sites/default/files/publications/SNH-2017-VisualWindfarms.pdf).
- SNH (2012). [Cumulative Impact of Onshore Wind](https://tethys.pnnl.gov/sites/default/files/publications/SNH-2012-CumulativeOnshoreWind.pdf).
- Landscape Institute (2019). TGN 06/19; [TGN 2/19](https://www.shropshire.gov.uk/media/27460/cd-89-li-tgn-02-19-residential-visual-amenity-assessment.pdf).
- Landscape Institute (2024). [LITGN-2024-01](https://www.landscapeinstitute.org/technical-resource/glvia3-notes-and-clarifications/).
- NSW (2024). [Wind visual technical supplement](https://www.planning.nsw.gov.au/sites/default/files/2024-11/wind-energy-guideline-visual-technical-supplement.pdf).
- NSW (2022). [Solar LCVIA supplement](https://www.planning.nsw.gov.au/sites/default/files/2024-11/large-scale-solar-energy-guideline-visual-technical-supplement.pdf).
- Japan MoE (2013). [Wind facilities in national parks](https://www.env.go.jp/press/files/jp/21843.pdf).
- DREAL Hauts-de-France (2024). [Méthodologie saturation v4](https://www.hauts-de-france.developpement-durable.gouv.fr/IMG/pdf/2024-02-14_methodo_saturation_v4.pdf); DREAL Normandie (2024).
- BOEM (2021). [OCS Study 2021-032](https://espis.boem.gov/final%20reports/BOEM_2021-032.pdf).
- FAA (2026). AC 70/7460-1N, ch. 13.
- NZILA (2022). [Te Tangi a te Manu](https://nzila.co.nz/media/uploads/2022_09/Te_Tangi_a_te_Manu_Version_01.pdf).
- Permen LHK No. 4 Tahun 2021.
- BIG. [DEMNAS](https://tanahair.indonesia.go.id/demnas/); [Copernicus DEM GLO-30](https://registry.opendata.aws/copernicus-dem/).
