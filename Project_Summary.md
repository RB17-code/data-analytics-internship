# Project Summary

## Overview

This project analyzes historical cryptocurrency trading data together with the Crypto Fear & Greed Index to understand how overall market sentiment influences trader performance and behavior. The objective was to investigate whether traders perform differently under various market conditions and identify patterns that can support better trading decisions.

---

## Methodology

The project was implemented using Python in a Jupyter Notebook with the Pandas, NumPy, and Matplotlib libraries.

The workflow consisted of the following steps:

1. Loading of both datasets (`historical_data.csv` and `fear_greed_index.csv`).
2. Performing initial data exploration by checking the number of rows and columns, missing values, and duplicate records.
3. Converting timestamp columns into datetime format and extracted the date component to ensure both datasets could be aligned correctly.
4. Merging the historical trading dataset with the Fear & Greed Index using the common **Date** field.
5. Generated analytical metrics including:
   - Daily Profit and Loss (PnL)
   - Number of trades per day
   - Average trade size
   - Win rate
   - Trading activity based on market sentiment
6. Created visualizations to compare trader performance and behavior across different market sentiment categories.
7. Segmented traders based on trading frequency, average trade size, and win rate to better understand different trader profiles.

---

## Key Findings

The analysis produced several interesting observations:

- **Average trader profitability was highest during Extreme Greed periods**, indicating that traders generally achieved better returns when market sentiment was highly optimistic.

- **Fear periods recorded the highest number of trades**, suggesting that market uncertainty encourages greater trading activity as participants react to price movements.

- **The average trade size was largest during Fear periods**, implying that traders often commit larger capital during uncertain markets, possibly to average positions or exploit expected price reversals.

- The trader segmentation analysis also highlighted clear differences between frequent and infrequent traders as well as between consistent and inconsistent winners, demonstrating that trading behavior varies significantly across market participants.

---

## Strategy Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Apply disciplined profit-taking during Extreme Greed periods.**
   Since profitability tends to be highest when market sentiment is extremely positive, traders should secure gains while avoiding excessive risk-taking driven by market optimism.

2. **Adopt stricter risk management during Fear periods.**
   Although trading activity and average trade sizes increase during Fear, these conditions also introduce greater uncertainty. Using controlled position sizes and predefined stop-loss strategies may help reduce downside risk.

---

## Conclusion

This project demonstrates how combining historical trading records with market sentiment indicators can provide valuable insights into trader behavior. Rather than relying only on price data, incorporating sentiment analysis enables a deeper understanding of market dynamics and supports more informed trading decisions. The workflow also highlights the importance of data cleaning, feature engineering, exploratory data analysis, and visualization in transforming raw data into actionable business insights.
