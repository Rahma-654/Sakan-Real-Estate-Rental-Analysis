# Sakan-Real-Estate-Rental-Analysis
Cairo rental market analysis using Python, Pandas, NumPy, Matplotlib, Seaborn, and Plotly.

## Project Overview
Sakan is a data analysis project focused on understanding Cairo's residential rental market. It examines rental price patterns, district-level differences, property characteristics, and month-over-month market momentum to support expansion planning for early 2027.

## Business Objectives
- Identify districts with the highest median monthly rent and median price per square meter.
- Explore how rent varies by property size, number of rooms, and furnishing status.
- Examine month-over-month changes in district-level median rents.
- Assess data quality and document the effects of cleaning decisions.
- Visualize rental listings geographically.

## Tools & Technologies
- Python, Pandas, NumPy
- Matplotlib, Seaborn, Plotly
- Google Colab / Jupyter Notebook

## Workflow
1. Load rental listings and district metadata.
2. Inspect and clean missing values, duplicates, data types, and inconsistent categories.
3. Standardize district and furnishing labels.
4. Filter invalid rental prices and outliers using the IQR method.
5. Merge district-level metadata with rental listings.
6. Engineer `price_per_sqm`, `size_band`, and `month`.
7. Analyze district rents, property characteristics, and month-over-month trends.
8. Create static charts and an interactive geographic map.

## Deliverables
- `exploratory_analysis.ipynb` – Executable analysis notebook.
- `cleaned_rental_data.csv` – Cleaned and enriched rental dataset.
- `charts/` – Six high-resolution static visualizations.
- `interactive_map.html` – Interactive Plotly map (if included in the project package).
- `Sakan_Data_Story.pdf` – Business-focused findings and recommendations.

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the required source CSV files.
3. Run the notebook cells in order.
4. Open the exported HTML map in a web browser.

## Notes
The PDF and charts in this package were generated from the supplied `cleaned_rental_data.csv` file. The month-over-month analysis excludes records with missing listing dates/months. The interactive map can only plot records with valid latitude and longitude.

## Business Value
The analysis helps compare rental markets across Cairo districts, understand price differences by property characteristics, and identify areas that may warrant further market investigation.

**Project:** Sakan – Cairo Real Estate Rental Market Analysis
