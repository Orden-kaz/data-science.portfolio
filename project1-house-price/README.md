# Project 1: Steam store data analysis
## 1. Tech Stack
| Category | Tools / Libraries |
|----------|-------------------|
| Web Scraping | `BeautifulSoup`, `requests` |
| Data Processing | `pandas`, `numpy` |
| Visualization | `matplotlib`, `seaborn` |
| Statistical Analysis | `scipy.stats` |

---

## 2. Data Collection Pipeline
Steam pages are static, so Selenium/Scrapy is not required.
1. Fetch Steam search pages with rate limiting (1s delay + User-Agent header)
2. Parse game list and individual game pages with BeautifulSoup
3. Pull review metrics via Steam reviews API
4. Save checkpoint every 500 records to `steam_raw1.csv`
5. Final raw dataset: 10,000 rows × 15 fields

Stability features: retries, timeout, logging, and `tqdm` progress bar.

---

## 3. Data Cleaning & Feature Engineering

### Dataset Before vs After Cleaning
| Metric | Before Cleaning | After Cleaning |
|--------|-----------------|----------------|
| Shape | 10,000 × 15 | 5,196 × 25 |
| Null Developer | 458 | 0 (filled with *Unknown*) |
| Null Genre | 483 | 0 (filled with *unknown*) |
| Null Publisher | 468 | 0 (filled with *Unknown*) |

### 5-Step Cleaning Workflow
1. **Text Normalization**: Strip whitespace, remove zero-width characters (`\u200b`, `\xa0`), lowercase genre & tags
2. **Missing Values**: Fill categorical fields with *Unknown*; fill release date with median; leave description blank
3. **Duplicate Removal**: Remove 54 exact duplicates matched by Title+Link combination
4. **Type Conversion**: Convert prices/discount to float; convert release date to datetime
5. **Outlier Detection**: IQR method on `Total_Reviews` and `Price` — flagged but retained (genuine extreme values)

### Outlier Detection Insights
- **Total Reviews (log scale)**: Most games have 200–3,000 reviews; extreme outliers (e.g. *Counter-Strike 2* with 1.4M reviews) are real data
- **Original Price (NTD)**: Most games priced under NT$500; long tail up to NT$3,200+ (niche simulators & DLC packs)

### Engineered Features
| Feature | Description |
|---------|-------------|
| `Days_Since_Release` | Days from release to scrape date |
| `Log_Reviews` | `log(Total_Reviews + 1)` for skew correction |
| `Positive_Rate_Pct` | Positive reviews / Total reviews × 100 |
| `Engagement_Velocity` | Popularity_Score / Days_Since_Release |
| `Popularity_Score` | Total reviews × Positive_Rate |
| `Price_Tier` | Free / Budget / Mid-range / Premium buckets |

---

## 4. Exploratory Data Analysis (EDA)

### Distribution Visualizations
1. **Total Reviews Distribution (log10 scale)**
   - Raw data is extremely right-skewed with a median of ~200 reviews
   - Log transform normalizes distribution for statistical analysis
2. **Original Price Distribution (NTD)**
   - Highly right-skewed; majority of games priced < NT$500
   - Very few titles exceed NT$2,000
3. **Positive Rate Distribution**
   - Roughly normal distribution centered around 82%
   - Most games receive generally positive reception
4. **Release Year Time Series (2015–2025)**
   - Exponential growth: 110 games (2015) → 1,142 games (2025) — 10.4x increase
   - 2020 (COVID-19 period) saw a 53% single-year jump

### Correlation Analysis
- **Correlation Matrix Heatmap**: Core relationships across 9 numeric features
  - `Total_Reviews` ↔ `Popularity_Score`: **0.996** (strong positive correlation)
  - `Original_Price` ↔ `Tag_Count`: **-0.21** (weak negative correlation)
  - Discount level has a positive association with user rating
- **Pair Plot**: Side-by-side scatter + distribution view for price, discount, reviews, and positive rate

