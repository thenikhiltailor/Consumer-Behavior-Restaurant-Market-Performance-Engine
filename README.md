# Consumer Behavior & Restaurant Market Performance Engine

A comprehensive exploratory data analysis (EDA) and cleaning pipeline built in Python to evaluate restaurant market demographics, customer voting behavior, and consumer spending patterns using high-volume platform data.

## 📊 Business Case & Operational Focus
In highly competitive hospitality and food-delivery markets, understanding what drives customer engagement, ordering preferences, and ratings is critical for restaurant scaling. This project processes raw restaurant logistics data, isolates missing fields, sanitizes unformatted user reviews, and structures multi-variable visualizations to reveal key drivers of consumer demand.

## 🛠️ Tech Stack & Core Operations
* **Data Processing & Restructuring:** `Pandas` (Missing value identification, custom element mapping, advanced grouping, and multi-index pivot tables)
* **Visual Intelligence:** `Seaborn` & `Matplotlib` (Categorical counting, line trends, frequency distributions, box-and-whisker distributions, and annotated matrix heatmaps)

## ⚡ Key Architecture & Features
1. **Data Integrity Audit:** Deploys systematic validation checks using `.isnull().sum()` to isolate missing transactional and service values across the dataset.
2. **String Parsing & Feature Standardization:** Implements a custom string-splitting and float-conversion mapping function (`.apply()`) to strip unformatted platform rating strings (e.g., `4.1/5` to `4.1`) into standardized mathematical variables.
3. **Engagement Aggregation Mapping:** Groups customer interaction logs across business types using a dual-step `.groupby()` and table conversion workflow to plot total user voting metrics.
4. **Multi-Variable Matrix Engineering:** Constructs an advanced matrix grid (`.pivot_table()`) with zero-value padding (`fill_value=0`) to isolate order-type sizing against digital delivery preferences.

## 📈 Dashboard Insights & Visualizations Included
* **Category Volume Distribution:** A Seaborn categorical frequency chart broken down by restaurant classification.
* **Category v/s Vote Trajectory:** A marked Matplotlib trend graph tracking total audience engagement loops against restaurant formats.
* **Rating Density Histogram:** A 5-bin frequency interval distribution tracking overall consumer rating spreads.
* **Couple Spending Footprint:** An uncrowded spending-frequency analysis evaluating average price metrics for two-person dining.
* **Order Mode Variant Analysis:** A box-and-whisker plot mapping rating spreads, density medians, and quality variations across online-ordering channels versus walk-ins.
* **Operational Density Heatmap:** A fully annotated (`annot=True`), color-mapped, whole-integer (`fmt='d'`) matrix displaying exactly where order volumes concentrate across dining styles and delivery preferences.
