# Automatical-Trading-Platform
This is a platform for trading stocks automatically.

## Stock Monitoring Console
This project builds a local stock monitoring app for S&P 500 research. It collects Yahoo Finance stock data, FRED macro data, processes both into ranking tables, and serves a local browser UI where you can inspect stocks from several angles.

This is a screening and research tool, not an automatic buy/sell system. The rankings are designed to help you quickly find stocks worth deeper review.

## Big Picture Logic

The pipeline has three layers:

1. **Yahoo stock data**
   - Company name, sector, industry, market cap
   - Fundamentals such as revenue growth, margins, ROE, debt-to-equity, P/E, P/B
   - Daily adjusted price history, volume, returns, volatility, drawdown, RSI

2. **FRED macro data**
   - Macro series related to GDP/growth, interest rates, yields, CPI/inflation, wages, and labor
   - Converted into quarterly heat scores
   - Used mainly to rank broad industry groups

3. **Postprocess and ranking**
   - Cleans and merges Yahoo + FRED outputs
   - Groups detailed Yahoo industries into broader buckets
   - Builds stock-level scores, industry macro ranks, red-flag ranks, and Excel/CSV outputs

The app logic is:

```text
FRED macro data -> rank broad industries
Yahoo stock data -> rank stocks
Postprocess -> combine both views
App UI -> inspect rankings, sort columns, filter by broad industry
```

## Main Files

`main.py`
: Unified runner. Use this to run update, history, or postprocess modes.

`config.py`
: Central place for tunable parameters such as workers, lookback windows, ranking thresholds, output folders, and FRED settings.

`yahoo_stocks.py`
: Collects S&P 500 Yahoo data: prices, company info, fundamentals, financial statements, and optional search trends.

`fred_stocks.py`
: Collects FRED release/category/series data, creates quarterly macro tables, and creates FRED heatmap Excel output.

`postprocess.py`
: Cleans data, creates features, groups industries, creates ranking CSVs and Excel workbook.

`ranking_logic.py`
: Core scoring logic: stock scores, good-stock filters, industry grouping, macro industry ranking, and feature-weight learning.

`app_ui.py`
: Local browser UI at `http://127.0.0.1:8765`.

## App Sections

### Pipeline

The left sidebar has three run buttons:

`History Data Mode`
: Rebuilds full history for Yahoo and FRED. Use this when you want a fresh full dataset or backup.

`Update Mode`
: Updates recent data. The code checks existing history and downloads only the missing date range.

`Postprocess & Ranking`
: Does not recollect raw data. It rebuilds processed tables, scores, rankings, and Excel output from existing Yahoo/FRED files.

### Overall

`Overall Ranking`
: Shows all stocks that passed the good-stock eligibility filters. Industry is hidden in this section so you can focus on the stock ranking itself.

`Red Flag Ranking`
: Shows all screened S&P 500 stocks from worst to best by risk/red-flag score. This section does not use hard ROE/P/E exclusion filters.

### Industries

The app groups detailed Yahoo industries into broad research buckets:

- Technology
- Finance
- Crypto
- Consumer Goods
- Media
- Healthcare
- Telecom
- Energy
- Unknown

Example: oil and gas companies are now under `Energy`, not a separate `Oil & Gas` button.

### Ranking Weights

These are the weights used for the good-stock score:

- `growth_score`: 20%
- `profitability_score`: 18%
- `debt_safety_score`: 15%
- `moat_proxy_score`: 12%
- `valuation_score_industry`: 20%
- `roe_health_score`: 15%

The initial weights are rule-based. The project also has logic to learn/update weights later using future realized returns from stored ranking snapshots.

## Main Stock Features

### Rank/Score

This displays the stock rank and score in the current view.

Example:

```text
#1 / 80.4
```

For Overall Ranking, rank is across all eligible stocks.

For an industry view, rank is inside that industry.

For Red Flag Ranking, rank is from worst to best by red-flag score.

### Ticker

The Yahoo ticker symbol.

Examples:

- `AAPL`
- `IBM`
- `EOG`
- `MSFT`

### P/E

Trailing price-to-earnings ratio.

Lower positive values are usually better for valuation, but very low values can also mean the market expects trouble. In this app:

- Non-positive P/E is treated as invalid for good-stock ranking.
- P/E above `30` is excluded from the strict good-stock ranking.
- In column sorting, lower positive P/E is treated as better.
- Missing/empty P/E is always sorted to the bottom.

