# Renewable Energy Curtailment in Brazil's National Interconnected System (SIN)

Brazil has rapidly expanded its wind and solar renewable generation, but part of this energy cant be used. When supply exceeds demand, or when the transmission grid cannot carry the power, the national grid operator (ONS) orders plants to reduce their output. This is known as *curtailment* (or *constrained-off*). This project measures how much renewable wind and solar energy is curtailed in Brasil over the last 5 years.

Curtailment tends to grow when the load curve has a deeper "valley":

**Peak-to-average load ratio ↑ → deeper load valley → more surplus in off-peak hours ↑ → more curtailment ↑**

## Research question

**How much wind and solar energy is curtailed in Brazil's National Interconnected System over the last 5 years, when does it happen, and what is the future trendence? **

Sub-questions:
1. What is the volume of curtailed wind and solar energy in the SIN, by subsystem and month?
2. During which hours and months does curtailment concentrate, and does it coincide with very low marginal operating costs (CMO)?
3. Does curtailment occur during the hours of lowest demand, and does it track the peak-to-average load ratio of each subsystem?
4. How much hydrogen (H₂) could be produced from this surplus, and how much water would that require? (Questão optional)

## Data

All data come from the **ONS Open Data Portal** ([dados.ons.org.br](https://dados.ons.org.br/)), published under a **CC BY 4.0** license. Files are downloaded automatically by `scripts/1_data_download.ipynb` through the portal's API.

| Dataset (ONS identifier) | What it contains | Coverage | Date downloaded |
|---|---|---|---|
| Wind curtailment: `restricao_coff_eolica_usi` | Curtailment of wind plant groups, every 30 minutes: verified generation, reference (potential) generation, restriction reason | Oct 2021 to present | [2026-12-26] |
| Solar curtailment: `restricao_coff_fotovoltaica` | Same structure, for solar photovoltaic plant groups | Apr 2024 to present | [2026-12-26] |

**Unit of observation:** one plant group (`id_ons`) in one 30-minute interval (`din_instante`, Brasília time).

**Restriction reasons** (`cod_razaorestricao`): `ENE` energy surplus (supply exceeds demand), `REL` external unavailability (grid equipment), `CNF` grid reliability, `PAR` access-permit limits. `ENE` is the closest to "surplus energy" in the sense used in this project.

**Why the data are not in this repository:** the combined files have several million rows and exceed GitHub's MB upload limit. Anyone can rebuild them by running `scripts/1_data_download.ipynb`. ONS may revise past months after publication, so results can change slightly depending on the download date. To obtain the results shown, you must use the same period as the one used here. 

A full data dictionary (25 columns, with units) is in `scripts/2_data_clean.ipynb`, Before Step 0.

## Repository structure

```
My_Capstone_Project/
├── README.md            <- this file
├── raw_data/            <- monthly files exactly as downloaded from ONS (never edited; not in repo)
│   ├── wind_power/
│   └── photovoltaics/
├── clean_data/          <- outputs written by the scripts (not in repo, see Data)
│   ├── coff_wind_power_completo.parquet     <- all wind months stacked (script 1)
│   ├── coff_photovoltaics_completo.parquet  <- all solar months stacked (script 1)
│   └── coff_clean.parquet                   <- analysis-ready file (script 2)
├── figures/             <- plots and tables from analysis scripts (coming next)
└── scripts/             <- notebooks, numbered in the order they run
    ├── 0_prompt_Project_Setup.ipynb
    ├── 1_data_download.ipynb
    └── 2_data_clean.ipynb
```

## How to run the code

The notebooks run in **Google Colab** with an **R** runtime, reading and writing to a Google Drive folder called `My_Capstone_Project`.

At the top of every notebook:

1. **Runtime → Change runtime type → Python 3**, then run the Step 0 cell to mount Google Drive.
2. **Runtime → Change runtime type → R**, then run the rest of the notebook.

Run the scripts in this order:

| Order | Script | Reads | Writes |
|---|---|---|---|
| 0 | `0_prompt_Project_Setup.ipynb` | Nothing (only mounts Google Drive) | Folders `raw_data/`, `clean_data/`, `figures/`, `scripts/` |
| 1 | `1_data_download.ipynb` | ONS Open Data API | `raw_data/wind_power/`, `raw_data/photovoltaics/`, `clean_data/coff_*_completo.parquet` |
| 2 | `2_data_clean.ipynb` | `clean_data/coff_*_completo.parquet` | `clean_data/coff_clean.parquet` |

R packages: `jsonlite`, `arrow`, `dplyr`. The `arrow` package is installed automatically on first run (it can take a few minutes in Colab).

## Cleaning steps

All cleaning happens in `scripts/2_data_clean.ipynb`. Raw files are never edited.

1. **Standardizing missing values.** ONS records "no restriction" as an empty string (`""`) and "no code" as `"-"`. These were converted to `NA`. This matters because the presence or absence of a restriction reason is exactly what separates curtailed from normal intervals.
2. **Converting data types.** Generation values arrive as text (e.g. `"404.073"`) and were converted to numbers. `NA` counts were compared before and after the conversion to make sure no values were lost.
3. **Removing duplicates.** Each plant group should appear once per 30-minute interval. Duplicate rows were removed with `distinct()`, since curtailment is summed later and repeated rows would inflate totals.
4. **Creating analysis variables.** Curtailment is not given directly, so it was calculated as reference generation minus verified generation (`corte_mwmed`), only in intervals with a restriction. It was converted from average power (MWmed) to energy (MWh) by multiplying by 0.5, since each interval lasts half an hour. Year, month and hour were extracted for grouping.

## Known data issues and decisions

- **Negative curtailment** (plant generated more than its reference) was set to zero.
- **Restricted intervals without a reference value** were kept with `NA` curtailment and counted in Step 7 of the cleaning script.
- **Columns added by ONS in recent years** (connection point, operating company, minutes of restriction, ONS-calculated non-delivered generation) are not available for the whole series. Their coverage by year is checked in the cleaning script before being used.
- **Solar series is shorter** than the wind series (Apr 2024 vs. Oct 2021), which limits comparisons between the two sources.
- **Restriction reason codes** were confirmed in an independent way

## Status and next steps

- [x] Download wind and solar curtailment data
- [x] Clean and combine both sources
- [ ] Exploratory analysis: monthly curtailment by source and subsystem; hour × month heatmap
- [ ] Download the ONS hourly load curve and calculate the peak-to-average load ratio
- [ ] Estimate hydrogen potential (assumption: 50 to 55 kWh per kg H₂) and water requirements

## Author

[Hilquias S. E. Chiquete] · YSE Environmental Data Science Certificate, 2026–2027

## AI Disclosure
I used Claude Opus 5.6 as an aid to write my README. The research question is my own. I found the datasets myself, and all data cleaning steps were determined on my own. I used Claude and YSE Environmental Data Science Certificate material as a writing aid to organize the steps I completed on my own into this organized README.

