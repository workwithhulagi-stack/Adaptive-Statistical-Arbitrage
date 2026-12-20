# Adaptive-Statistical-Arbitrage
Adaptive Statistical Arbitrage: Cointegration-Based Pairs Trading with Kalman-Filtered Hedge Ratios
an two related stocks temporarily drift apart and then move closer again? This project tests the idea by pairing stocks within the same sector, estimating their changing relationship and trading unusually large gaps.

<img width="1200" height="330" alt="image" src="https://github.com/user-attachments/assets/0c524d19-2605-4162-922f-ecefa9e904b2" />


## Approach

The notebook considers 20 stocks across energy, banking, consumer staples and utilities. It uses data before 2022 to select candidate pairs, then evaluates them separately on data from 2022 onward.

Cointegration tests screen for pairs whose price levels tend to stay linked. A half-life filter checks whether a gap may close on a useful timescale. A Kalman filter updates the hedge ratio as the relationship changes. Z-score rules enter trades when the gap is unusual, exit as it returns toward normal, and stop out if it becomes extreme. Trading costs are charged on both legs.

## Run the notebook

Open the notebook in Jupyter or Google Colab. Install `yfinance`, `numpy`, `pandas`, `matplotlib` and `statsmodels` if needed. Running it downloads market data, so internet access is required.

## Limitations

This is an educational starter notebook; its write-up includes TODOs. Relationships between stocks can break, and some apparently strong pairs may be lucky selections. The analysis uses today’s large companies, has a small universe, and does not include stock-borrow fees, taxes or all real trading frictions. Test results under higher costs and check whether relationships persist in the trading period before drawing conclusions. This is not investment advice.



