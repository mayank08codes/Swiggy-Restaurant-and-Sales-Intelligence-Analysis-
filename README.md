# Swiggy-Restaurant-and-Sales-Intelligence-Analysis-
Swiggy Restaurant &amp; Sales Intelligence Analysis: 197K+ orders across 28 states, 993 restaurants and 59K+ dishes, analyzed with Python (pandas, Plotly) and an interactive Power BI dashboard source of dataset is kaggle.
<div align="center">

# 🍽️ Swiggy Restaurant & Sales Intelligence Analysis

**197K+ orders · 28 states · 993 restaurants · 59K+ dishes — turned into insights.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

[🌐 Live Dashboard](https://mayank08codes.github.io/Swiggy-Restaurant-and-Sales-Intelligence-Analysis-/) · [📓 Notebook](./Swiggy_Insights_Recommendations_Clear%20(1).ipynb) · [📊 Power BI](./swigy%20dashboard.pbix)

</div>

---

## 📌 Overview
An end-to-end analysis of Swiggy order data (Jan–Aug 2025): data cleaning, exploratory analysis, KMeans segmentation of listings, an interactive Power BI report and a web dashboard summarising the findings.

## 🔢 At a glance
| Metric | Value |
|---|---|
| Order records | 197,404 |
| Total sales | ₹111.8 crore |
| States / Cities | 28 / 28 |
| Restaurants | 993 |
| Unique dishes | 59,064 |
| Average rating | 4.34 ★ |

## 🔍 Key insights
1. **Karnataka** is the top state (₹11.65 cr), driven by Bengaluru.
2. **KFC** leads restaurants (₹12.72 cr), followed by McDonald's (₹9.20 cr).
3. **Low-budget orders** generate ~89% of sales.
4. The **premium segment** has a single record, too small for conclusions.
5. **Rating count** correlates strongly with sales (r = 0.81); price (0.04) and rating (0.02) barely do.
6. **August** is the peak month (₹14.68 cr).
7. **"Recommended"** is the highest-sales category (₹22.08 cr).
8. All **not-rated** records show ₹0 sales, which is worth validating.

## 🤖 KMeans segmentation (k = 3)
| Cluster | Segment | Records | Avg rating | Avg sales |
|---|---|---|---|---|
| 1 | ⭐ Star Performers | 5,933 | 4.39 | ₹85,104 |
| 2 | 🧱 Steady Core | 168,760 | 4.46 | ₹3,105 |
| 0 | ⚠️ Hidden Risk | 22,711 | 3.44 | ₹3,924 |

## 🗂️ Repository structure
```
├── index.html                                         # Web dashboard (GitHub Pages)
├── Swiggy_Insights_Recommendations_Clear (1).ipynb    # Analysis notebook
├── swigy dashboard.pbix                               # Power BI dashboard
├── swigy for jupyter.xlsx                             # Dataset
└── README.md
```

## 🚀 Run it yourself
```bash
git clone https://github.com/mayank08codes/Swiggy-Restaurant-and-Sales-Intelligence-Analysis-.git
cd Swiggy-Restaurant-and-Sales-Intelligence-Analysis-
pip install pandas plotly seaborn matplotlib scikit-learn openpyxl jupyter
jupyter notebook
```
> The notebook uses Google Colab's upload widget. Replace it with a local `pd.read_excel('swigy for jupyter.xlsx')`.

Open `index.html` in a browser to view the dashboard locally.

## 🌐 Deploy the dashboard
Repo **Settings → Pages → Deploy from branch → `main` / root**.

## 📚 Data source
Kaggle Swiggy restaurant dataset.

## 📄 License
MIT — see [LICENSE](./LICENSE).

<div align="center">Made with ❤️ by <a href="https://github.com/mayank08codes">@mayank08codes</a></div>
