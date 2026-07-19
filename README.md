# stock-analysis-IBMDS

## Project Summary: Extracting and Visualizing Stock Data

This repository contains a Jupyter Notebook project focused on extracting historical stock price data and quarterly revenue data for Tesla and GameStop, then visualizing both on paired graphs. The notebook uses `yfinance` for stock market data, `requests` and `BeautifulSoup` for web scraping, and `matplotlib` for static dashboard-style plots.

Link to notebook: [Revenue Data and Building a Dashboard-v1.ipynb](./Revenue%20Data%20and%20Building%20a%20Dashboard-v1.ipynb)

### What the Notebook Does

1. Imports the required Python libraries for data collection, scraping, cleaning, and plotting.
2. Defines a reusable `make_graph` function that plots stock closing prices and revenue on separate subplots.
3. Pulls Tesla historical stock data from Yahoo Finance and resets the dataframe index for analysis.
4. Scrapes Tesla quarterly revenue data from the provided IBM Skills Network source page.
5. Cleans Tesla revenue values by removing currency symbols, commas, and empty rows.
6. Pulls GameStop historical stock data from Yahoo Finance and prepares it in the same way.
7. Scrapes and cleans GameStop quarterly revenue data from the provided source page.
8. Generates static graphs for Tesla and GameStop showing price history and revenue trends up to the assignment cutoff dates.

## Output Visuals

### 1) Tesla Stock and Revenue Graph

![Tesla graph](./imgs/teslaGraph.png)

Conclusion: Tesla shows a strong long-term growth pattern in both revenue and share price. Revenue rises steadily and accelerates sharply from 2018 onward, while the stock price remains relatively modest for years before surging dramatically into 2020 and 2021, suggesting that market valuation increased alongside improving business performance and investor expectations.

### 2) GameStop Stock and Revenue Graph

![GameStop graph](./imgs/gamestopGraph.png)

Conclusion: GameStop’s graph shows a clear mismatch between underlying revenue and stock price behavior. Revenue is volatile and generally trends lower in the later years of the chart, while the share price experiences an extreme spike near 2021, indicating that the price movement was far larger than what the historical revenue pattern alone would suggest.

## Technologies Used

- Python
- Jupyter Notebook (`.ipynb`)
- `pandas` for dataframe operations and cleaning
- `yfinance` for historical stock market data
- `requests` for downloading HTML pages
- `beautifulsoup4` for HTML parsing
- `matplotlib` for plotting static graphs

## Key Takeaways

- The notebook demonstrates two common data collection workflows in one exercise: API-based retrieval and HTML table scraping.
- Tesla and GameStop are analyzed with the same workflow, making it easy to compare how stock price history and reported revenue evolve over time.
- The final output is a lightweight static dashboard that is suitable for assignment submission and easy to reproduce locally.

## Conclusion

This project is a compact example of end-to-end data extraction and visualization in Python. It combines financial data retrieval, web scraping, dataframe cleaning, and plotting into a single notebook that produces clear stock and revenue summaries for Tesla and GameStop.