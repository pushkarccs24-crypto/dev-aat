# Effectiveness of Sustainable Energy Consumption: India vs Germany (2000–2025)

DEV AAT project (23CS5PCDEV), B. M. S. College of Engineering. An exploratory data analysis of how effectively India (developing)
and Germany (developed) have shifted toward sustainable energy, measured on four dimensions: clean-energy uptake (SDG 7.2),
energy efficiency (SDG 7.3), decoupling of CO₂ from GDP (SDG 8.4, 13.2) and access (SDG 7.1).

## Files

| File | What it is |
|---|---|
| `DEV_AAT_India_vs_Germany_EDA.ipynb` | Executed notebook: loading, preprocessing, statistics, 13 figures, interpretations, findings |
| `india_germany_energy_annual_2000_2025.csv` | Working dataset: 52 yearly rows × 30 attributes (2025 rows provisional) |
| `india_germany_energy_annual_CLEANED.csv` | Output of preprocessing: derived features, eras, bins, imputed columns with flags |
| `india_germany_quarterly_combined_ORIGINAL.csv` | Original dataset, kept unchanged (120 of its 162 rows are interpolated quarters) |
| `outlook_2026_projections.csv` | IMF October 2026 GDP growth projections, kept separate from observed data |
| `figures/` | All figures as PNG (200 dpi) for the slides |

## How to run

Open the notebook in Jupyter or Google Colab, upload the CSV files into the same folder, and run all cells.
Requires `pandas numpy scipy matplotlib seaborn`.

## Data sources

- World Bank World Development Indicators (access, clean cooking, renewable share of final energy, energy intensity, GDP)
- Our World in Data energy-data (Energy Institute Statistical Review, Ember): electricity by source, primary energy
- Our World in Data co2-data (Global Carbon Project): CO₂ emissions
- IRENA via Our World in Data: renewable capacity per capita
- IMF World Economic Outlook, October 2026: 2026 projections only
