# Store Location Optimization in R: Gravity Models, Cannibalisation and Site Selection

Where should a retailer open its next stores? This project builds a Huff gravity model of customer demand, calibrates it on the sales of existing stores, and chooses new sites that maximise incremental profit *after* cannibalising the retailer's own nearby stores and paying rent. Greedy, swap and exhaustive search are compared, rules of thumb are tested, and the choice is stress-tested against calibration uncertainty. The city is simulated with known behaviour, so every decision can be graded against the truth.

## Question

A 20 km by 20 km city with six competitors, eight existing stores and 30 candidate sites. Which four sites maximise profit, how much of the promised profit is real, how far behind are simple rules (densest area, cheapest rent, city centre), how many stores are worth opening, and how stable is the decision when the model parameters are uncertain?

## Key findings

*(Fill in after running the scripts. Suggested: the estimated distance-decay exponent against the truth and its bootstrap interval; the chosen sites and estimated versus true profit; whether greedy and swap match the exhaustive optimum; the share of the best possible profit each rule of thumb achieves; the marginal profit of the fourth, fifth and later stores; how often the chosen set recurs across recalibrations.)*

## What is in it

- **City simulator**: population clusters, spending per person, competitors, existing stores with observed sales and candidate sites with rents that peak downtown. Messy raw data: missing populations, keying errors, duplicate rows and a store too new to have settled sales.
- **Cleaning** with a log of every fix, including filling missing populations from neighbouring zones.
- **Demand and coverage analysis**: where the people are, how far they live from our stores and from competitors, and which areas are under-served.
- **Huff gravity model** written from scratch, with calibration of the distance-decay exponent and sales scale by least squares on the existing stores, and a bootstrap of the calibration.
- **Cannibalisation-aware profit**: net gain in total own sales times margin, minus rent.
- **Site selection**: exhaustive search (all 27,405 combinations), greedy and greedy with swaps, plus three rules of thumb.
- **Realised versus promised profit**: every plan scored under the estimated and the true model, which exposes the optimiser's curse.
- **How many stores**: marginal profit of each additional store.
- **Robustness**: recalibration bootstrap with site-set frequencies and regret, and a rent sensitivity analysis.
- **A Quarto report** with the method, maps, charts and limitations.

## Tools

R, dplyr, tidyr, tibble, ggplot2, knitr, Quarto. Base R `optim` for the calibration; no spatial packages needed.

## Reproduce

```r
install.packages(c("dplyr", "tidyr", "tibble", "ggplot2", "knitr"))
source("R/00_simulate_data.R")
source("R/01_clean_explore.R")
source("R/02_calibrate_gravity_model.R")
source("R/03_site_selection.R")        # includes the exhaustive search, allow a minute or two
quarto::quarto_render("reports/report.qmd")
```

Run from the project root (open `store-location-optimization.Rproj`). The seeds are fixed, so results are reproducible.

## Project structure

```
store-location-optimization/
├── R/
│   ├── location_functions.R            # simulator, cleaning, Huff model, calibration, site-selection algorithms
│   ├── 00_simulate_data.R
│   ├── 01_clean_explore.R
│   ├── 02_calibrate_gravity_model.R
│   └── 03_site_selection.R
├── data/
│   ├── raw/                            # zones, competitors, own_stores, candidate_sites (generated)
│   └── clean/                          # .rds results (generated)
├── reports/report.qmd
├── store-location-optimization.Rproj
└── README.md
```

## Limitations

- Euclidean distances on a grid; no road network.
- Calibration on seven stores gives wide parameter intervals.
- Equal attractiveness for all stores; static demand and competitors.
- Profit counts only rent, not staffing, fit-out or capital.
- Exhaustive search does not scale to large networks.
