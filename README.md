# EV Analytics Dashboard Project

## Project Overview
This project presents an end-to-end Electric Vehicle analytics workflow, from data cleaning to interactive dashboarding.

The analysis was performed using Python for ETL and exploratory analysis, and Tableau for dashboard development. The goal is to deliver actionable insights on EV adoption trends, vehicle mix, and eligibility patterns.

## Dashboard Highlights
The Tableau dashboard includes:
- KPI cards: Total Vehicles, Average Electric Range, Total BEV, Total PHEV, and share percentages
- Trend view: Vehicles by Model Year
- Geographic view: Vehicles by State
- Brand analysis: Top 8 EV Makes
- Policy lens: CAFV Eligibility distribution
- Model performance: Top Models and contribution share

## Tableau Public Dashboard
Live dashboard link:

[EV Data Analysis Dashboard on Tableau Public](https://public.tableau.com/views/EVdataAnalysis_17768992278050/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Dashboard Screenshot
![EV Dashboard Overview](screenshots/overview.png)

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebooks
- Tableau

## Data Pipeline Summary
1. Extraction
   - Loaded raw EV data from CSV
   - Inspected schema, shape, and datatypes
2. Cleaning
   - Removed duplicate records
   - Handled missing values
   - Standardized key categorical fields
   - Created BEV and PHEV indicator columns
3. EDA
   - Built trend, category, and distribution analyses
   - Generated business insights for dashboard storytelling
4. Final Dataset Preparation
   - Produced cleaned dataset for dashboard use

## Project Structure
- data
  - raw
  - processed
    - clean_ev_data.csv
- notebooks
  - 01_extraction.ipynb
  - 02_cleaning.ipynb
  - 03_eda.ipynb
  - 04_statistical_analysis.ipynb
  - 05_final_load_prep.ipynb
- screenshots
  - overview.png
- tableau
  - EVdataAnalysis_17768992278050.twbx
- reports
  - figures
- docs

## How to Use
1. Open the notebooks in sequence from 01 to 05.
2. Run all cells to reproduce data cleaning and analysis.
3. Use data/processed/clean_ev_data.csv as the primary prepared dataset.
4. Open the Tableau workbook in the tableau folder or use the Tableau Public link.

## Author
Created as a portfolio-ready EV analytics project demonstrating data preparation, analysis, and business dashboarding.
