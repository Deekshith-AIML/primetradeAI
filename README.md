# Trader Performance vs Market Sentiment Analysis
## Data Science Intern Assignment — Primetrade.ai

**Objective:** Analyze how Bitcoin market sentiment (Fear/Greed Index) relates to trader behavior and profitability on Hyperliquid.

---

## Project Structure

```
ITNSL/
├── data/
│   ├── fear_greed_index.csv          # Bitcoin Fear/Greed Index daily classification
│   └── historical_data.csv            # Hyperliquid trader transaction data
├── notebooks/
│   ├── trader_sentiment_analysis.ipynb     # Main analysis notebook
│   ├── trader_segments.csv                 # Trader segmentation results
│   └── final_trader_analysis.csv           # Summary metrics
├── README.md                          # This file
└── SUBMISSION_SUMMARY.md              # Key findings & recommendations
```

---

## How to Run

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab
- Required packages (auto-installed): pandas, numpy, matplotlib, seaborn, scikit-learn

### Setup

1. **Extract/clone the repository** to your local machine

2. **Navigate to the project directory:**
   ```bash
   cd ITNSL
   ```

3. **Install dependencies (optional if using existing environment):**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. **Start Jupyter:**
   ```bash
   jupyter notebook
   ```

5. **Open the analysis notebook:**
   - Open `notebooks/trader_sentiment_analysis.ipynb` in Jupyter
   - Run cells sequentially from top to bottom (**Cell → Run All**)

### Expected Execution Time
- **Full notebook execution:** ~5–10 minutes on standard hardware
- **Outputs:** 7 visualization charts saved to the `notebooks/` directory

---

## Notebook Overview

### Part A — Data Preparation (Cells 1–11)
- Load and inspect both datasets
- Clean columns, parse timestamps, handle missing values
- Merge Fear/Greed Index with trader data by date
- Engineer key metrics: leverage, win rate, daily PnL, long/short ratio
- **Output:** Cleaned `df`, `merged`, `daily`, and `trader` dataframes

### Part B — Analysis & Visualization (Cells 12–24)
1. **Performance Metrics** (Cell 12)
   - Avg closed PnL, win rate, trade count by sentiment
   - [Chart: `chart2_pnl_winrate_sentiment.png`]

2. **Behavioral Shifts** (Cell 13)
   - Avg leverage, long ratio, position size by sentiment
   - [Chart: `chart3_behavior_sentiment.png`]

3. **Trader Segment Analysis** (Cell 14)
   - Leverage, frequency, and performance segments
   - 2×2 grid showing PnL, win rate, and trader distribution
   - [Chart: `chart4_segments.png`]

4. **Cumulative PnL & Drawdown** (Cell 15)
   - Time-series cumulative PnL with Fear/Greed day shading
   - Drawdown proxy (peak-to-trough)
   - [Chart: `chart5_cumulative_drawdown.png`]

5. **Asset × Sentiment Heatmap** (Cell 16)
   - Avg closed PnL by crypto asset and sentiment
   - [Chart: `chart6_heatmap_sentiment_coin.png`]

### Part C — Strategy Recommendations (Part C Section)
- **Strategy 1:** Leverage Discipline on Fear Days
- **Strategy 2:** Directional Asymmetry on Extreme Sentiment
- **Bonus Heuristic:** Universal Sentiment Gate (risk/reward table)

### Bonus — Predictive Model (Cell 17)
- Random Forest classifier predicts next-day PnL direction
- **Accuracy:** 78.2% on test set (baseline: 50%)
- Feature importances: prior PnL, Fear/Greed value, win rate
- [Chart: `chart7_feature_importance.png`]

---

## Key Findings

| Metric | Fear Days | Greed Days | Neutral Days |
|--------|-----------|-----------|--------------|
| **Avg Closed PnL/trade** | $253 | $192 | $93 |
| **Win Rate** | 84.9% | 87.1% | 84.6% |
| **Avg Leverage** | 24.0x | 28.4x | 29.7x |
| **Long Ratio** | 52.3% | 41.8% | 49.1% |
| **Avg Position Size** | $5,511 | $4,450 | $6,469 |

### Insights
1. **Fear days yield highest avg PnL despite lower leverage** — traders are more disciplined
2. **High-leverage traders underperform in all regimes** — risk is the limiting factor
3. **Frequent + mid-leverage traders are most resilient** — balanced approach works best
4. **Extreme Greed shows crowded long positioning** — mean-reversion setup
5. **Next-day PnL is predictable** — sentiment + behavior features matter

---

## Output Files

All charts are saved to the `notebooks/` directory:
- `chart2_pnl_winrate_sentiment.png` — Performance overview by sentiment
- `chart3_behavior_sentiment.png` — Trader behavior shifts
- `chart4_segments.png` — Segment performance breakdown
- `chart5_cumulative_drawdown.png` — Time-series PnL and drawdown
- `chart6_heatmap_sentiment_coin.png` — Asset × sentiment heatmap
- `chart7_feature_importance.png` — Predictive model feature importance

Segmentation results:
- `trader_segments.csv` — Trader-level metrics and segments
- `final_trader_analysis.csv` — Daily aggregates and sentiment labels

---

## Reproducibility

- **Random seed:** Set to 42 in all models (scikit-learn)
- **Date alignment:** Trades merged to daily Fear/Greed index
- **PnL definition:** Only closing trades (`closed_pnl ≠ 0`) used for win rate / PnL metrics
- **Missing sentiment:** ~54.7% of trades lack Fear/Greed classification (pre-index period); handled as 'Neutral'

---

## Contact & Submission

**To submit:** Email this repository link to:
- sonika@primetrade.ai
- joydip@anything.ai
- chetan@primetrade.ai
- sonika@bajarangs.com

**Subject:** Junior Data Scientist – Trader Behavior Insights

**Files required:**
- This README.md
- `notebooks/trader_sentiment_analysis.ipynb` (runnable notebook)
- `SUBMISSION_SUMMARY.md` (one-page write-up of findings)
- All output charts (auto-generated)

---

## Notes

- The notebook uses GitHub-style dark theme colors for all plots (#0d1117, #161b22, etc.)
- All numerical outputs are rounded to 2–3 decimal places for clarity
- Leverage is calculated as `|start_position| / size_usd`, clipped to [1, 100]
- Win rate is defined as `(closed_pnl > 0) / count_closing_trades`

---

*Last updated: March 29, 2026*
*Notebook author: Data Science Candidate*
*Assignment: Primetrade.ai Data Science / Analytics Intern — Round 0*
