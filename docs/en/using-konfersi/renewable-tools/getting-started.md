---
title: From project to report
description: The one path through Renewable Tools, from creating the project to downloading the report, and where each study fits in it.
tags: [renewable, getting-started, workflow, site-map, project-details, pltb, plts, report]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/glint-glare, using-konfersi/renewable-tools/visual-impact, using-konfersi/renewable-tools/turbine-noise, using-konfersi/renewable-tools/collision-risk]
status: published
updated: 2026-12-20
---

Every Renewable Tools study follows the same path. You set up the project once. Every study then reads the same project details and the same site layout, so all its reports describe the same project.

| Step | Where | What you do |
|---|---|---|
| 1. Create the project | Console | Choose wind farm (PLTB) or solar farm (PLTS) and the package for your study |
| 2. Check the Project Details | Console and Lab | Client, location, country and the turbine model |
| 3. Map the site | Lab, Site Map | Draw or upload the site and the turbines or PV areas |
| 4. Choose a study | Lab, tool cards | Open a study the package includes |
| 5. Add inputs and check the data | Lab, the study | Fill in each input until the run box is empty |
| 6. Run | Lab, the study | Press **Run analysis** and follow the progress |
| 7. Read the results | Lab, the study | Summary, criteria per receptor, maps and plots |
| 8. Download the report | Lab, the study | PDF or Word, in Indonesian or English |

The Lab home page of a Renewable Tools project shows the same steps as a guide. Click a step to open its page.

## 1. Create the project

Create the project in Console and choose its type. The type decides which studies it can run:

| Study | Wind farm (PLTB) | Solar farm (PLTS) |
|---|---|---|
| [Shadow Flicker](shadow-flicker.md) | Yes | No |
| [Glint & Glare](glint-glare.md) | No | Yes |
| [Visual Impact](visual-impact.md) | Yes | Yes |
| [Turbine Noise](turbine-noise.md) | Yes | No |
| [Collision Risk](collision-risk.md) | Yes | No |

A study runs only when the project's package, or your annual plan, includes it. Each run uses one run of that study. On the Lab home page, each tool card shows the runs left. A study the package does not include shows **Not in the plan · buy in Console**.

**Run size.** Each package runs at the **Standard** size class. The project page in Console lists each study's limits: turbines, receptors, map grid cells and so on. Professional and Founding Member subscriptions run at the **Large** class. A package project can buy the Large upgrade for one study. A run larger than Large is a custom study: contact sales. The Lab checks the size before a run starts and says which class it needs.

## 2. Check the Project Details

The client name and logo, the project description, the place, the region and the **country** go on the cover and into the introduction of every report. Check them once, on the project page in Console.

- **Country:** decides which national rules the reports check. Without it, Turbine Noise compares with the international guidelines only.
- **Turbine model** (wind farms): choose it in the Lab's **Project Details**, from the turbine catalog or from the manufacturer's data sheet. Hub height and rotor diameter are needed by every wind study. Shadow Flicker may also need the blade width, and Turbine Noise uses the sound power. You enter the model once, and each study reads it.

The turbine catalog lists power and rotor diameter for every model. It gives another value only where a published source states it, and shows the basis of each value. Nothing is estimated: an empty field stays empty until you fill it in.

## 3. Map the site in Site Map

Open the project in Konfersi Lab and open **Site Map**.

1. Draw the site on the map (pencil), or upload its file: KML, KMZ, SHP in a zip, or GeoJSON. A wind farm has one point per turbine. A solar farm has the PV areas as polygons.
2. Check the map. Turbines, receptors, viewpoints and road or rail receptors show with their names and a legend.
3. Read **Data to complete**. It names each turbine that still lacks a value a study needs. **Fill in on Project Details** opens the field.
4. Turn on **3D view** to see the turbines on the real terrain. It uses the terrain the studies use: DEMNAS where it covers the site, Copernicus GLO-30 elsewhere.

Site Map calculates no impact and has no report of its own. Every study uses its layout, so a turbine you move here moves in every study.

## 4. Choose a study

Back on the Lab home page, open a tool card. Each study opens as its own page: its inputs on the left, the map in the middle, the results on the right.

## 5. Add the inputs and check the data

Each input opens its form under the map. Most studies start from the Site Map turbines (**Use the turbines of the PLTB site**) and add their own inputs:

| Study | Inputs you add |
|---|---|
| Shadow Flicker | Receptors (or **Find buildings**), elevation data, standard, assessment year, map grid |
| Glint & Glare | PV areas and their modules, receptors (homes, roads, railways, ATC towers, approach paths) |
| Visual Impact | Viewpoints, optional screens, your field photos for photomontage |
| Turbine Noise | Receptors and their kind, optional measured background (CSV) and hard ground or water areas |
| Collision Risk | Your vantage point survey (from the template), the turbine model's blades and rotation, the species |

The **run box** under the inputs lists what still blocks the run. When it is empty, the study is ready. Some studies show a check of the settings, for example the size of the Shadow Flicker grid and its estimated run time.

## 6. Run the analysis

Press **Run analysis**. The run box shows the progress and, once it is under way, the estimated time left.

Turbine Noise has a **Quick check** mode, and Shadow Flicker a **Preview** mode. Use them to compare options early. They have no report. Collision Risk has a **Check survey effort** step that runs before the collision run and does not use a collision run.

## 7. Read the results

Results appear next to the inputs that produced them: a summary, the criteria per receptor, maps and plots. With a result open, **Show the run's result on the map** draws it on the study's map.

Read each verdict by its role: a screening value, a limit, or context only. See [How compliance is judged](index.md#how-compliance-is-judged).

## 8. Download the report

In the study's results, choose the **Report language** (Indonesian or English), then **Download PDF** or **Download Word**. The report uses the Project Details, the site map and the study's own inputs, assumptions and limitations. The study's results also offer its result files, such as CSV tables and GeoTIFF maps.

To change something, edit the input and run the study again.

<scalar-callout type="info">Results are screening-grade. Have a qualified consultant review them before you use them for AMDAL, ESIA or lender submissions.</scalar-callout>
