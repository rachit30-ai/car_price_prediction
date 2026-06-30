# Car Price Prediction - EDA Capstone

## Dataset
This project uses the CAR DETAILS FROM CAR DEKHO dataset.

The dataset contains:
- Year
- Selling Price
- KM Driven
- Fuel Type
- Seller Type
- Transmission
- Owner

## Data Cleaning
- Checked missing values
- Removed/imputed missing values
- Saved the cleaned dataset as `cleaned_data.csv`

## Exploratory Data Analysis
Performed:
- Null percentage analysis
- Histogram
- Box Plot
- Scatter Plot
- Correlation Heatmap
- Count Plot

## Skewness Analysis
Calculated skewness for numerical columns and compared mean and median for the most skewed columns.

## Correlation Analysis
Computed Pearson and Spearman correlation matrices and compared their differences.

## Fuel Type Analysis
Grouped the data by fuel type and calculated mean, standard deviation, and count.

### Findings
- Diesel has the highest average selling price.
- Diesel also has the highest standard deviation.
- Mean ratio ≈ 3.99, indicating fuel type has predictive value.

## Files
- car_price_prediction_capstone3.ipynb
- cleaned_data.csv
- README.md
