# Beyond Earth — NASA Exoplanet EDA

A dataset-driven exploratory analysis of 6,150 exoplanet records, completed using the supplied CSV and the original project notebook. All notebook code cells were executed and final validation passed.

## How to run

1. Clone this repository or extract its ZIP and open a terminal in the folder containing `exoplanet_eda.ipynb`.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Launch Jupyter: `python -m notebook`.
4. Open `exoplanet_eda.ipynb` and select Restart Kernel and Run All Cells. The notebook uses relative dataset paths, no internet access is needed for analysis.

## Contents

- `exoplanet_eda.ipynb`: executed notebook (14 stages, 46 code cells, 18 chart figures (23 individual plots)).
- `data/nasa_exoplanet_intelligence.csv`: original, unchanged source CSV.
- `outputs/exoplanets_prepared.csv`: 6,150 rows and 38 columns, including seven derived features.
- `outputs/`: missing-value summaries, annual discovery counts, system-type statistics, stellar–planetary temperature correlations and habitable-zone statistics.
- `figures/`: 18 reproducibly exported PNG figures from the executed notebook.
- `requirements.txt`: tested dependency versions.

## Main findings

- Global deletion of incomplete rows would remove 2,344 records (38.11%). Missingness varies by discovery method so missing scientific measurements are preserved.
- Transit accounts for 4,517 records (73.45%).
- Mass and radius have a strong positive rank association (Spearman rho 0.9298, 6,076 paired records).
- Orbital period and semi-major axis have a strong rank association (rho 0.9904, 5,507 paired records).
- 2016 has the highest recorded annual count (1,496). The final year may be incomplete.
- 403 records (6.55%) have the supplied habitable-zone flag, median available equilibrium temperatures are 336 K (flagged) and 870 K (unflagged). Coverage is 403/403 versus 4,184/5,747 and the flag may depend on temperature. This is not proof of habitability.
- Stellar effective temperature and planetary equilibrium temperature show a moderate positive association (Pearson r 0.4270, Spearman rho 0.4316, 4,577 paired planet records).
- Reported single-planet systems account for 3,532 host labels and 3,532 planet records, multi-planet systems account for 1,050 host labels and 2,618 planet records. Median available mass is 13.98 versus 7.27 Earth masses, median orbital period is 8.87 versus 13.63 days. Host labels approximate systems and shared hosts and detection selection limit interpretation.

## Tutor review additions

- **Section 4.1:** all six comparison operators (`==`, `!=`, `>`, `<`, `>=`, `<=`) and `.loc` selection.
- **Section 4.2:** logical filtering (`&`, `|`, `~`), compound conditions and conditional assignment with `.loc`. The combined filter returns 84 records discovered from 2020 onward at distances strictly below 100 parsecs carrying the supplied habitable-zone flag. This is not evidence of actual habitability.
- **Section 4.3:** validated many-to-one left merge of 6,150 planet records with 4,582 host labels using a separate joined view.
- **Section 8.1:** two conditional features, `radius_comparison` using `np.where` and `mass_category` using `np.select`. Missing or invalid measurements remain Unknown in the categories, the numeric values are preserved. Categories are custom Earth-relative groupings, not verified scientific classifications.
- **Section 12.7:** conventional discovery-method pie chart, retaining the original doughnut chart.
- Sections 13 and 14 include the new findings, validations and exports.
- Additional CSVs: `comparison_operations.csv`, `conditional_filters.csv`, `recent_nearby_flagged.csv`.

## Added visualisations

| Figure | Purpose |
|---|---|
| `stellar_planet_temperature.png` | Temperature scatter plot coloured by discovery method |
| `system_host_counts.png` | Distinct host labels by reported system type |
| `system_mass_boxplot.png` | Planet mass comparison, log scale |
| `system_period_boxplot.png` | Orbital period comparison, log scale |
| `habitable_zone_distribution.png` | Supplied flag distribution (doughnut chart) |
| `habitable_zone_temperature.png` | Available equilibrium temperature by flag |
| `discovery_method_pie.png` | Conventional pie chart of discovery method shares (four largest methods plus Other) |

The existing 14-stage process, original raw file, 6,150 records and the original five derived features are retained, two conditional categories are added. All notebook cells were executed again after these additions. The new summaries are exported as separate CSVs and validation checks cover row identity, data completeness, grouped counts and chart exports.

## Scope and limitations

The supplied CSV is the sole data source. The upstream archive release, engineered classification definitions and measurement provenance were not independently verified. Observations are subject to discovery selection and missingness, associations do not establish causality. Extreme values and controversial records were retained with sensitivity checks rather than silently removed. The Kaggle listing reports CC0 licensing, as confirmed by the project owner. The underlying measurement provenance and third-party rights remain subject to the source documentation.

## Data source and licence

- **Dataset:** NASA Exoplanet Archive Intelligence
- **Source:** [Kaggle](https://www.kaggle.com/datasets/kanchana1990/nasa-exoplanet-archive-intelligence)
- **Underlying archive:** [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/)
- **Reported dataset licence:** [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

The raw and prepared CSVs are included for reproducibility. This independent educational and portfolio project is not affiliated with or endorsed by NASA. The dataset licence does not establish a separate licence for the project code.
