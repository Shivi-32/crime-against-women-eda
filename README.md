# Crimes Against Women in India (2001–2021)

This project is an exploratory analysis of reported crimes against women across Indian states and union territories from 2001 to 2021. I used the dataset to compare regions, look at the breakdown across crime categories, and see how the reported numbers changed over time.

The work is done in a Jupyter notebook using Python. It focuses on exploring the data and visualising patterns; it does not try to predict crime or explain the reasons behind changes.

## Project files

```text
Crime-Against-Women-EDA/
├── data/
│   ├── CrimesOnWomenData.csv
│   └── description.csv
├── notebook/
│   └── Crime_against_women_EDA.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

- `CrimesOnWomenData.csv` contains the state/UT, year and reported case counts.
- `description.csv` gives the column descriptions.
- `Crime_against_women_EDA.ipynb` contains the cleaning, analysis and visualisations.

## What is covered in the notebook

I started by checking the dataset, cleaning the column names and state/UT labels, converting the year and case columns to numeric values, and checking for missing values, duplicate region-year rows and negative counts.

The analysis then looks at:

- Total reported cases by region and the ten regions with the highest totals.
- The region with the highest reported count in each crime category.
- Overall totals and percentage share for each category.
- Heatmaps showing reported counts and the mix of categories within each region.
- Year-wise trends for each category, along with category shares and changes compared with 2001.
- The five regions with the highest cumulative totals and how their reported counts change over time.
- Spearman correlation between category counts and variation in log-ratios between categories.
- K-Means clustering based on crime-category composition, with silhouette scores used to compare cluster counts from 2 to 6. PCA is used to show the clusters in two dimensions.

The seven categories in the dataset are Rape, K&A (Kidnap and Assault), DD (Dowry Deaths), AoW (Assault against women), AoM (Assault against modesty of women), DV (Domestic violence) and WT (Women Trafficking).

## A note about the data

The original file has 736 rows. The number of state/UT entries changes over the years, so I made a consistent 34-region dataset for comparisons. Telangana is combined with Andhra Pradesh, Delhi UT is excluded, and different spellings of Dadra and Nagar Haveli are standardised. This is a practical choice for this analysis, not a claim that historical boundaries or reporting arrangements were identical.

There is also an issue with the AoW column in 2011: all 34 regions in the harmonised data have a value of zero. The dataset does not explain why. I have not treated this as evidence that there were no cases. The 2011 records are left out of cumulative region-level comparisons. In the year-wise charts, AoW is shown as unavailable for 2011; the overall total and category-share calculations that require all seven categories also have a gap for that year.

All values are reported case counts. They are not adjusted for population and should not be read as crime rates or as a measure of actual prevalence. Differences in population, reporting and classification may affect comparisons. Correlation does not show cause and effect, and the clustering is exploratory. The best silhouette score among the tested cluster counts is modest, so the groups should not be treated as clear risk categories.

## Running the notebook

1. Download or clone this repository.
2. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `notebook/Crime_against_women_EDA.ipynb` in Jupyter Notebook, JupyterLab or Google Colab.
4. Keep the `data` folder in the project root so the notebook can find both CSV files.

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.
