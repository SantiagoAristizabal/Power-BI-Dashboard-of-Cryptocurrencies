Crypto Dashboard: Power BI Report on the 25 Largest Cryptocurrencies
An interactive Power BI report to track and compare the price, market capitalization and trading volume of the 25 largest cryptocurrencies, in 9 different currencies, with an investment simulator built with DAX.
Live report (Power BI) | Download the .pbix
![Home page](images/01-Home.png)
---
Business Problem
Crypto markets move fast, and prices, market cap and volume are usually looked at in isolation and in a single currency. This dashboard answers questions such as:
How have prices, market cap and trading volume evolved over a chosen period?
Which cryptocurrencies concentrate the most market capitalization, and which concentrate the most trading volume?
How does the picture change when values are expressed in another currency (USD, EUR, GBP, JPY, MXN, BRL, etc.)?
What would have happened if I had invested a given amount in a given asset X months ago?
Report Overview
Overview page
Time series of price, market capitalization and volume for the selected cryptocurrencies, a ranking of current prices, and a "what if I had invested..." simulator.
![Overview page](images/02-overview.png)
Key features:
Slicers for date range, cryptocurrency and display currency, applied across all visuals.
Investment simulator: choose an amount, an asset, a period (days, months or years) and a currency. The report returns the current value of the investment, the effective annual return and the gross return.
Area charts for price, market cap and volume over time.
Ranking bar chart of cryptocurrencies by current price in the selected currency.
Market Capitalization and Volume page
Compares how market cap and volume are distributed among the assets in the selected time window.
![Market Cap and Volume page](images/03-market-cap-volume.png)
Key features:
Treemaps showing market cap share and volume share.
Rankings by current market capitalization and by current volume, in the selected currency.
Makes visible the difference between size and activity: for example, stablecoins such as USDT lead in trading volume, while Bitcoin leads in market cap.
Legend page
Reference tables for cryptocurrency symbols and names, and for currency symbols and names, with slicers to search them.
![Legend page](images/04-legend.png)
Dataset
Sources: CoinGecko API for cryptocurrency data and Frankfurter for fiat currency exchange rates.
Coverage: 25 cryptocurrencies and 9 currencies (AUD, BRL, CAD, CHF, EUR, GBP, JPY, MXN, USD). Daily data from 2010 to present (start date varies by asset).
Data Pipeline
Extract: Python scripts pull daily price, market cap and volume data from the CoinGecko API, and exchange rates from Frankfurter.
Transform: New data is appended to the historical CSV files, joined with the existing history and saved back to the CSVs.
Load: The full historical dataset is stored in a SQL Server database.
Report: Power BI reads the data from SQL Server.
Data Model
Fact tables (2): historical cryptocurrency data (price, market cap, volume) and historical exchange rates.
Dimension tables (3): cryptocurrencies, currencies and calendar.
Support tables (3): parameters and measures.
DAX Measures
The model contains around 30 measures, organized in three folders:
Calendar Measures: define the start of the selected period and the time constants used to annualize returns.
Currencies Measures: read the selected currency and apply the exchange rate for the relevant date (dynamic conversion from USD).
Cryptocurrencies Measures: price, market cap and volume in the selected currency, latest available values for the rankings, and the investment simulator.
Investment simulator logic: the return combines the change in the crypto price and the change in the exchange rate, so the result is correct in the selected currency. It is then annualized by compounding to get the effective annual rate.
```dax
Investment Effective Annual Interest Rate =
POWER(1 + [Current Investment Value Gain Crypto and Forex], [I need over I have]) - 1
```
DAX concepts used: `CALCULATE` and filter context, variables, `USERELATIONSHIP` with inactive relationships, `FIRSTNONBLANK`, `SELECTEDVALUE` and what-if parameters.
Design
Dark theme, custom navigation buttons between pages, consistent slicers on every page, and a legend page to make the report self-explanatory.
Skills Demonstrated
Data pipeline design: API ingestion, incremental loads and historical storage (Python, SQL)
Data modeling with multiple fact tables and shared dimensions
DAX: `CALCULATE` and filter context, variables, `USERELATIONSHIP`, what-if parameters, dynamic currency conversion
Dashboard design and UX: navigation, slicers, consistent layout, readable visuals
Publishing and sharing reports with Power BI Service
Tools
Power BI Desktop and Power BI Service
DAX
Python
SQL Server Management Studio (SSMS)
How to Use This Repository
Open the live report in your browser, or
Download `crypto-dashboard.pbix` and open it with Power BI Desktop (free for Windows).
> The report reads from a local SQL Server database, so refreshing the data requires access to that database. The `.pbix` file includes a snapshot of the data and opens normally. Data last updated: [DATE].
```
.
├── crypto-dashboard.pbix
├── images/
│   ├── 01-home.png
│   ├── 02-overview.png
│   ├── 03-market-cap-volume.png
│   └── 04-legend.png
├── scripts/      (Python data pipeline)
├── sql/          (SQL queries and table definitions)
└── README.md
```
Disclaimer
This project is for educational and portfolio purposes only. It is not financial advice.
