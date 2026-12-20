---
title: Turbine Noise
description: Wind turbine sound levels at receptors with ISO 9613-2 over the terrain, across wind speeds, against IFC, Indonesian and other ASEAN national criteria.
tags: [renewable, pltb, wind, noise, iso-9613-2, ifc, kepmenlh-48-1996, asean, la90, background, compliance]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/collision-risk]
status: published
updated: 2026-12-20
---

Turbine Noise predicts the turbines' sound level at each receptor (homes, schools, hospitals, places of worship and others) for wind speeds of 3 to 12 m/s, draws a noise map, and compares each receptor with the criteria for its kind and the project's country.

## What you need

- **Turbines** from Site Map (**Use the turbines of the PLTB site**), with hub height and rotor diameter from Project Details.
- **Sound power (LwA)** from the manufacturer's data sheet (IEC 61400-11): one value, or a curve by wind speed. The turbine catalog gives it where a published source states it. Without it, 106 dB(A) is assumed and the result says so.
- **Octave spectrum** from the manufacturer, if you have it. Without it a generic shape is used, and the result says so.
- **Receptors and their kind:** residential, school, hospital, place of worship, public facility, green space, offices and trade, trade and services, industrial. Each kind has its own limits.
- **Country** in Project Details. Without it, only the international guidelines are compared.
- **Measured background** (optional): LA90 samples with their wind speed, imported from a CSV file.
- **Hard ground and water** (optional): areas you draw, such as a lake or paved ground.

## Steps in the Lab

