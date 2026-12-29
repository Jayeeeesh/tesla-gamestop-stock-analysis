# Tesla and GameStop Stock Analysis

A Python-based data analysis project exploring the relationship between historical stock prices and quarterly revenue for Tesla (TSLA) and GameStop (GME).

[View Jupyter Notebook](./Revenue%20Data%20and%20Building%20a%20Dashboard.ipynb)

## Project Objectives

- Extract historical stock market data using yfinance.
- Collect quarterly revenue data through web scraping.
- Clean and transform financial datasets using Pandas.
- Visualize stock prices and revenue trends using Matplotlib.
- Compare historical market performance with business revenue.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| yfinance | Historical stock data extraction |
| Requests | HTTP requests |
| BeautifulSoup | HTML parsing and web scraping |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive development environment |

## Project Workflow

1. Extract historical stock prices from Yahoo Finance.
2. Retrieve quarterly revenue data from IBM Skills Network datasets.
3. Parse HTML tables using BeautifulSoup.
4. Clean missing values and remove currency symbols.
5. Convert revenue values into numeric data.
6. Generate stock price and revenue dashboards.

## Dashboard Preview

### Tesla (TSLA)

![Tesla Stock Price and Revenue](./tesla-dashboard.png)

### GameStop (GME)

![GameStop Stock Price and Revenue](./gamestop-dashboard.png)

## Key Findings

### Tesla (TSLA)

- Quarterly revenue increased significantly between 2019 and 2021.
- Stock prices experienced substantial growth during 2020.

### GameStop (GME)

- Quarterly revenue displayed recurring seasonal fluctuations.
- Stock prices experienced extreme volatility in early 2021.
- The available revenue data ends in 2020, limiting direct comparison with the 2021 price surge.

## How to Run

Clone the repository.

```bash
git clone https://github.com/Jayeeeesh/tesla-gamestop-stock-analysis.git
cd tesla-gamestop-stock-analysis
```

Install the required dependencies.

```bash
pip install pandas yfinance requests beautifulsoup4 matplotlib jupyterlab nbformat
```

Launch JupyterLab.

```bash
jupyter lab
```

Open the notebook and run all cells.

## Data Sources

- Yahoo Finance — Historical stock prices
- IBM Skills Network — Quarterly revenue datasets

## Author

**Jayesh Dipak Thakur**

[GitHub Profile](https://github.com/Jayeeeesh)

## Acknowledgements

Completed as part of IBM's Python Project for Data Science course on Coursera. IBM Skills Network provided the original lab template, revenue datasets and plotting function.
