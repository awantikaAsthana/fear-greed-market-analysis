
# Market Sentiment Analysis (Fear vs Greed)

This project analyzes how market sentiment (Fear vs Greed) affects trading performance and trader behavior using real trade data.

---

## 📊 Objective

To understand:
- Does sentiment affect PnL?
- Do traders behave differently in Fear vs Greed?
- Is there any edge in using sentiment as a signal?

---

## 📁 Dataset

The dataset contains:
- Trade-level data (PnL, size, coin, direction)
- Trader information (account)
- Market sentiment classification (Fear / Greed)
- Fear & Greed index values

---

## 🔍 Key Analysis

- PnL comparison: Fear vs Greed
- Win rate, avg profit/loss breakdown
- Trader-level performance comparison
- Contrarian vs trend-following strategies
- Sentiment flip (regime change) analysis
- Correlation and statistical testing (Spearman, Mann-Whitney, t-test)

---

## 🧠 Key Insights

- Sentiment does **not predict individual trades**, but affects overall performance  
- Traders perform differently in Fear vs Greed regimes  
- Contrarian trading shows better per-trade edge  
- Sentiment flips (Fear ↔ Greed) offer high opportunity  
- Behavior remains mostly stable → market conditions drive results  
- Effect size is small per trade but significant over many trades  

---

## ⚙️ Tech Stack

- Python  
- Pandas  
- NumPy  
- SciPy  

---

## 🚀 How to Run

1. Clone the repo  
2. Install dependencies  
   ```bash
   pip install pandas numpy scipy
3. Run the analysis script or notebook

--------------------------------------------------

## CONCLUSION

Sentiment works better as a regime filter, not a direct signal.
Small edges become meaningful when applied over many trades.

--------------------------------------------------

## FUTURE WORK

- Add ML models
- Time-based analysis
- Strategy backtesting
