---
title: Collision Risk
description: Bird collision risk at wind turbines from your own vantage point survey, with the Band (2024) model, the survey effort check and the limits of the method.
tags: [renewable, pltb, wind, collision-risk, crm, birds, bats, band-2024, naturescot, ifc, biodiversity]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/turbine-noise]
status: published
updated: 2026-12-20
---

Collision Risk estimates how many birds of each species could collide with the turbine rotors of a wind farm (PLTB), per month and per year, from your own vantage point survey. Bats can be added, with limits (see [Limitations](#limitations)). In the Indonesian Lab the tool is called **Risiko Tabrakan**.

Konfersi does not supply bird data. The estimate is only as good as the survey you upload.

## What you need

- **Vantage point survey:** observers at fixed points record every flight: species, number of birds, flight height and duration. You fill in the module's template (an .xlsx workbook, in Indonesian or English). The template follows the NatureScot (2025) vantage point survey method and the Band (2024) collision model.
- **Flight lines** (optional): the drawn flight paths, as GeoJSON, KML or a zipped shapefile.
- **Turbines:** positions, hub height and rotor diameter from Site Map and Project Details. From the manufacturer's data: number of blades, mean rotation speed, maximum blade width, pitch angle and the share of time the turbines operate.
- **Species:** pick from the species catalog (birds and bats with body length, wingspan, flight speed and flight type, each value with its published source), add the species in your survey file, or add one that is not in the catalog with your own values.
- **Terrain:** DEMNAS where it covers the site, Copernicus GLO-30 elsewhere, to work out what each vantage point can see.

## Steps in the Lab

1. Make sure the turbines are in [Site Map](getting-started.md#3-map-the-site-in-site-map), and hub height and rotor diameter are in Project Details.
2. Open **Collision Risk**. Under **Survey data**, download **Template (Indonesian)** or **Template (English)** and fill it in.
3. Choose your survey file, add flight lines if you have them, set the survey time zone, then **Check and save**. Messages marked **E** must be fixed in the file. **W**, **N** and **I** do not stop a run.
4. Under **Turbine model**, enter the blades, rotation speed, blade width, pitch and operating time.
5. Under **Species**, add the species. For **Months without survey**, choose per species: leave them empty, zero with a reason, copy another month, or the season's mean.
6. Press **Check survey effort**. It compares your observation hours with the guidance and does not use a collision run.
7. Press **Run collision risk**. One run uses one Collision Risk run of the project.
8. Read the summary, figures and the method and data used, then download the report (PDF or Word, Indonesian or English).

## Method

The Band (2024) model, NatureScot Research Report 909, stages A to F:

1. **Flight density per month:** bird-seconds seen, divided by the observation time and the area in view. Months without observation stay empty unless you choose how to fill them.
2. **Transits through the rotor:** from the density, the share of flights at rotor height, the rotor's swept area and the flight speed.
3. **Collision probability per transit:** from the bird's size and speed and the rotor's rotation, pitch and blade width.
4. **Operating time** of the turbines, and the correction for large wind farms.
5. **Avoidance:** results are always given at 95%, 98%, 99% and 99.5% avoidance. A species-specific rate is used only when you enter it with its source.

**Survey coverage:** the survey area is the turbines' outline plus 500 m, in 100 m cells. A cell counts as seen when the air at the rotor's lowest point above it is in view from the vantage point, within 2 km.

**Range:** every result carries the model's own ±20%, plus the variation between surveys when there are enough of them.

## Criteria

| Source | What it sets | Role |
|---|---|---|
| Band (2024), NatureScot Research Report 909 | The calculation. Without species evidence, results at 95%, 98%, 99% and 99.5% avoidance | Method |
| NatureScot (2025), recommended bird survey methods | At least 36 hours per season for each part of the wind farm area; 72 hours a year per vantage point | Survey effort guidance |
| IFC Wind EHS (2015) | A collision risk model may be appropriate, case by case; carcass searches for 1 to 3 years after commissioning are commonly expected | Context |
| IFC Performance Standard 6 (2012) | When a site is critical habitat, for example for Critically Endangered or Endangered species or globally significant concentrations of migratory birds | Context |

None of these sets a number of collisions that is allowed. Konfersi found no national collision threshold in ASEAN countries; the report says so.

## What you get

- Estimated collisions per species at each avoidance rate, with the lower and upper bound, per month and per year.
- An indicative share per turbine, to see which turbines to look at first.
- Observation hours per vantage point and season against the guidance.
- Figures to download and the list of data-check messages (CSV).
- The **Bird Collision Risk Assessment Report** (the **Bird and Bat** report when bats are included), in PDF and Word, Indonesian or English: site and terrain maps, species and their parameters with sources, survey effort, results, the national regulation comparison, assumptions and warnings.

## Limitations

- Screening-grade, not a certified study. It does not replace an ornithologist's judgement.
- No population effects, no birds attracted or displaced by the turbines, and no migrants that only pass through.
- Bats are calculated from geometry only, with no default values. A separate bat study is needed.
- The view from a vantage point ignores trees and buildings unless the terrain model contains them.
- The catalog holds no night activity, avoidance rate or blade width: you enter them. The blade profile is a generic one, stated in the assumptions.
- When months without survey are left empty, the total is not called a yearly total.
- The range leaves out the uncertainty of night activity, flight height, operating time and filled-in months.
- The per-turbine share is indicative only.

## References

- Band, W. (2024). NatureScot Research Report 909.
- NatureScot (March 2025). Recommended bird survey methods to inform impact assessment of onshore windfarms.
- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- IFC (2012). Performance Standard 6: Biodiversity Conservation and Sustainable Management of Living Natural Resources.
- GBIF.org occurrence download, [doi 10.15468/dl.wn5usf](https://doi.org/10.15468/dl.wn5usf) (countries where a species is recorded in the catalog).

<scalar-callout type="warning">Read the [AI & metocean disclaimer](../../legal/ai-and-metocean-disclaimer.md).</scalar-callout>
