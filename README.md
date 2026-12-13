# orie5258_project


# The Hype Index
### From Consumer Attention to Market Returns

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Finance](https://img.shields.io/badge/Quantitative-Finance-40866B?style=flat-square)

**Cornell University | ORIE 5258: Python for Finance**  
Fall 2026 Final Project

**Contributors:** Nichole Zheng & Hedy

---

## Project Overview

Can online consumer attention help predict future stock returns?

The Hype Index explores whether changes in Google search interest
and Wikipedia pageviews can serve as alternative investment signals
for publicly traded consumer-facing companies.

Rather than investing in companies based on their overall popularity,
we identify companies experiencing unusually high levels of attention
relative to their own recent historical behavior.

Using nearly five years of historical data, we develop a composite
attention signal, construct systematic investment strategies, and
evaluate their historical performance against traditional financial
benchmarks.

## Research Questions

- Does increased consumer attention precede stronger stock returns?
- Do Google Trends and Wikipedia capture complementary information?
- Does combining attention signals improve stock selection?
- How does attention-based investing compare with price momentum?
- Can the strategy remain competitive after transaction costs?
- Are the results consistent across industries, time periods, and
  alternative strategy parameters?

## Project at a Glance

| Metric | Description |
|---|---|
| Study Period | January 2022 – October 2026 |
| Investment Universe | 12 publicly traded companies |
| Industries | 4 |
| Historical Weeks | 252 |
| Company-Week Observations | 3,024 |
| Attention Data Sources | Google Trends and Wikipedia |
| Financial Data Source | Yahoo Finance |
| Investment Strategies | 7 |
| Initial Portfolio Capital | $100,000 |
| Market Benchmark | SPY |

---

## 1. Investment Universe

Our investment universe consists of 12 consumer-facing companies
across four industries.

| Industry | Company | Ticker |
|---|---|---|
| Beauty | Bath & Body Works | BBWI |
| Beauty | Ulta Beauty | ULTA |
| Beauty | Estée Lauder | EL |
| Fashion | Lululemon | LULU |
| Fashion | Nike | NKE |
| Fashion | Crocs | CROX |
| Food & Beverage | Starbucks | SBUX |
| Food & Beverage | Chipotle | CMG |
| Food & Beverage | Monster Beverage | MNST |
| Digital Services | Duolingo | DUOL |
| Digital Services | Netflix | NFLX |
| Digital Services | Airbnb | ABNB |

SPY is included as a broad-market benchmark.

## 2. Data Sources

| Source | Variables | Frequency | Observations |
|---|---|---|---:|
| [Google Trends](https://trends.google.com/) | Search interest | Weekly | 3,024 |
| [Wikipedia Pageviews API](https://wikitech.wikimedia.org/wiki/Analytics/AQS/Pageviews) | Article pageviews | Daily | 21,168 |
| [Yahoo Finance](https://finance.yahoo.com/) | Adjusted OHLC prices and volume | Daily | 15,821 |

### Data Preparation

The three data sources are cleaned and aligned into a common
Sunday-to-Saturday weekly measurement period.

The preparation process includes:

- Standardizing company identifiers and dates.
- Aggregating daily Wikipedia pageviews into weekly totals.
- Calculating weekly adjusted stock returns.
- Aligning individual stock returns with SPY returns.
- Checking for missing values, duplicate records, and incomplete weeks.
- Constructing forward returns for exploratory predictive analysis.

The resulting master dataset contains **3,024 company-week
observations and 16 variables**.

Google Shopping was initially considered as an additional attention
signal but was excluded due to data sparsity.

---

## 3. Research Workflow

```mermaid
flowchart TD
    A[Google Trends] --> D[Data Cleaning and Integration]
    B[Wikipedia Pageviews] --> D
    C[Yahoo Finance] --> D
    D --> E[Weekly Master Dataset]
    E --> F[Exploratory Data Analysis]
    F --> G[Rolling Attention Z-Scores]
    G --> H[Composite Hype Index]
    H --> I[Stock Ranking and Portfolio Construction]
    I --> J[Historical Backtesting]
    J --> K[Performance and Risk Evaluation]
    K --> L[Robustness Analysis]
    L --> M[Conclusions]
```

The project is organized into five sequential Jupyter notebooks,
covering the complete workflow from raw data collection to
investment performance evaluation.

## 4. Hype Index Methodology

### Step 1: Standardize Consumer Attention

Google Trends and Wikipedia pageviews have different measurement
scales. Companies also differ substantially in their baseline
levels of public attention.

To make these signals comparable, we calculate a rolling Z-score
for each company and attention source using the preceding 12 weeks.

$$
Z_{i,t} =
\frac{X_{i,t}-\mu_{i,t-12:t-1}}
{\sigma_{i,t-12:t-1}}
$$

Where:

- $X_{i,t}$ is the current weekly attention observation.
- $\mu_{i,t-12:t-1}$ is the preceding 12-week average.
- $\sigma_{i,t-12:t-1}$ is the preceding 12-week standard deviation.

The current week is excluded from the historical baseline.

### Step 2: Construct the Composite Signal

The Hype Index combines the standardized attention signals using
equal weights.

$$
Hype_{i,t} =
0.5Z^{Google}_{i,t}
+
0.5Z^{Wikipedia}_{i,t}
$$

A higher Hype Index indicates that a company is receiving
unusually high online attention relative to its recent history.

### Step 3: Rank Companies

At the end of each completed measurement week:

1. Calculate the Hype Index for all eligible companies.
2. Rank companies from highest to lowest score.
3. Select the three highest-ranked companies.
4. Allocate one-third of the portfolio to each selected company.
5. Assign zero target weight to all remaining companies.

### Step 4: Execute and Rebalance

After an assumed two-calendar-day publication buffer, trades are
executed at the adjusted opening price of the first eligible
trading session.

The portfolio is rebalanced weekly, with transaction costs
applied to both purchases and sales.

---

## 5. Investment Strategies

We evaluate seven investment strategies and benchmarks to isolate
the potential value of consumer attention.

| Strategy | Selection Rule | Holdings |
|---|---|---:|
| **Hype Index** | Top composite attention scores | 3 |
| Google-only | Top Google Trends Z-scores | 3 |
| Wikipedia-only | Top Wikipedia Z-scores | 3 |
| Momentum | Top trailing four-week compounded stock returns | 3 |
| Industry-balanced Hype | Highest Hype Index within each industry | 4 |
| Equal-weight | Equal allocation across the investment universe | 12 |
| SPY | Buy-and-hold market benchmark | 1 |

The individual attention strategies evaluate whether combining
multiple signals adds value.

The momentum strategy provides a traditional price-based comparison,
while the equal-weight portfolio isolates stock selection performance
within the same investment universe.

## 6. Backtesting Framework

### Chronological Evaluation

| Period | Date Range | Purpose |
|---|---|---|
| Development | 2022–2024 | Exploratory analysis and strategy design |
| Validation | 2025 | Strategy evaluation and parameter assessment |
| Testing | January–October 2026 | Final out-of-sample evaluation |

### Trading Assumptions

| Parameter | Specification |
|---|---|
| Initial Capital | $100,000 |
| Rolling Attention Window | 12 weeks |
| Google Trends Weight | 50% |
| Wikipedia Weight | 50% |
| Primary Portfolio Size | 3 stocks |
| Rebalancing Frequency | Weekly |
| Publication Buffer | 2 calendar days |
| Execution Price | Adjusted market open |
| Transaction Costs | 10 basis points per dollar traded |
| Short Selling | Not permitted |
| Leverage | Not permitted |

### Simulation Methodology

The backtesting engine tracks:

- Daily portfolio holdings and valuation.
- Historical market opening and closing prices.
- Changes in portfolio weights caused by price movements.
- Actual traded notional and transaction costs.
- Gross and net investment returns.
- Benchmark-relative performance.

The engine uses historical trading dates to account for weekends
and market holidays.

Portfolio holdings are carried forward across research periods.
Adjusted prices and fractional adjusted price units are used
throughout the simulation.

### Implementation Validation

The backtesting engine was tested using:

- Initial portfolio formation.
- Unchanged portfolio allocations.
- Complete portfolio replacement.
- Zero-transaction-cost scenarios.
- Independent SPY buy-and-hold calculations.

The simulated gross SPY portfolio value matched the independently
calculated benchmark value of $176,326.36 from an initial
investment of $100,000.

---

## 7. Key Findings

### Consumer Attention and Future Returns

Development-period exploratory analysis identified modest positive
relationships between consumer attention and subsequent stock returns.

| Metric | Google Trends | Wikipedia | Hype Index |
|---|---:|---:|---:|
| Next-week Pearson correlation | 0.137 | 0.054 | 0.116 |
| Next-week Spearman correlation | 0.107 | 0.054 | 0.113 |
| Mean cross-sectional IC | 0.098 | 0.041 | 0.083 |
| Positive IC frequency | 57.3% | 55.2% | 59.4% |

Google Trends demonstrated the strongest average cross-sectional
predictive relationship, while the Hype Index exhibited the
highest frequency of positive information coefficients.

### Attention Spike Analysis

Periods of very high consumer attention were associated with
positive average subsequent one-week excess returns relative to SPY.

| Signal | Average Next-Week Excess Return |
|---|---:|
| Google Trends | +1.32% |
| Wikipedia | +1.44% |
| Hype Index | +0.94% |

These exploratory results do not incorporate execution delays
or transaction costs.

### Industry-Level Analysis

The Hype Index generated a positive average stock selection
advantage across all four industries during exploratory analysis.

| Industry | Google Trends | Wikipedia | Hype Index |
|---|---:|---:|---:|
| Beauty | +0.13% | +0.27% | +0.41% |
| Fashion | +0.02% | -0.13% | +0.12% |
| Food & Beverage | +0.67% | +0.06% | +0.42% |
| Digital Services | -0.15% | +0.41% | +0.13% |

Values represent the average next-week return advantage of
selecting the highest-ranked company relative to its
industry equal-weight portfolio.

### Portfolio Turnover

| Strategy | Average Weekly One-Way Target Turnover |
|---|---:|
| Hype Index | 42.66% |
| Google-only | 41.49% |
| Wikipedia-only | 44.99% |
| Momentum | 36.13% |
| Industry-balanced Hype | 38.64% |

The relatively high turnover of attention-based strategies
highlights the importance of accounting for trading costs.

The Hype Index also shares only 27.1% of its selected holdings
with the momentum strategy on average, suggesting that consumer
attention produces different stock selection decisions from
traditional price momentum.

### Investment Performance

> Final comparative investment performance results are pending.

The final evaluation will compare:

- Cumulative and annualized returns.
- Annualized volatility.
- Sharpe and Sortino ratios.
- Maximum drawdown.
- Alpha and beta.
- Benchmark-relative performance.
- Portfolio turnover and transaction costs.
- Development, validation, and out-of-sample performance.

### Robustness Analysis

> Final robustness and sensitivity analysis results are pending.

The analysis will investigate the sensitivity of strategy
performance to alternative parameter choices, trading assumptions,
and investment periods.

---

## 8. Repository Structure

```text
Hype_Index/
│
├── 01_data_collection.ipynb
├── 02_data_cleaning.ipynb
├── 03_exploratory_analysis.ipynb
├── 04_trading_strategy.ipynb
├── 05_backtesting.ipynb
│
├── data/
│   ├── google_web/
│   ├── wikipedia/
│   ├── stock_prices/
│   └── processed/
│       ├── hype_index_master_weekly.csv
│       ├── consumer_attention_weekly.csv
│       ├── stock_prices_weekly.csv
│       ├── stock_prices_clean.csv
│       ├── eda/
│       ├── strategy/
│       └── backtest/
│
├── figures/
│   ├── eda/
│   ├── strategy/
│   └── backtest/
│
└── README.md
```

## 9. Notebook Guide

| Notebook | Description |
|---|---|
| [01 — Data Collection](01_data_collection.ipynb) | Collects Google Trends, Wikipedia, and Yahoo Finance data. |
| [02 — Data Cleaning](02_data_cleaning.ipynb) | Cleans, validates, aggregates, and integrates the datasets. |
| [03 — Exploratory Analysis](03_exploratory_analysis.ipynb) | Examines attention patterns, seasonality, predictive relationships, and industry-level differences. |
| [04 — Trading Strategy](04_trading_strategy.ipynb) | Constructs rolling Z-scores, the Hype Index, stock rankings, and portfolio target weights. |
| [05 — Backtesting](05_backtesting.ipynb) | Implements historical portfolio simulations and evaluates investment performance, risk, and trading costs. |

Additional analytical outputs and interactive Plotly
visualizations are stored in the `data/processed/`
and `figures/` directories.

---

## 10. Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or JupyterLab
- Internet access for refreshing external data sources

### Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Hype_Index
```

### Install Dependencies

```bash
pip install pandas numpy scipy matplotlib seaborn plotly yfinance requests jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

### Reproduce the Analysis

Run the notebooks in the following order:

1. `01_data_collection.ipynb`
2. `02_data_cleaning.ipynb`
3. `03_exploratory_analysis.ipynb`
4. `04_trading_strategy.ipynb`
5. `05_backtesting.ipynb`

Run the notebooks from the project root directory so that
relative data paths resolve correctly.

Google Trends data were collected manually and stored as CSV
files. Use the included historical CSV files to reproduce
the original analysis.

If the raw data are already available in the repository,
re-downloading external data is not necessary.

Historical data retrieved again from external sources may differ
from the original dataset due to revisions or sampling.

---

## 11. Limitations

- **Attention versus sentiment:** Increased online attention
  does not necessarily indicate positive consumer sentiment.

- **Historical data availability:** Retrospectively downloaded
  Google Trends data may differ from observations available
  at the original trading date.

- **Publication timing:** The two-day publication buffer is
  an assumption rather than a verified availability timestamp.

- **Selection bias:** The investment universe consists of a
  small, retrospectively selected group of consumer-facing
  companies.

- **Seasonality:** Rolling Z-scores do not explicitly remove
  recurring annual attention patterns.

- **Wikipedia article mappings:** Article redirects and
  differences between company and brand pages may affect
  the accuracy of pageview measurements.

- **Portfolio concentration:** Selecting only three stocks
  exposes the primary strategy to company-specific risk.

- **Trading assumptions:** The simulation uses proportional
  transaction costs and does not explicitly model market
  impact or liquidity constraints.

Potential extensions include sentiment analysis, seasonal
adjustment, larger investment universes, longer holding
periods, and alternative portfolio construction methods.

## 12. Contributors

### Nichole Zheng

- Google Trends data collection.
- Exploratory data analysis and visualization.
- Hype Index methodology and feature construction.
- Trading strategy and portfolio construction.
- Collaborative backtesting and performance interpretation.

### Hedy

- Yahoo Finance data collection.
- Wikipedia pageview data collection.
- Data cleaning, aggregation, and integration.
- Contributions to exploratory analysis and strategy design.
- Collaborative backtesting and performance interpretation.

Both contributors jointly researched potential project ideas,
developed the trading hypothesis, discussed methodological
decisions, and worked on interpreting the results and
developing the project conclusions.

---

## 13. Tools and Technologies

| Category | Tools |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Statistical Analysis | SciPy |
| Data Collection | Yahoo Finance, Wikimedia API, Google Trends |
| Visualization | Plotly |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## References

- [Google Trends](https://trends.google.com/)
- [Wikimedia Pageviews API](https://wikitech.wikimedia.org/wiki/Analytics/AQS/Pageviews)
- [Yahoo Finance](https://finance.yahoo.com/)
- [yfinance Documentation](https://ranaroussi.github.io/yfinance/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Plotly Python Documentation](https://plotly.com/python/)

---

*Developed as part of ORIE 5258: Python for Finance at Cornell
University, Fall 2026.*

*This project is intended for academic and research purposes
and does not constitute financial or investment advice.*

