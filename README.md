# Trader Behavior & Market Sentiment Analysis
## Hyperliquid Trading – Web3 Data Science Assignment

**Candidate:** Salem David Gunti  
**Date:** October 23, 2025  

---

## 📂 Repository Structure

This repository follows the **standardized submission format**:

ds_SalemDavidGunti/
├── notebook_1.ipynb # Main Google Colab analysis notebook
├── notebook_2.ipynb # Optional additional analysis
├── csv_files/ # Intermediate or processed data files
│ └── *.csv
├── outputs/ # Visual outputs, charts, and graphs
│ └── *.png / *.jpg
├── ds_report.pdf # Final summarized insights and analysis
└── README.md # This file
---

## 📝 Project Overview

This project analyzes **211,218 trades** from **32 professional traders** on Hyperliquid, evaluating trader behavior in relation to **Bitcoin market sentiment** (Fear & Greed Index).  

**Objectives:**
- Quantify the effect of market sentiment on trader performance  
- Identify characteristics of top-performing traders  
- Discover temporal and behavioral patterns  
- Provide actionable, data-driven trading recommendations  

---

## 📊 Datasets

1. **Historical Trader Data (`csv_files/historical_data.csv`)**  
   - Records: 211,218 trades  
   - Metrics: Closed PnL, position size, leverage, timestamps, trade side  

2. **Market Sentiment Data (`csv_files/fear_greed_index.csv`)**  
   - Records: 2,644 daily Fear & Greed Index entries  
   - Coverage: 99.997% of trades matched to sentiment  

---

## 💻 Notebooks

- `notebook_1.ipynb`: Main analysis pipeline  
  - Data preprocessing & cleaning  
  - Feature engineering & metrics calculation  
  - Exploratory data analysis (EDA)  
  - Sentiment-performance analysis  
  - Visualization of PnL, win rates, and temporal patterns  

- `notebook_2.ipynb` (optional): Additional analysis  

**All notebooks are executed in Google Colab and shareable via links**. Ensure "Anyone with the link can view" for access.  

---

## 📊 Outputs

- Processed CSVs: `csv_files/`  
- Visualizations: `outputs/`  
  - PnL by sentiment (`pnl_by_sentiment.png`)  
  - Buy/Sell performance (`buy_sell_perf.png`)  
  - Any additional plots from EDA  
- Summary report: `ds_report.pdf`  

---

## ⚡ Key Findings (Summary)

- **Fear markets outperform Greed markets**: +27% avg PnL, +3.6% win rate  
- **Top 10% traders**: 11,067 trades, $866,603 total PnL, 44.3% win rate  
- **Optimal trading times**: Sat/Sun 7–12 UTC, Mon 11–13 UTC  
- **Risk-Reward Insights**: Positive expected value through asymmetric payoffs  

**Recommendations:**  
- Sentiment-based position sizing  
- Temporal filtering for high-probability windows  
- Consistent trading volume to reach top 25% performance  
- Disciplined risk management (stop-loss, drawdown limits)  

---

## 🔧 How to Run

1. Open `notebook_1.ipynb` in **Google Colab**  
2. Ensure the `csv_files/` folder is uploaded in Colab  
3. Run all cells sequentially to reproduce analysis and visualizations  
4. Outputs will be saved in the `outputs/` folder  

---

## 📎 References & Data Sources

- Hyperliquid Trading Dataset (internal dataset)  
- Bitcoin Fear & Greed Index: [Source URL]  
- Analysis code: [GitHub Repository Link]  
- Google Colab Notebook: [Colab Link]  

---

## 📬 Contact

**Candidate:** Salem David Gunti  
**Email:** guntisalemdavid@gmail 
**GitHub:** [https://github.com/davloper69](https://github.com/davloper69)  
**LinkedIn:** [(https://www.linkedin.com/in/salem-david-gunti-6b412325b/)]  

---

