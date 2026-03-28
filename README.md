## 📊 Trading Behavior vs Market Sentiment — Summary

### 🧠 Methodology
We combined two datasets: historical trading data and the Fear & Greed Index. After cleaning (removing duplicates, handling missing values), timestamps were converted to a daily level and both datasets were merged on date.

Key features were engineered, including:
- Daily PnL per trader  
- Win rate (profitability ratio)  
- Trade frequency  
- Position size and estimated leverage  
- Long/short ratios  
- Sentiment grouping (Fear vs Greed)

We then analyzed performance and behavior across sentiment regimes and segmented traders into groups (high vs low leverage, frequent vs infrequent, consistent vs inconsistent).

---

### 📈 Key Insights

1. **Performance varies with sentiment**  
   Traders showed different profitability patterns across Fear vs Greed periods. Greed phases had higher activity but also increased losses, suggesting reduced efficiency.

2. **Risk-taking increases during Greed**  
   During Greed periods, traders used higher leverage, larger position sizes, and traded more frequently — indicating a clear “risk-on” behavior.

3. **High leverage and overtrading reduce performance**  
   High-leverage and frequent traders had lower win rates and higher downside risk, while consistent traders achieved more stable returns.

---

### 🚀 Strategy Recommendations

1. **Sentiment-Based Risk Adjustment**  
   - During **Fear**: use lower leverage and focus on consistent setups  
   - During **Greed**: reduce position size, avoid overtrading, and take profits faster  

2. **Behavior-Based Capital Allocation**  
   - Allocate more capital to **consistent traders**  
   - Limit exposure to **high-leverage and frequent traders**, especially during Greed  

---

### 💡 Conclusion  
Market sentiment strongly influences trader behavior more than skill alone. A robust approach is to dynamically adjust risk and capital allocation based on both **market conditions** and **trader behavior patterns**.