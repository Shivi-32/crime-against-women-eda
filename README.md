# Crimes Against Women in India

This notebook looks at reported crimes against women in India from 2001 to 2021. It covers state/UT comparisons, crime-category totals, yearly trends, correlation and K-Means clustering.

## Files

- `data/CrimesOnWomenData.csv` - main dataset
- `data/description.csv` - column descriptions
- `notebook/Crime_against_women_EDA.ipynb` - analysis notebook

## Run the notebook

Install the packages with:

```bash
pip install -r requirements.txt
```

Open `notebook/Crime_against_women_EDA.ipynb` in Jupyter Notebook or JupyterLab. Keep the `data` folder in the project root.

## Data notes

The dataset has 736 records and seven reported-case categories: Rape, K&A, DD, AoW, AoM, DV and WT.

For region comparisons, Telangana is combined with Andhra Pradesh, Delhi UT is excluded, and the two spellings of Dadra and Nagar Haveli are standardized. This gives 34 regions across the full period.

All 36 source rows for 2011 have zero in the AoW column. The dataset does not explain these values. To avoid treating this as a genuine drop, 2011 is left out of the 20-year region comparisons. In the yearly charts, AoW is shown as unavailable for 2011, and the total across all seven categories has a gap for that year.

The figures are reported case counts, not population-adjusted rates or measures of actual prevalence. The silhouette scores for the tested cluster counts are low, so the groups should be treated as exploratory rather than sharply separated types or risk levels.