1. Map the turbines in [Site Map](getting-started.md#3-map-the-site-in-site-map) and fill in the turbine's sound power in Project Details.
2. Open **Turbine Noise**. Add the turbines and the receptors with their kind.
3. Optional: import the measured background, and draw hard ground and water areas.
4. Under **Propagation settings**, choose the **Calculation**: **Full (ISO 9613-2 on the terrain)** for the study, or **Quick check (flat ground, preliminary screening)**. Under **Criteria**, all criteria are on by default.
5. Press **Run analysis** when the run box is empty.
6. Read the summary, **Criteria per receptor** and the **Noise map**.
7. Download the report (PDF or Word, Indonesian or English). A quick check has no report.

## Criteria

| Standard | Threshold | Role |
|---|---|---|
| IFC Wind EHS (2015) | 35 dB LA90 at receptors within 2 km; above it, detailed modelling and possibly background measurement | Screening |
| IFC General EHS (2007), Table 1.7.1 | LAeq,1h: residential, institutional, educational 55 day / 45 night dB(A); industrial, commercial 70 / 70 | Limit |
| IFC General EHS (2007) | At most 3 dB above the measured background, per wind speed | Limit, with background data |
| Indonesia: KepMenLH 48/1996 | By zone: housing, school, hospital, worship 55; public facilities 60; green space 50; offices and trade 65; trade and services 70; industry 70 dB(A); LSM with a +3 dB(A) tolerance | Limit |
| Thailand: ERC wind power plant siting (2015) | At most 10 dB(A) above the background; without a measured background, "not assessed" | Limit, with background data |
| Other ASEAN countries | The national rule of the project's country (see below) | Limit or guidance |
| WHO (2018) | 45 dB Lden (conditional) | Context |
| UK DESNZ (2026) | 43 dB LA90 at night | Context |

National rules by country: Indonesia, Thailand, Singapore and Cambodia from the official text; Myanmar, the Philippines and Brunei as guidance, not a binding limit; Viet Nam, Malaysia, Lao PDR and Timor-Leste use IFC because no national rule could be verified. Every result shows the status of its source.

Conversions for a steady source: LA90 = LAeq − 2 dB; LSM = LAeq (the official formula has no night weighting, and a turbine runs day and night at the same level); Lden = LAeq + 6.4 dB.

## Method

1. **Source:** the manufacturer's LwA plus an uncertainty margin (2 dB by default, 0 to 5) and a 5 dB tonal penalty when the manufacturer declares a tone. Source at hub height.
2. **Wind speed:** levels at 10 m wind speeds of 3 to 12 m/s. The hub-height speed follows the IEC 61400-11 log profile, and a sound power curve is read at that speed. The level used for the criteria is the highest over the wind speeds.
3. **Propagation (Full):** ISO 9613-2, octave bands 63 Hz to 8 kHz: Lp = Lw − Adiv − Aatm − Agr, with Adiv = 20 lg d + 11. Air 10 °C and 70% humidity. Ground factor G = 0.5, G = 0 over water and over the hard ground you draw. Receiver at 4 m. Every receptor downwind of every turbine at once.
4. **Terrain** (IOA good practice, 2013): +3 dB across a valley (+1.5 dB over hard ground or water); −2 dB when the terrain hides the blade tip.
5. **Background:** with measured data, turbines and background are added as energy, and the increase over the background is checked per wind speed. A wind speed class needs at least 5 samples.
6. **Sensitivity:** the receptors again with hard ground on every path, shown beside the result and never used for the criteria.
7. **Quick check:** LA = LwA − 8 − 20 lg r − 0.005 r on flat ground (Swedish guideline, NZS 6808:1998), up to 1 km. No terrain, no map and no report.

**Input data:** terrain: DEMNAS, Copernicus GLO-30 outside its coverage.

## What you get

- Per receptor: the turbines' LAeq, the nearest and the loudest turbine, and each criterion (passes, exceeds, or not checked).
- Levels per wind speed and, with a background, the combined level and the increase over the background.
- The national criteria of the project's country, with the status of their source.
- A noise map with 35, 40, 45, 50 and 55 dB(A) contours.
- A PDF or Word report, and result files: a GeoTIFF map, the map image and the receptor table (CSV).

## Limitations

- Screening and planning-stage prediction, not a certified study or a compliance measurement.
- No low-frequency noise, infrasound or amplitude modulation; no construction or indoor noise.
- Tonality only as the manufacturer declares it.
- ISO 9613-2 states about ±3 dB up to 1 km; it gives no accuracy beyond that or for sources as high as a hub.
- Without manufacturer data, the result rests on assumptions.
- Without a measured background, the background rules (IFC +3 dB, Thailand +10 dB(A)) cannot be assessed.
- One ground factor outside the areas you draw.

## References

- ISO 9613-2:1996; [ISO 9613-2:2024](https://www.iso.org/standard/78768.html).
- IOA (2013). Good Practice Guide to ETSU-R-97; [IOA statement, Dec 2024](https://www.ioa.org.uk/sites/default/files/IOA%20Statement%20-%20Wind%20Farm%20Noise%20Assessment%20Dec%202024.pdf).
- IFC/WBG (2007). [General EHS Guidelines](https://www.ifc.org/content/dam/ifc/doc/2023/ifc-general-ehs-guidelines.pdf).
- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- [KepMenLH No. 48/1996](https://id.wikisource.org/wiki/Keputusan_Menteri_Negara_Lingkungan_Hidup_Republik_Indonesia_Nomor_48_Tahun_1996).
- Energy Regulatory Commission of Thailand (2015). [Announcement on wind power plant siting](https://ratchakitcha.soc.go.th/documents/2044284.pdf).
- WHO Europe (2018). [Environmental Noise Guidelines](https://www.who.int/publications/i/item/9789289053563).
- DESNZ (2026). [Assessment and Rating of Wind Turbine Noise](https://assets.publishing.service.gov.uk/media/6a32b670e590e5e061c9a16b/wind-turbine-noise-guidance.pdf).
- IEC 61400-11.
- NZS 6808:1998.

<scalar-callout type="warning">Read the [AI & metocean disclaimer](../../legal/ai-and-metocean-disclaimer.md).</scalar-callout>
