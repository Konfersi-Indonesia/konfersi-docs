---
title: Renewable Tools
description: The five studies for wind (PLTB) and solar PV (PLTS) projects, the path from project to report, their thresholds, and how compliance is judged.
tags: [renewable, pltb, plts, wind, solar, glint, glare, shadow-flicker, visual-impact, noise, collision-risk, birds, compliance]
related: [using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/glint-glare, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/visual-impact, using-konfersi/renewable-tools/turbine-noise, using-konfersi/renewable-tools/collision-risk]
status: published
updated: 2026-12-20
---

Renewable Tools covers five studies for wind farms (PLTB) and solar PV plants (PLTS), run in Konfersi Lab on one shared project.

| Study | What it assesses | Applies to |
|---|---|---|
| [Glint & Glare](glint-glare.md) | Reflections from PV modules: duration and eye hazard | PLTS |
| [Shadow Flicker](shadow-flicker.md) | Flickering rotor shadow at dwellings | PLTB |
| [Visual Impact](visual-impact.md) | Visibility and prominence | PLTB and PLTS |
| [Turbine Noise](turbine-noise.md) | Turbine sound level at receptors | PLTB |
| [Collision Risk](collision-risk.md) | Bird collisions with the rotors, from your own survey | PLTB |

## One path for every study

Every study follows the same path: create the project in Console, check the Project Details, map the site in Site Map, open a study, add its inputs until the run box is empty, run it, read the results and download the report. The studies share the project details and the site layout, so their reports describe the same project.

Start with [From project to report](getting-started.md).

## Thresholds at a glance

| Study | Standard | Threshold | Role |
|---|---|---|---|
| Glint & Glare | FAA (2013) | ATC tower: no glare. Approach: green only | Screening |
| Glint & Glare | Pager Power (2022) | Dwellings: low if ≤ 3 months/yr and ≤ 60 min/day | Screening |
| Glint & Glare | NSW Large-Scale Solar | Yellow glare: high > 30 min/day or 30 h/yr | Screening |
| Glint & Glare | UU 1/2009, CASR 139; CAST (2023) | Inside KKOP: airport approval. ≤ 5 km: aviation study | Screening |
| Shadow Flicker | IFC Wind EHS (2015), LAI (2020) | Worst case ≤ 30 h/yr and ≤ 30 min/day; sun < 3° ignored | Limit |
| Shadow Flicker | LAI (2020) | Realistic 8 h/yr (shutdown setting, not a limit) | Context |
| Shadow Flicker | Netherlands; Denmark; Ireland (2006) | ≤ 17 days/yr > 20 min; realistic ≤ 10 h/yr; ≤ 30 h/yr or 30 min/day within 500 m | Limit, where it applies |
| Visual Impact | NatureScot (2017) | Radius 15 km (tip ≤ 50 m) to 45 km (tip > 150 m) | Method |
| Visual Impact | Japan MoE (2013); NSW (2024) | Vertical angle flags 0.5°, 1°, 2°, 9°; magnitude 1–7 cells very low … > 37 very high | Screening |
| Visual Impact | LITGN-2024-01 (GLVIA3) | Significance is a professional judgement | Assessor |
| Turbine Noise | IFC Wind EHS (2015) | 35 dB LA90 within 2 km | Screening |
| Turbine Noise | IFC General EHS (2007) | Residential 55 / 45 dB(A) day / night; or ≤ 3 dB above background | Limit |
| Turbine Noise | KepMenLH 48/1996 | 55 dB(A) for housing (LSM), +3 dB(A) tolerance | Limit |
| Turbine Noise | Other ASEAN countries | The national rule of the project's country; IFC where none is verified | Limit or guidance |
| Turbine Noise | WHO (2018); UK DESNZ (2026) | 45 dB Lden; 43 dB LA90 at night | Context |
| Collision Risk | Band (2024), NatureScot RR909 | No collision limit; results at 95%, 98%, 99% and 99.5% avoidance | Method |
| Collision Risk | NatureScot (2025) | Survey effort: 36 h per season per part of the area; 72 h a year per vantage point | Survey effort guidance |

## How compliance is judged

- **Screening:** below the threshold, no further study; above it, a detailed study or expert review, not a breach.
- **Limit:** complies or exceeds, with the margin. Indeterminate or out of scope when the rule reaches beyond the calculation.
- **Context:** a benchmark only, never pass or fail.
- **Assessor:** a professional judgement supported by the calculated facts.
- **Method and survey effort guidance:** how the calculation is done and how much survey is advised; no pass or fail.

Indonesia sets no numeric glare, flicker, visual or bird collision criterion; lenders usually apply IFC. For noise, IFC PS3 takes the stricter of the Indonesian and IFC values.

## Limitations

- Screening-grade results; their quality depends on the inputs.
- Bare ground unless obstacles are included, so results lean towards the worst case.
- Not a certified study: have a consultant review it before AMDAL, ESIA or lender use.

<scalar-callout type="warning">Read the [AI & metocean disclaimer](../../legal/ai-and-metocean-disclaimer.md).</scalar-callout>
