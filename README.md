# How-market-sentiment-Fear-Greed-relates-to-trader-behavior-and-performance

## 📌 Project Overview

This project analyzes the relationship between **market sentiment (Fear vs Greed)** and **trader performance** using trading data from Hyperliquid.

The goal is to understand how trader behavior changes under different market emotions and how it impacts profitability, risk, and consistency.

---

## 🎯 Objective

* Analyze how **market sentiment** affects:

  * Trader profitability (PnL)
  * Trading behavior
  * Risk-taking patterns
* Identify patterns that differentiate **successful vs unsuccessful traders**
* Provide **data-driven trading strategy recommendations**

---

## 📂 Dataset

The project uses two primary datasets:

1. **Trader Data**

   * Trade timestamps
   * Profit & Loss (PnL)
   * Trade size
   * Leverage
   * Trade direction (Long/Short)

2. **Market Sentiment Data**

   * Fear/Greed Index
   * Daily sentiment classification

---

## ⚙️ Data Preparation

* Converted timestamps to `datetime`
* Aggregated data at **daily level**
* Aligned trader data with sentiment data by date
* Handled missing values and inconsistencies

---

## 🧠 Feature Engineering

Key metrics created:

* Daily PnL per trader
* Win rate
* Average trade size
* Number of trades per day
* Leverage distribution
* Long/Short ratio

---

## 📈 Analysis Performed

* Correlation between sentiment and performance
* Behavioral analysis during:

  * Fear periods
  * Greed periods
* Trader segmentation based on:

  * Trade frequency
  * Position size
  * Consistency (win rate)

---

## 🔍 Key Insights

### 1. High vs Low Position Size Traders

* Larger positions → higher PnL variability (higher risk)
* Smaller positions → more stable performance

---

### 2. Frequent vs Infrequent Traders

* High-frequency traders tend to earn **lower profits**
* Low-frequency traders show **better decision-making and outcomes**

---

### 3. Consistent vs Inconsistent Traders

* Higher win-rate traders perform better overall
* Consistency is a major factor in long-term success

---

## 💡 Strategy Recommendations

### 🛑 1. Reduce Risk During Fear

* Lower position sizes
* Trade less frequently
* Focus on capital preservation

---

### ⚠️ 2. Avoid Overtrading During Greed

* Control trade frequency
* Avoid impulsive decisions driven by market hype
* Stick to planned strategies

---

### 🎯 3. Focus on Consistency

* Prioritize win rate over trade volume
* Follow disciplined trading strategies
* Avoid random or emotional trading

---

## 🧾 Summary

* Market sentiment strongly influences trader behavior
* Fear → cautious trading & lower performance
* Greed → increased activity & risk-taking
* **Best performers**: consistent, low-frequency traders

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas
* NumPy
* Matplotlib / Seaborn (if used)
* Jupyter Notebook

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/your-repo-name.git

# Navigate to project folder
cd your-repo-name

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook
```

---

## 📎 Future Improvements

* Real-time sentiment integration
* Machine learning models for prediction
* Dashboard visualization (Streamlit / Power BI)
* Trader clustering using advanced techniques

---

## 👤 Author

**Kanchan Karmakar**

---

## ⭐ If you found this useful

Give this repo a ⭐ and feel free to contribute!
