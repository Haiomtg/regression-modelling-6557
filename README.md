# Australian Population & People — Data Analysis Dashboard

A Python data analysis portfolio project using real Australian Bureau of Statistics (ABS) data, covering data loading, cleaning, exploratory data analysis (EDA), and visualisation.

---

## Dataset

**Source:** [ABS — Economy, Industry, Population, and People (Kaggle)](https://www.kaggle.com/datasets/harryrford/abs-economy-industry-population-and-people)  
**File used:** ABS - Population and People 2016–2023.csv  
**Publisher:** Australian Bureau of Statistics  
**Coverage:** All Australian states, territories, and Statistical Areas (SA2–SA4), 2016–2023  

---

## Key Findings

- **NSW and Victoria dominate Australia's population**: NSW (8.3M) and Victoria (6.8M) together account for over 57% of Australia's total population in 2023, dwarfing smaller territories like the Northern Territory (252K) and ACT (467K).
- **Consistent population growth across all states (2018–2023)**: Every state and territory recorded year-on-year population growth, with a notable dip in Victoria in 2021 attributable to COVID-19 border restrictions reducing net migration.
- **Median age varies significantly by region**: The distribution of median age across SA2/SA3 regions is approximately bell-shaped, centred around 37–38 years, but with a right-skewed tail reflecting older populations in regional and coastal retirement communities.

---

## Project Structure

```
data-dashboard/
├── data/
│   └── population.csv          # ABS Population and People 2016–2023
├── notebooks/
│   └── analysis.ipynb          # Main Jupyter notebook (run top to bottom)
├── outputs/
│   ├── chart1_bar_population_2023.png
│   ├── chart2_line_population_trend.png
│   ├── chart3_heatmap_correlation.png
│   └── chart4_histogram_median_age.png
├── README.md
└── requirements.txt
```

---

## Charts Produced

| # | Chart Type | What It Shows |
|---|---|---|
| 1 | Bar chart | Population by Australian state/territory (2023) |
| 2 | Line chart | Population trend for each state (2018–2023) |
| 3 | Heatmap | Correlation between demographic variables |
| 4 | Histogram | Distribution of median age across all regions (2021) |

---

## How to Run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Launch Jupyter Notebook

```bash
cd notebooks
jupyter notebook analysis.ipynb
```

### 3. Run all cells

In Jupyter: **Kernel → Restart & Run All**

All 4 chart PNGs will be saved to the `outputs/` folder automatically.

---

## Libraries Used

| Library | Version | Purpose |
|---|---|---|
| pandas | 2.3.3 | Data loading, cleaning, and manipulation |
| matplotlib | 3.10.9 | Base plotting engine |
| seaborn | 0.13.2 | Styled statistical visualisations |
| jupyter | latest | Interactive notebook environment |

---

## Author

**Van Truong Hai Truyen**  
Master of Data Science Student  
University of Canberra
