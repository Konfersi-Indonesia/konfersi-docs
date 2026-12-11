---
title: Glint & Glare
description: The SGHAT method for reflections from PV modules towards homes, roads and aviation, with its criteria.
tags: [renewable, plts, solar, glint, glare, sghat, ocular-hazard, aviation, kkop]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/visual-impact]
status: published
updated: 2026-12-11
---

Glint & Glare finds when PV modules reflect sunlight towards dwellings, roads, railways, ATC towers and approach paths, for how long, and how hazardous it is for the eye.

Ocular hazard classes (Sandia): **green** low potential for after-image; **yellow** potential for after-image; **red** potential for retinal burn.

## Thresholds

No Indonesian regulation sets a glare method or threshold. All criteria are screening.

| Standard | Threshold | Role |
|---|---|---|
| Pager Power, 4th ed. (2022), dwellings | Low: ≤ 3 months/yr (91 days) and ≤ 60 min/day, or panels > 1 km away. High: both exceeded, no mitigating factor. Else expert review | Screening |
| NSW Large-Scale Solar Energy Guideline, dwellings | Yellow glare: high > 30 min/day or 30 h/yr; moderate > 10 min/day or 10 h/yr | Screening |
| Pager Power (2022), roads | Local roads low. Regional and larger: glare within ±50° of travel needs expert review | Screening |
| Rogers et al. (2015), roads | Yellow glare within ±25° of travel: high | Screening |
| FAA Interim Policy (2013), ATC tower | No glare | Screening |
| FAA Interim Policy (2013), final approach | No yellow or red glare; 2 mi from 50 ft above threshold, 3° glide path | Screening |
| UU 1/2009 art. 206, 210; CASR 139.043 (PM 95/2021) | Inside KKOP: glare study and airport authority permit | Screening |
| UK CAA CAST (2023) | ≤ 5 km from aerodrome: aviation study; 5–10 km: consult; beyond: generally not needed | Screening |

The FAA 2021 policy replaced 2013 and covers only on-airport solar (tower cab). The 2013 criteria remain the common numeric aviation reference.

## Method

SGHAT equations (Ho et al. 2011; SAND2014-18360):

1. Sun position every minute of the year, daylight only.
2. Panel normal from fixed tilt/azimuth, single-axis tracker (backtracking) or dual-axis tracker.
3. Reflected cone with beam spread by surface (smooth glass with AR coating: 110 mrad); reflectance by incidence angle.
4. Ocular hazard from E_r = (ρ·DNI/β²)·(d_p²·τ/f²) and the source angle; pupil 2 mm, f 17 mm, τ 0.5, sun 9.3 mrad. Luminance < 5,000 cd/m² not counted.
5. Field of view ±50° of travel. Eye heights: car 1.1 m, truck/bus 2.4 m (Austroads), motorcycle 1.4 m (assumption). Approach sampled every ¼ mi.
6. Line of sight over terrain and obstacles, with curvature and refraction (not in SGHAT). Optional: skip glare within 10° of the sun (LAI).

Main result: clear sky every day. Expected duration: each minute weighted by ERA5 direct radiation over clear-sky (WMO sunshine: > 120 W/m²); supporting only.

**Input data:** terrain: DEMNAS, Copernicus GLO-30 outside its coverage, or a project model; climate: ERA5 reanalysis, ten-year hourly means.

## Limitations

- Clear-sky worst case; ERA5 grid is about 28 km.
- Generic SGHAT surfaces; module gaps, frames and coating ageing not modelled.
- KKOP outlines are 2D, without surface heights.
- For an airport authority submission, cross-check with an SGHAT-based tool.

## References

- Ho, Sims, Yellowhair, Bush. SGHAT Technical Reference Manual, SAND2014-18360. Sandia.
- Ho, Ghanbari, Diver (2011). *J. Solar Energy Eng.* 133(3).
- Yellowhair and Ho (2015). [ASME PowerEnergy2015-49481](https://www.sandia.gov/app/uploads/sites/167/2025/09/ASME_PE2015_PV_Roughness_Sandia_49481.pdf).
- FAA (2013). [Interim Policy, 78 FR 63276](https://www.govinfo.gov/content/pkg/FR-2013-10-23/html/2013-24729.htm).
- FAA (2021). [Policy, 86 FR 25801](https://www.govinfo.gov/content/pkg/FR-2021-05-11/html/2021-09862.htm).
- UK CAA CAST (2023). [Solar photovoltaic developments](https://www.caa.co.uk/media/hlsmmmoi/cast-renewable-energy-developments-solar-july-2023.pdf).
- Pager Power (2022). Solar PV Glint and Glare Guidance, 4th ed.
- NSW DPE. Large-Scale Solar Energy Guideline.
- Rogers et al. (2015). Evaluation of Glare as a Hazard for General Aviation Pilots on Final Approach. FAA.
- LAI (2015). [Lichtimmissionen, Anhang 2](https://umwelt.niedersachsen.de/download/91553).
- World Bank Group (2026). [EHS Guidelines for Solar Power, draft](https://www.ifc.org/content/dam/ifc/doc/2026/2026-consultation-draft-solar-power-ehs-guidelines-en.pdf).
- UU No. 1 Tahun 2009 tentang Penerbangan; PM 95 Tahun 2021 (CASR Part 139).
- Austroads (2021). Guide to Road Design Part 3.
- WMO-No. 8, Vol. I, ch. 8.
- Hersbach et al. (2023). ERA5 hourly data on single levels. C3S. DOI 10.24381/cds.adbb2d47.
