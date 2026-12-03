# Used Car Price Analysis

This [Jupyter notebook](used-car-price-analysis.ipynb) explores which vehicle characteristics are associated with used-car selling prices. It starts with 15,411 records and retains 13,873 after removing duplicates and filtering selling-price outliers.

## Findings

The five highest-ranked features using SelectKBest were maximum power, engine size, vehicle age, fuel type, and transmission type. Maximum power had a positive correlation with selling price (r = 0.63), while vehicle age had a negative correlation (r = -0.52) after cleaning and transformation. These are exploratory associations.

## Running the notebook

1. Install dependencies with `python -m pip install pandas numpy matplotlib seaborn scikit-learn notebook`.
2. Place your copy of `car_price_dataset.csv` next to the notebook. The CSV is required to rerun the code. The notebook includes saved charts and results for viewing on GitHub.
3. Start Jupyter with `python -m notebook`, open `used-car-price-analysis.ipynb`, and select **Run All Cells**.
