# Metropolitan Real Estate Insights & Market Anomaly Profiler

An end-to-end analytical data pipeline designed to parse, clean, and run exploratory profiling over real estate transaction structures within major metropolitan sectors of Hyderabad, India. The core engine applies automated statistical screening to discover high-value "market anomalies"—properties priced significantly below local neighborhood baselines despite maintaining rigorous security profiles.

## 🚀 Key Business Objectives
* **Data Cleansing Gauntlet:** Tracked down and repaired data flaws where unentered properties defaulted to static numerical flags (`9`) rather than standard database Null entries.
* **Outlier Filtering:** Managed pricing volatility using Interquartile Range (IQR) sorting to discard extreme market outliers.
* **Feature Engineering:** Calculated customized data parameters (`Price_per_SqFt`, `Price_Millions`) to accurately standardize comparisons across varied spatial boundaries.
* **Algorithmic Asset Sourcing:** Constructed a data-filtering layout to uncover undervalued listings priced 15% below regional averages while retaining premium infrastructure assets.

---

## 📂 Project Architecture
```text
├── data/
│   └── Hyderabad.csv          # Raw multi-feature property dataset
├── notebooks/
│   └── property_market_eda.ipynb  # Complete interactive data analysis pipeline
└── README.md                  # Professional project overview and summary