Example: Apple can be excluded if its P/E is above 30, even if it is a strong company.

### ROE

Return on equity. It measures how efficiently the company generates profit from shareholder equity.

In this app:

- ROE below `10%` is considered weak for strict good-stock ranking.
- ROE must be present and at least `10%` to enter the good-stock universe.
- In column sorting, higher ROE is better.
- Missing ROE is sorted to the bottom.

### Today Delta

Displayed as:

```text
253.78 (-1.8%)
```

This uses:

```text
today close vs previous trading close
```

The old separate `yesterday_price` column is hidden. It is still used internally to calculate the percentage change.

### Growth Score

Measures business growth quality.

Inputs:

- Revenue growth
- EPS growth proxy, based on forward EPS vs trailing EPS when available

Higher is better.

### Profit Score

Measures whether the company keeps a good portion of revenue as profit.

Inputs:

- Profit margin
- Operating margin
- Gross margin ranked within industry

Higher is better.

A profit margin around 10% or higher is generally treated as a positive sign in the flags.

### Debt Safe

Measures balance sheet and liquidity safety.

Inputs:

- Debt-to-equity
- Current ratio

Higher `debt_safety_score` is better. Lower raw debt-to-equity is generally better.

### Moat

This is a proxy for competitive advantage. The code cannot directly know whether a company has a real moat, so it estimates moat using:

- Market cap leadership inside the industry
- Gross margin strength
- Operating margin strength
- ROE strength

Higher is better.

### Value

Compares valuation metrics within the same industry.

Inputs:

- Trailing P/E
- Forward P/E
- Price-to-book

Lower valuation multiples generally score better, but missing or invalid values are not treated as good.

### ROE Health

This scores ROE quality around a healthy range.

The logic rewards:

- ROE above 10%
- ROE near a healthy center around 15%
- Stronger ROE up to about 25%

Very high ROE can still be good, but it may also indicate unusual capital structure, so this feature does not simply reward unlimited ROE forever.

### Red Flags

Text summary of major risk signals, such as:

- Declining revenue
- Negative margin
- Negative ROE
- High debt
- Weak liquidity
- Expensive P/E
- High volatility
- Below moving average

This is a readable explanation column, not the only ranking logic.

### Green Flags

Text summary of positive signals, such as:

- Revenue growth
- Strong profit margin
- Healthy ROE
- Manageable debt
- Liquidity OK
- Reasonable P/E

### Company

Company name from Yahoo Finance. If this is missing, Yahoo metadata collection probably failed or was rate-limited.

## Good-Stock Ranking Logic

The strict good-stock ranking first removes companies that fail basic eligibility checks:

- Industry is `Unknown`
- ROE is missing
- ROE is below `10%`
- Trailing P/E is missing
- Trailing P/E is non-positive
- Trailing P/E is above `30`

Then it computes factor scores:

```text
good_stock_score =
  growth_score * weight
  + profitability_score * weight
  + debt_safety_score * weight
  + moat_proxy_score * weight
  + valuation_score_industry * weight
  + roe_health_score * weight
  - red_flag_penalty
```

The score is clipped between 0 and 100.

Score interpretation:

- `>= 75` with low red flags: strong candidate
- `60` to `74.9` with manageable red flags: candidate
- Below `60`: neutral unless red-flag penalties are high
- High red-flag penalty: red-flag risk

The app no longer shows the label column to save space, but the interpretation is shown above the Overall Ranking table.

## Overall Ranking

The Overall Ranking uses:

```text
outputs/processed/good_stock_scored_universe.csv
```

This includes every eligible stock after the strict good-stock filters.

It does not show industry in the app table, so you can focus on:

- rank
- ticker
- P/E
- ROE
- today delta
- factor scores
- green/red flags
- company name

## Industry Ranking

Industry ranking is mainly macro-driven.

FRED produces macro heat scores:

- `macro_regime_score`
- `growth_macro_score`
- `rate_tailwind_score`
- `inflation_tailwind_score`
- `labor_macro_score`

Then each industry receives an `industry_macro_score`.

The code weights macro factors differently depending on the broad sector:

