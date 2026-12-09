# Crimes Against Women in India (2001–2021)

I made this project to explore the reported cases of crimes against women across states and union territories in India from 2001 to 2021. I wanted to get a better picture of how the reported numbers changed over time, how the seven crime categories compare, and how the patterns differ between regions.

This is an exploratory data analysis project. I used Python to clean the dataset, compare reported case counts and create visualisations. I have not built a prediction model, and the analysis does not try to explain why the numbers changed.

## Project structure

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

`CrimesOnWomenData.csv` contains the region, year and reported case counts. `description.csv` contains the descriptions of the dataset columns. The notebook includes the data cleaning, analysis and charts.

## What I explored

I started by checking the dataset and cleaning it for analysis. This included removing the extra index column, standardising state and union territory names, converting the year and crime columns to numeric values, and checking for missing values, duplicate region-year records and negative counts.

After cleaning, I looked at:

- Total reported cases by region, including the ten regions with the highest totals.
- The highest reported count in each of the seven crime categories.
- The total and percentage share of each crime category.
- Heatmaps to compare reported counts and the category mix across regions.
- Year-wise changes in reported cases and the share of each category over time.
- Changes in each category compared with its 2001 value.
- The yearly trends for the five regions with the highest cumulative totals.
- Spearman correlation between crime-category counts, along with variation in log-ratios between categories.
- K-Means clustering based on crime-category composition. I compared cluster counts from 2 to 6 using silhouette scores and used PCA to visualise the groups in two dimensions.

The seven categories in the dataset are Rape, K&A (Kidnap and Assault), DD (Dowry Deaths), AoW (Assault against women), AoM (Assault against modesty of women), DV (Domestic violence) and WT (Women Trafficking). I kept the category labels used in the supplied dataset.

## Data notes and limitations

The original dataset contains 736 rows. The number and naming of regions are not consistent throughout the period, so I prepared a common set of 34 regions for comparisons across all years. For this, I combined Telangana with Andhra Pradesh, excluded Delhi UT, and standardised the different spellings of Dadra and Nagar Haveli. This makes the regional comparisons more consistent, but it is an analytical choice and does not mean that historical boundaries or reporting arrangements were identical.

I also found an issue with the AoW column in 2011: all 34 regions in the harmonised dataset have a value of zero. The dataset does not explain these values, so I have not treated them as proof that no cases occurred. I left 2011 out of analyses that combine multiple years into cumulative regional comparisons, such as regional rankings, correlation and clustering. For the year-wise charts, I marked AoW as unavailable for 2011. The total and category-share calculations that need all seven categories are also left blank for that year.

A few points are important when reading the results:

- These are reported case counts, not population-adjusted rates. A region with more reported cases cannot automatically be described as less safe or as having a higher crime rate.
- Differences in population, reporting practices and classification may affect comparisons between regions and years.
- Correlation shows association, not cause and effect.
- The clusters are only an exploratory way to group regions with similar category compositions. They should not be treated as risk labels, especially because the separation between groups is limited.

## Running the notebook

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook notebook/Crime_against_women_EDA.ipynb
   ```

5. Keep both CSV files inside the `data` folder. The notebook checks the usual project and Colab locations for the files.

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.
