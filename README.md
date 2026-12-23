# Ebola Drivers and Forecast

We built a stochastic, multi-strain model of ebolavirus outbreaks is fitted to every country-level
outbreak recorded between 1976 and 17 November 2026, and used to answer two questions:

### Q1: What determines how large an outbreak becomes 

### Q2: When, where and how large the next one is likely to be.

- **Record.** 51 country-level outbreaks: 38 locally started and 13 importations, of which
  34 are primary spillovers, across Zaire, Sudan, Bundibugyo and Tai Forest viruses.
- **What sets outbreak size.** A regression on the 37 locally started outbreaks explains
  70.3% of the variance in log size. Outbreaks with health-facility transmission were about
  19-fold larger and that predictor carries more of the explained variance than any other
  (31.8%); conflict multiplies size about 20-fold (P = 0.079).
- **What the model says.** Across species and eras, detection delay and contact tracing move
  the probability of an outbreak reaching 100 cases further than anything else.
- **The forecast.** The next recorded Zaire virus outbreak falls around August 2028, the next
  Sudan virus outbreak around October 2030, and the Democratic Republic of the Congo carries
  an 88% probability of a new recorded outbreak within five years. All 50 African countries
  and territories are scored.

Everything here is reproducible from the files in this repository: see
[Reproducing the results](#reproducing-the-results).

## Repository layout

```
.
├── README.md
├── Scripts/
│   ├── V9_Unified_Stochastic_Ebola_Model.Rmd   full analysis, from the record to the forecast
│   └── V9_Unified_Stochastic_Ebola_Model.html  that document knitted, every result in place
├── Data/
│   ├── Supplementary_Data_1_outbreaks.csv           the outbreak record, 51 rows, with sources
│   ├── Supplementary_Data_2_control_measures.csv    measures credited with ending each outbreak
│   ├── Supplementary_Data_3_country_forecast.csv    the forecast for all 50 countries
│   ├── Supplementary_Data_4_inform_coping_capacity.csv  INFORM Mid 2026 coping-capacity scores
│   └── Supplementary_Data_5_air_routes.csv          airline routes used for importation
├── Results/
│   └── results_v9.rds       every simulated quantity, written at the end of the full run
├── Figures/
│   └── Figure_1..27.png/                                         all 27 figures the full analysis draws
└── Manuscript/
    ├── Ebola_Manuscript.docx
    └── Ebola_Supplementary_Information.docx
```

## The data

`Data/Supplementary_Data_1_outbreaks.csv` is the master record and the only input the
regression needs. One row per country-level outbreak, 1976 to 17 November 2026, with cases,
deaths, species, setting, health-care access, surveillance capacity, how the index case was
exposed, whether there was nosocomial transmission or cross-border spread, and the measures
that ended it. Every row carries a source URL and the date the figures were last checked
against it; counts follow the CDC outbreak history and the WHO Disease Outbreak News.

For example Uganda had two separate Sudan virus outbreaks in 2012, in Kibaale in
July and in Luwero in November, so those are two rows and are labelled by start month.

The other four files are the inputs the model adds to that record: the control measures
coded from outbreak reports, the INFORM Mid 2026 lack-of-coping-capacity score used to set
each country's detection delay and ascertainment, the airline routes behind the importation
model, and the country-by-country forecast the analysis produces.

## Reproducing the results

Running everything, from the record to the forecast (about 35 minutes on four cores)

```r
rmarkdown::render("Scripts/V9_Unified_Stochastic_Ebola_Model.Rmd")
```

### Requirements

R 4.1 or later. The scripts install the R packages they need the first time they run but 
to install them yourself run

```r
install.packages(c("rmarkdown", "knitr", "dplyr", "tidyr", "ggplot2", "scales",
                   "sf", "spData", "geosphere", "ggrepel", "patchwork"))
```

R cannot install the system libraries that `sf` and `geosphere` are built on. On Debian or
Ubuntu:

```bash
sudo apt install libgdal-dev libgeos-dev libproj-dev libudunits2-dev
```

and on macOS:

```bash
brew install gdal geos proj udunits
```

Simulations are seeded, so a rerun reproduces the published numbers exactly on the same
version of R. Figures drawn on a different platform can differ by a pixel in text layout.

## What is in the model

The full Rmd is written to be read as well as run: each section says what the step does and
why it matters before the code, and what the result shows after it. In short:

- A stochastic compartmental model per outbreak, with separate hospital, funeral and
  survivor transmission routes, fitted jointly to the recorded outbreak sizes and to the
  epidemic curves of the large outbreaks.
- Three intervention eras: before 2014, 2014 to 2019 and 2020 onwards, which set vaccine,
  treatment and response parameters.
- Sensitivity analysis by partial rank correlation on Latin hypercube samples, outbreak by
  outbreak, with Benjamini-Hochberg correction, plus Sobol indices and route knockouts.
- A spatial forecast combining outbreak history (model A) with habitat suitability,
  distance and importation (model B); the paper reports their average. Importation uses
  land borders, OpenFlights air routes with one stop allowed, and a GDP gravity term.
- Scoring against the record by held-out log-likelihood, Brier score, PR-AUC and bootstrap
  rank intervals.

## Citing this work

<!-- Replace once the paper has a journal, volume and DOI. -->

> [authors] (2026). Response speed, not spillover, sets the size of Ebola outbreaks across
> four ebolavirus species. [journal].

If you use the outbreak record on its own, please also cite the primary sources given in
the `Source_URL` column, which are the CDC and WHO reports the figures come from.

## Licence

<!-- Choose one and add the LICENSE file. CC BY 4.0 for the data and MIT for the code is a
     common pairing for this kind of repository. -->

## Contact

<!-- Corresponding author and email. -->
