# Bike-Rental-Demand
Bike Rental Demand Trend
# Bike Rental Demand – Applied Statistical Investigation

R analysis in Google Colab using the UCI Bike Sharing dataset (daily data, 2011–2012).

## Run the analysis
1. Open `Bike_Rental_Demand_Documented.ipynb` in Google Colab using an R runtime.
2. Run all cells from top to bottom. Internet access is required for package installation and dataset download.
3. The notebook creates `results/` and `Bike_Rental_Project_Results.zip`.

Packages: ggplot2, dplyr, tidyr, car, corrplot, lmtest, sandwich, broom, effectsize. The original R version and package versions are recorded in `results/Complete_Statistical_Results.txt`.

## Contents
- Documented notebook: original R code and saved outputs, with explanatory Markdown.
- `results/`: 14 figures, 14 CSV tables, cleaned data, predictions and consolidated statistical output.

## Main findings
Seasonal and monthly differences are significant; working-day inference depends on specification; temperature has a positive, curved association with demand. The selected quadratic weather-and-calendar model has training R² 0.8636 and test R² 0.6682. Results are observational and subject to residual dependence and other limitations.

## Data source
Fanaee-T, H. (2013). Bike Sharing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894
Dataset page: https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
