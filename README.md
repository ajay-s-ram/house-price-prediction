# Advanced House Price Prediction (EDA & Feature Engineering)

Exploratory data analysis and feature engineering on the California Housing dataset (`20,640` rows, `10` initial features, target: `median_house_value`).

## What's Currently Included
- Data loading from the `ageron/handson-ml2` `housing.csv` source and shape/schema inspection.
- Price distribution histogram with KDE and numeric feature correlation heatmap.
- Missing-value (`207` nulls in `total_bedrooms`) and duplicate (`0`) checks.
- Engineered features: `rooms_per_household`, `bedrooms_per_room`, and `population_per_household`, plus replacing `±inf` values with `NaN`.

## Quick Start
1. Clone the repository and install dependencies:
   ```bash
   pip install -r requirements.txt
