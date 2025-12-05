# 📊 Strategic Pricing & Sentiment Analysis: Indian Smartphone Market

![Dashboard Screenshot](Assets/dashboard_screenshot.png)

> **[🔴 Click Here to Interact with the Live Dashboard on Tableau Public](https://public.tableau.com/app/profile/madhusudan.desai/viz/IndianMobileMarketAnalysis_17649670389550/Dashboard1?publish=yes)**

## 💼 Executive Summary

In the hyper-competitive Indian smartphone market, pricing strategy often dictates market share. This project analyzes **3,000+ mobile datasets** to determine the correlation between **Pricing Mechanics (Discounts)** and **Consumer Sentiment (Ratings)**.

The analysis reveals that contrary to the "Diminishing Returns" hypothesis, premium pricing in India (>₹80k) strongly correlates with higher customer satisfaction, while the mid-range segment shows high volatility in user experience.

---

## ❓ Problem Statement

Retailers and OEMs struggle to optimize inventory and pricing strategies due to market saturation. Key business questions addressed:

1.  **Price Elasticity:** Does aggressive discounting actually drive higher user ratings?
2.  **Market Segmentation:** Is the "Premium" segment (Apple/Samsung) justified by performance, or is it purely brand value?
3.  **Competitive Landscape:** Which brands are acting as "Loss Leaders" to capture volume?

---

## 🛠️ Data Science Methodology

### 1. Data Acquisition & Cleaning

- **Source:** Flipkart Mobile Dataset (Kaggle).
- **Preprocessing:** Handled missing values in ratings, converted currency datatypes, and standardized brand names.

### 2. Feature Engineering

To derive actionable insights, I engineered the following features:

- **`Discount Depth %`**: Calculated as `(Original_Price - Selling_Price) / Original_Price` to quantify marketing aggression.
- **`Price Bins`**: Segmented continuous price data into categorical buckets (<10k, 10k-30k, >80k) for cohort analysis.
- **`Value Score`**: A custom ratio of `Rating / Price` to identify high-value outliers.

### 3. Exploratory Data Analysis (EDA) & Visualization

- **Tool:** Tableau Desktop (2025).
- **Technique:** Used Scatter Plots for multi-variate correlation analysis (Price vs. Rating vs. Brand).
- **Validation:** Statistical findings were verified using Python (Pandas) to ensure accuracy of averages and standard deviations.

---

## 💡 Key Data Insights

### 1. The "Discount King" Strategy (Volume vs. Margin)

My analysis identified a clear divergence in brand strategy:

- **POCO** acts as the market's "Discount King," maintaining an average markdown of **14.3%** to drive volume in the budget segment.
- **Apple**, in contrast, maintains the lowest discount rate (**~3.8%**), relying entirely on Brand Equity rather than price cuts to convert customers.

### 2. Debunking the "Premium Trap"

Hypothesis testing on the _Price-to-Quality_ relationship revealed:

- **The Premium Assurance:** Phones in the **>₹80,000** price bracket achieved the highest average rating (**4.57/5.0**) with the lowest standard deviation.
- **The Mid-Range Risk:** The **₹10k–₹20k** segment showed the highest volatility in ratings, indicating a "hit-or-miss" experience for consumers.

### 3. Brand Positioning Matrix

- **Google (Pixel)** aligns strictly with the Premium segment (High Price / High Rating) with a zero-discounting strategy.
- **Realme & OPPO** occupy the "Mass Market" middle ground, using moderate discounts (~8.5%) to compete with Samsung's A-series.

---

## 🔮 Future Scope

If I were to expand this project, I would implement:

- **NLP / Sentiment Analysis:** Scrape raw text reviews to understand _why_ specific mid-range phones fail (e.g., "Battery" vs. "Camera" complaints).
- **Predictive Modeling:** Build a Linear Regression model to predict the _Listing Price_ of a new phone based on its specs (RAM, Storage, Camera).
