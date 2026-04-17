# PriceLabs Take-Home Assignment

## Overview
This submission analyzes the provided hotel pricing dataset (2012–2016) and answers:

- Q1. Create a visualization/chart that makes it easy to find if there are any year-over-year repeating patterns in the data.
- Q2. Identify any outliers in the data visually and programmatically.
- Q3. Estimate the hotel prices for each day in February 2022

---

## Project Files

- `analysis.ipynb` : Main Jupyter Notebook with Code, Visualizations, Reasoning and Explanations.
- `Multi-Year Price Data (Aggregate).csv` : The provided dataset for Hotel Prices (2012 - 2016)
- `requirements.txt` : Python dependencies
- `exports/`: Exported versions of the key charts for quick review without running the notebook.


---

## How to Run

1. Clone the repository / extract the .zip file of repo
2. Create a virtual environment
3. Install dependencies:

`pip install -r requirements.txt`

4. Open `analysis.ipynb` and run all cells from the top.

---

## Tools Used

- Python (3.11.9)
- pandas
- NumPy
- Plotly
- Jupyter Notebook

---

## Approach Summary

### Q1. Year-over-Year Repeating Patterns
Using normalized prices (`Price / yearly average`), the data shows clear recurring seasonal behavior. Prices tend to rise early in the year, peak around the first quarter, and remain softer through much of the later months, indicating repeatable annual demand cycles.

### Q2. Outlier Detection
Using the Monthly IQR (Interquartile Range) method, only a small number of observations were flagged as outliers. Most were upward price spikes, suggesting occasional exceptional demand events rather than widespread instability in pricing. The outliers were:

| Date       | Price | Weekday |
|------------|------:|---------|
| 2012-08-25 | 139   | Sat     |
| 2015-03-13 | 281   | Fri     |
| 2015-11-03 | 140   | Tue     |
| 2015-11-06 | 146   | Fri     |
| 2015-11-07 | 140   | Sat     |
| 2015-12-31 | 154   | Thu     |

### Q3. February 2022 Estimate

A simple **heuristic trend-seasonality approach** was used to estimate February 2022 prices. The forecast suggests higher price levels than historical Februaries while preserving a similar within-month seasonal pattern. These values should be interpreted as directional estimates rather than precise market forecasts.

---

## Notes

**2016** contains partial data, so full-year comparisons focus primarily on **2012–2015**.
The February 2022 forecast is a directional estimate based on historical patterns, not a market forecast.