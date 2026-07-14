# Bitcoin Market Sentiment vs Trader Performance Analysis

This project explores the relationship between Bitcoin market sentiment
(Fear/Greed Index) and trader performance using historical trading data
from Hyperliquid.

## Objective

To analyze whether market sentiment (Fear, Greed, Extreme Fear, Extreme Greed,
Neutral) affects trader profitability, win rate, and trading behavior — and to
derive insights that could inform smarter trading strategies.

## Data Files

- `fear_greed_index.csv` — Daily Bitcoin Fear/Greed sentiment classification
- `historical_data.zip` — Historical trader data from Hyperliquid (zipped due
  to GitHub's 25MB file size limit; please extract before use)

## Notebook

- `Bitcoin_Sentiment_Trader_Analysis.ipynb` — Full analysis notebook, including:
  1. Loading the Data
  2. Cleaning & Merging
  3. Exploratory Data Analysis (EDA)
  4. Visualizations
  5. Key Insights & Conclusion

## Key Findings

- Trading activity is highest during Fear days, not Greed
- Win rate is highest during Extreme Greed (~89%) and lowest during Extreme Fear (~76%)
- Average trade size is largest during Fear and smallest during Extreme Greed
- Average profit per trade is highest during Extreme Greed and lowest during Extreme Fear
- Extreme sentiment states (both Fear and Greed) show more distinct performance
  patterns than moderate sentiment states

## Tools Used

- Python, Pandas, Matplotlib
- Jupyter Notebook

## Author

Kamini Uniyal
