# Data Analytics Internship Project

## Objective
This project analyzes historical cryptocurrency trading data along with the Fear & Greed Index to understand how market sentiment influences trader behavior and performance.

## Dataset
- historical_data.csv
- fear_greed_index.csv

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Methodology
1. Loaded and explored both datasets.
2. Checked missing values and duplicates.
3. Converted timestamps to datetime format.
4. Aligned both datasets using the Date column.
5. Merged the datasets.
6. Calculated key metrics:
   - Daily PnL
   - Number of trades
   - Average trade size
   - Win rate
7. Analyzed trader behavior under different market sentiments.
8. Visualized results using bar charts.

## Key Insights
- Average Closed PnL was highest during - Extreme Greed.
- Fear periods had the highest trading activity.
- Average trade size was largest during Fear periods.

## Strategy Recommendations
- Apply disciplined profit-taking during Extreme Greed periods.
- Use stricter risk management during Fear periods because traders tend to place larger trades.

## How to Run
1. Clone the repository.
2. Install the required packages:
pip install pandas numpy matplotlib jupyter
3. Open `Analysis.ipynb`.
4. Run all cells from top to bottom.

## Author
**Rishav Bairagi**
