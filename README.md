# Trader Performance vs Market Sentiment Analysis

## Objective
Analyze how market sentiment (Fear/Greed) affects trader behavior and performance.

---

## Dataset
1. Bitcoin Fear & Greed Index
2. Hyperliquid Historical Trader Data

---

## Methodology

### Data Preparation
- Converted timestamps to daily format
- Aggregated trader-level daily metrics:
  - Daily PnL
  - Win rate
  - Trade frequency
  - Average position size
  - Long/short ratio

### Analysis
Compared trader performance and behavior across sentiment regimes using:
- Bar charts

---

## Key Insights
1. Traders are more profitable on Greed days which indicates that bullish sentiment improves performance of the trader.
2. Trade frequency and position size both increase during Greed. This shows high risk taking behaviour.
3. High-frequency traders remain profitable in Greed markets.
---

## Strategy Recommendations

- Reduce position size and trading frequency during Fear periods.
- Use momentum-based strategies during Greed periods.

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebook/DS_Project.ipynb