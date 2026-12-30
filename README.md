# OIBSIP — Data Analytics Internship Projects

**Oasis Infobyte Internship Program (OIBSIP) · Data Analytics Track**
**Author:** Rustam Roziev · [GitHub](https://github.com/Rustam4262)

This repository holds my project submissions for the Oasis Infobyte Data Analytics internship. Each project is a complete, reproducible analysis in Python and Jupyter Notebook. Every project folder includes the raw and processed data, the notebook, exported charts and its own README with findings and recommendations.

---

## Projects

| # | Task | Project | Highlights | Status |
|---|---|---|---|---|
| 1 | Level 1 · Task 1 | [**EDA on Retail Sales Data**](DataAnalytics-L1-EDARetailSales/) | 112K transactions, 6 countries, 2011–2016. Found duplicates, truncated extracts and a replicated data block before analysis. Bikes drive 72% of revenue; accessories carry the highest margin (58.6%) | ✅ Completed |
| 2 | Level 1 · Task 3 | [**Data Cleaning — NYC Airbnb**](DataAnalytics-L1-DataCleaning/) | 48,895 listings cleaned with a justified decision for every issue. Structural missingness identified, IQR combined with business logic, before/after audit (10,089 → 0 missing values) | ✅ Completed |
| 3 | Level 2 · Task 3 | **Fraud Detection** | Imbalanced classification on credit-card transactions | 🔄 In progress |

---

## Skills Demonstrated

- **Data quality & cleaning:** profiling, duplicate detection, structural vs random missingness, outlier handling (IQR, percentile capping), type correction, audit trails
- **Exploratory analysis:** time series and seasonality, customer segmentation by demographics, product and category performance, correlation analysis
- **Business thinking:** turning findings into specific, measurable recommendations
- **Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, Git & GitHub

---

## Repository Structure

```
OIBSIP/
├── DataAnalytics-L1-EDARetailSales/   # Task 1 — EDA on Retail Sales Data
├── DataAnalytics-L1-DataCleaning/     # Task 2 — Data Cleaning (NYC Airbnb)
└── README.md                          # this file
```

Each project folder follows the same layout: `data/raw`, `data/processed`, `notebooks`, `outputs/charts`, `requirements.txt` and `README.md`.

---

## How to Run

```bash
git clone https://github.com/Rustam4262/OIBSIP.git
cd OIBSIP/<project-folder>
pip install -r requirements.txt
jupyter notebook
```

---

## About Me

Business & Systems Analyst with experience in banking (Uzbekistan), moving into data analytics. Background in Accounting and Finance, with a focus on financial data, compliance and fintech.

*#oasisinfobyte*
