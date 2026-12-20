---
title: Shadow Flicker
description: The method for worst-case and realistic shadow flicker from wind turbines, with the reference limits.
tags: [renewable, pltb, wind, shadow-flicker, ifc, lai, era5, compliance]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/visual-impact, using-konfersi/renewable-tools/turbine-noise]
status: published
updated: 2026-12-20
---

Shadow Flicker computes the hours a year and minutes a day that rotor shadow reaches each dwelling, as a worst case (sun always out, rotor always turning and facing the sun) and a realistic case.

## Thresholds

| Standard | Threshold | Role |
|---|---|---|
| IFC Wind EHS (2015), para 39, fn 57 | Worst case ≤ 30 h/yr and ≤ 30 min on the worst day; sun < 3° ignored | Limit |
| LAI WKA-Schattenwurfhinweise (2020) | Realistic 8 h/yr: shutdown-system setting, not a limit | Context |
| Netherlands, Bal art. 4.430i | Realistic: ≤ 17 days/yr with > 20 min (about 6 h/yr), within 12 rotor diameters. Temporary rule for existing parks | Limit, where it applies |
| Denmark, VEJ 9317/2022 | Realistic ≤ 10 h/yr, to about 2,000 m. Guidance, not law | Limit, where it applies |
| Ireland, DoEHLG (2006), 5.12 | Worst case ≤ 30 h/yr or 30 min/day, within 500 m. 2019 draft (zero flicker) not in force | Limit, where it applies |

Where a standard is silent, the IFC/LAI value is used. Out of scope: beyond the standard's calculation distance. Indeterminate: the rule needs a figure the calculation does not give.

## Method

1. Sun position every minute of a calendar year; sun < 3° ignored.
2. Rotor as a disc facing the sun (LAI); shadow where the sun-rotor line reaches the receptor, out to the chosen standard's calculation distance (below).
3. Terrain line of sight between sun, rotor and receptor.
4. Overlapping turbines in one minute count once; totals per local calendar day and per year, and a map on the grid you choose (below).
5. Realistic weights per month: sunshine (ERA5 direct over clear-sky, Ineichen-Perez; WMO > 120 W/m²; sun > 5°); operation (Weibull of 100 m wind, shear exponent 0.143); rotor orientation (8-sector wind rose); availability and curtailment.

**Calculation distance** by standard:

| Standard | Distance |
|---|---|
| IFC, LAI, Denmark | Where one blade covers 20% of the sun's disc; needs the blade width of each turbine (about 2.1 km for a 3 m blade) |
| Netherlands | 12 rotor diameters |
| Ireland | 10 rotor diameters |

Receptors beyond the distance are marked "beyond the calculation distance", not zero.

**Map grid:** 50 m by default, or 10, 15, 25, 100 or 200 m. A finer grid takes longer: about 25 times the 50 m cells at 10 m. Before the run, the run box shows the grid size, the size class it falls in and the estimated run time, and while it runs, the time left. **Preview** uses a coarse grid for a quick look and has no report. The project's [run size class](getting-started.md#1-create-the-project) limits the number of grid cells: a larger grid needs the Large class or a custom study.

**Input data:** terrain: DEMNAS, Copernicus GLO-30 outside its coverage; climate: ERA5 reanalysis, 30-year monthly means, nearest 0.25° cell.

## Limitations

- Obstacles left out; receptors see in all directions.
- One climate for the whole wind farm.
- Days are local calendar days of the site's time zone.
- Not a substitute for post-commissioning measurement.

## References

- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- LAI (2020). [WKA-Schattenwurfhinweise](https://www.lai-immissionsschutz.de/documents/wka_schattenwurfhinweise_stand_23_1588595757.01.pdf).
- Netherlands (2021). [Bal art. 4.430i](https://wetten.overheid.nl/jci1.3:c:BWBR0041330&hoofdstuk=4&paragraaf=4.30b&artikel=4.430i).
- Denmark (2022). [VEJ nr. 9317](https://www.retsinformation.dk/eli/retsinfo/2022/9317).
- DoEHLG Ireland (2006). [Wind Energy Development Guidelines](https://assets.gov.ie/static/documents/wind-energy-development-guidelines-2006.pdf).
- DECC (2011). [UK Shadow Flicker Evidence Base](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/48052/1416-update-uk-shadow-flicker-evidence-base.pdf).
- EMD (2024). [windPRO 4.1 manual, ch. 6](https://help.emd.dk/knowledgebase/content/windPRO4.1/c6-UK_windPRO4.1-Environment.pdf).
- WMO-No. 8, Vol. I, ch. 8.
- Ineichen and Perez (2002). *Solar Energy* 73(3).
- Hersbach et al. (2023). ERA5 hourly data on single levels. C3S. DOI 10.24381/cds.adbb2d47.
