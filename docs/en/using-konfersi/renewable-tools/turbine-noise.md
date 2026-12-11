---
title: Turbine Noise
description: The ISO 9613-2 method for wind turbine sound levels, with the IFC, Indonesian and international criteria.
tags: [renewable, pltb, wind, noise, iso-9613-2, ifc, kepmenlh-48-1996, la90, compliance]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/visual-impact]
status: published
updated: 2026-12-11
---

Turbine Noise predicts the steady, worst-case turbine sound level at each receptor and as a contour map, and compares it with each criterion's metric.

## Thresholds

| Standard | Threshold | Role |
|---|---|---|
| IFC Wind EHS (2015), 1.1.2 | 35 dB LA90 within 2 km; above it, detailed study | Screening |
| IFC General EHS (2007), Table 1.7.1 | LAeq,1h: residential 55 day / 45 night dB(A); industrial 70 / 70 | Limit |
| IFC General EHS (2007), 1.7 | ≤ 3 dB above measured background | Limit, with background data |
| KepMenLH 48/1996 (LSM, +3 dB(A) tolerance) | Housing, school, hospital, worship 55; public facilities 60; green space 50; offices and trade 65; trade and services 70; industry 70 | Limit |
| PLN PPA clause (published wind farm ESIA) | 50 dB(A) night at residences; check your own PPA | Limit, where it applies |
| WHO (2018) | 45 dB Lden (conditional) | Context |
| UK DESNZ (2026) | 43 dB LA90 night | Context |

Conversions: LA90 = LAeq − 2 dB; LSM = LAeq + 2.4 dB (with the +5 dB night term; copies of KepMenLH differ, this is the conservative reading); Lden = LAeq + 6.4 dB.

## Method

1. Source: LwA at the loudest wind speed (IEC 61400-11), octave bands 63 Hz–8 kHz; LAI generic spectrum if none; 106 dB(A) if no data (flagged).
2. Add 2 dB uncertainty (IOA; 0 for a warranted value, up to 5) and up to 5 dB tonal penalty.
3. ISO 9613-2 octave bands: Lp = Lw − Adiv − Aatm − Agr, Adiv = 20 lg d + 11.
4. Air 10 °C / 70 % RH; G = 0.5; receiver 4 m; downwind for every path. ISO 9613-2:2024 ground term: < 0.1 dB change.
5. IOA terrain: +3 dB concave ground; −2 dB when terrain hides the blade tip.

**Input data:** terrain: DEMNAS, Copernicus GLO-30 outside its coverage.

## Limitations

- One level per receptor; no per-wind-speed or background curves.
- No low-frequency, infrasound or amplitude modulation.
- ISO 9613-2: ±3 dB up to 1 km; no stated accuracy beyond or for hub-height sources. Wind farm validation: about 1 dB on flat ground with G = 0.5.
- One ground factor everywhere.

## References

- ISO 9613-2:1996; [ISO 9613-2:2024](https://www.iso.org/standard/78768.html).
- Odeh, Khayyat, Kocsis (2025). [Key updates in ISO 9613-2:2024](https://dael.euracoustics.org/confs/fa2025/data/articles/000511.pdf).
- IOA (2013). Good Practice Guide to ETSU-R-97; [IOA statement, Dec 2024](https://www.ioa.org.uk/sites/default/files/IOA%20Statement%20-%20Wind%20Farm%20Noise%20Assessment%20Dec%202024.pdf).
- IFC/WBG (2007). [General EHS Guidelines](https://www.ifc.org/content/dam/ifc/doc/2023/ifc-general-ehs-guidelines.pdf).
- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- [KepMenLH No. 48/1996](https://id.wikisource.org/wiki/Keputusan_Menteri_Negara_Lingkungan_Hidup_Republik_Indonesia_Nomor_48_Tahun_1996).
- WHO Europe (2018). [Environmental Noise Guidelines](https://www.who.int/publications/i/item/9789289053563).
- DESNZ (2026). [Assessment and Rating of Wind Turbine Noise](https://assets.publishing.service.gov.uk/media/6a32b670e590e5e061c9a16b/wind-turbine-noise-guidance.pdf).
- IEC 61400-11.
- Evans and Cooper (2012). *Acoustics Australia* 40(1).