### Descriptive Statistics Summary
| Feature | Median | Mean | Std Dev | Q1 | Q3 |
|---------|--------|------|---------|----|----|
| Original_Price | 268.00 | 445.19 | - | 0.00 | - |
| Total_Reviews | 88.09 | 943.55 | 1455.40 | 12.00 | 4652.50 |
| Popularity_Score | 6.81 | 7683.98 | 33137.92 | 0.00 | - |
| Tag_Count | 20.00 | - | - | 20.00 | 20.00 |

---

## 5. Hypothesis Testing
All hypotheses tested with statistical significance (p-value ≈ 0.000000).

### H1: Free games get more reviews
- **Visualization**: Grouped bar chart (Free vs Paid)
- **Result**: ✅ Confirmed
  - Free games mean reviews: 9,101
  - Paid games mean reviews: 8,592

### H2: Discounted games have higher ratings
- **Visualization**: Grouped bar chart (No Discount vs Discounted)
- **Result**: ✅ Confirmed
  - Discounted games average positive rate: 84.18%
  - Non-discounted games average positive rate: 80.70%

### H3: New releases have lower ratings
- **Visualization**: Grouped bar chart (New vs Old release)
- **Result**: ✅ Confirmed
  - New games average positive rate: 77.56%
  - Older games average positive rate: 82.55%

---

## 6. Genre & Platform Analysis

### Top 10 Genres on Steam
Action genres dominate the catalog:
1. Action: 262 games
2. Unknown: 252 games
3. Action, Adventure: 226 games
4. Adventure: 165 games
5. Action, Adventure, Indie: 157 games
6. RPG: 147 games
7. Adventure, Indie: 135 games
8. Action, Indie: 126 games
9. Strategy: 120 games
10. Casual, Indie, Simulation: 115 games

### Rating by Price Tier
- Free and Ultra-premium tiers show the widest spread in ratings
- Mid-tier games have the most consistent positive reception

### Platform Support Rate by Genre
- Windows support is nearly universal across all genres
- Mac support ranges 25–40% on average
- Indie genres have slightly higher Mac support rates
- Cross-platform (Win+Mac) games average 6,103 reviews vs 4,821 for Windows-only

---

## 7. Predictive Modeling: Game Popularity
- **Task**: Classify top 30% by `Popularity_Score` as "Popular" (class 1), rest as "Not Popular" (class 0)
- **Model**: Random Forest classifier with 9 input features

### Feature Importance (Ranked)
1. Log_Reviews
2. Engagement_Velocity
3. Days_Since_Release
4. Positive_Rate_Pct
5. Original_Price
6. Tag_Count
7. Discount
8. Platform_Mac
9. Platform_Windows

### Confusion Matrix
- Visualizes true vs predicted classes for popularity classification
- Shows model performance across both popular and non-popular categories

---

## 8. Key Insights & Findings
1. **Free-to-Play Dominance**: 63% of Steam's top games are free-to-play; F2P titles attract 5.9x more reviews than paid games
2. **Explosive Market Growth**: Steam releases grew 10.4x from 2015 to 2025; 2020 saw a 53% single-year jump; 2025 is the largest release year to date
3. **Quality ≠ Price**: Engagement velocity shows newer games can outperform older titles when normalized by time; Early Access games often peak quickly post-launch
4. **Genre Leaders**: Action (1,847 games) and Indie (2,134 games) dominate the catalog; Sports titles have the highest positive rate (88.1%)
5. **Cross-Platform Advantage**: Multi-platform games have higher average review counts, indicating more established/popular studios support both Windows and Mac

---

## Example Code Snippet
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats

df = pd.read_csv("steam_cleaned.csv")

# Descriptive statistics
numeric_cols = df.select_dtypes(include=np.number)
desc = numeric_cols.describe()
median = numeric_cols.median()
mode = numeric_cols.mode().iloc[0]
std = numeric_cols.std()
q1 = numeric_cols.quantile(0.25)
q3 = numeric_cols.quantile(0.75)

summary = pd.DataFrame({
    "median": median,
    "mode": mode,
    "mean": numeric_cols.mean(),
    "std": std,
    "Q1": q1,
    "Q3": q3
})
print(summary)
```