- Technology, media, telecom, crypto: more sensitive to growth and rate tailwinds
- Finance: uses growth, rates, inflation tailwind, and labor
- Energy: benefits more from growth and inflation level
- Healthcare/consumer goods: more defensive, more affected by inflation/rate tailwinds
- Utilities/real estate-like industries: more rate-sensitive

The app sorts real populated groups first, empty groups later, and `Unknown` last.

## Red Flag Ranking

Red Flag Ranking is different from Good-Stock Ranking.

It includes all screened S&P 500 stocks and applies no hard filters for ROE or P/E.

It ranks from worst to best by `red_flag_score`.

Risk score increases for:

- Missing ROE
- Missing trailing P/E
- Missing profit margin
- Unknown industry
- ROE below 10%
- Non-positive P/E
- P/E above 30
- Negative profit margin
- Declining revenue
- Very high debt
- High volatility
- More red-flag text signals

This is useful for finding stocks with bad data, weak fundamentals, expensive valuation, or obvious warning signs.

## Header Sorting in the App

You can click most metric headers in the app to temporarily sort the current table.

This is only a UI sort. It does not change CSV files, Excel files, saved rankings, feature weights, or the real pipeline.

Not sortable:

- Rank/Score
- Ticker
- Today Delta
- Green
- Red
- Company

Examples:

- Click `P/E`: lower positive P/E first
- Click `ROE`: higher ROE first
- Click `D/E`: lower debt-to-equity first
- Click `Growth`: higher growth score first
- Click `Risk Score`: lower risk score first

Empty or missing values always go to the bottom.

## Output Files

Important processed outputs live in:

```text
outputs/processed/
```

Main files:

`stock_screening.csv`
: All screened S&P 500 symbols and their features.

`good_stock_scored_universe.csv`
: Every stock that passes strict good-stock eligibility filters.

`good_stock_ranking.csv`
: Top ranked stocks per industry, capped by `GOOD_STOCK_TOP_N_PER_INDUSTRY`.

`good_stock_exclusions.csv`
: Stocks excluded from strict good-stock ranking and the reason why.

`industry_macro_ranking.csv`
: FRED-driven broad industry ranking.

`ranking_weights.csv`
: Current feature weights.

`weight_training_observations.csv`
: Future-return training rows when enough historical snapshots exist.

`stock_screening.xlsx`
: Excel workbook with dashboard, screening, rankings, exclusions, industry summaries, charts, and quality reports.

## Common Commands

Start the app:

```bash
cd /Users/wenjianhao/Downloads/WH_APPs/stock_monitoring
/Users/wenjianhao/anaconda3/envs/quant/bin/python app_ui.py --host 127.0.0.1 --port 8765
```

Open:

```text
http://127.0.0.1:8765
```

Stop the app:

```text
Ctrl + C
```

If you lost the terminal:

```bash
lsof -nP -iTCP:8765 -sTCP:LISTEN
kill <PID>
```

Daily update:

```bash
/Users/wenjianhao/anaconda3/envs/quant/bin/python main.py --mode update
```

Postprocess only:

```bash
/Users/wenjianhao/anaconda3/envs/quant/bin/python main.py --mode postprocess
```

Full history rebuild:

```bash
/Users/wenjianhao/anaconda3/envs/quant/bin/python main.py --mode history
```

Retry Yahoo metadata failures slowly:

```bash
/Users/wenjianhao/anaconda3/envs/quant/bin/python yahoo_stocks.py \
  --mode update \
  --failed-only \
  --update-company-info \
  --workers 1 \
  --sleep 2 \
  --retries 5
```

Then rerun:

```bash
/Users/wenjianhao/anaconda3/envs/quant/bin/python main.py --mode postprocess
```

## Yahoo Rate Limits and Missing Data

Yahoo Finance metadata can be rate-limited. When this happens, symbols may appear as:

- `Unknown` industry
- missing company name
- missing ROE
- missing P/E

Those stocks will still appear in `stock_screening.csv`, but they are excluded from strict good-stock ranking until metadata is repaired.

Use the slow failed-only retry command above to repair missing company/fundamental data without redownloading all 503 symbols.

## Important Caveats

- This is not financial advice.
- High ranking does not guarantee future profit.
- Low P/E is not always good; it can mean the market expects trouble.
- High ROE can be distorted by debt or buybacks.
- Yahoo Finance can return missing or stale data.
- FRED macro data is broad and cannot perfectly predict individual stock performance.
- The app is best used as a research filter before deeper analysis.
