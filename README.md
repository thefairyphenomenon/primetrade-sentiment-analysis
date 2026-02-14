📊 Trader Performance vs Market Sentiment

Fear & Greed Analysis on Hyperliquid

📌 Objective
This project analyzes how Bitcoin market sentiment (Fear vs Greed) relates to trader behavior and performance on Hyperliquid.
The goal is to uncover behavioral patterns and actionable insights that can inform risk management and trading strategy design.

This assignment was completed as part of the Data Science / Analytics Intern – Round 0 hiring process for Primetrade.ai

👤 My Take:
Taking my Msc Financial Engineering knowledge into perspective, I will be approaching this assignment a little differently.
1. Wrangling > Modeling
2. Aggregation & features > fancy ML 
3. Explainability > accuracy

I am a quant analyst explaining trader psychology with data.

My initial game plan:
Raw Data
   ↓
Cleaned + Aligned Daily Dataset
   ↓
Trader-Level Metrics
   ↓
Sentiment-Based Comparisons
   ↓
Segments (Behavioral Buckets)
   ↓
Insights → Strategy Rules
+ Automation / Dashboard / Predictive Toy Model

Project Architecture:

primetrade-sentiment-analysis/
│
├── data/
│   ├── raw/
│   │   ├── fear_greed.csv
│   │   └── hyperliquid_trades.csv
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_analysis_and_insights.ipynb
│
├── outputs/
│   ├── charts/
│   └── tables/
│
├── README.md
└── requirements.txt


Key Questions Explored:

1. Does trader performance (PnL, win rate, volatility) differ between Fear and Greed market regimes?

2. Do traders change their behavior (leverage, trade frequency, long/short bias) based on sentiment?

3. Are certain trader segments more sensitive to sentiment shifts?

4. Can sentiment-aware rules improve decision-making?

📂 Datasets Used
1️⃣ Bitcoin Market Sentiment (Fear/Greed)
Columns: Date, Classification
Granularity: Daily
Labels: Fear / Greed

2️⃣ Hyperliquid Historical Trader Data
Trade-level execution data including:
account, symbol, side
execution price, size, leverage
closedPnL, time, event

🛠️ Methodology
🔹 Data Preparation

Loaded and inspected both datasets for:

Missing values

Duplicates

Schema consistency

Converted timestamps to daily level

Aligned datasets using an inner join on date

Ensured reproducibility and transparent cleaning steps

🔹 Feature Engineering

Daily trader-level metrics were created using aggregation:

Daily PnL per trader

Win rate

Number of trades per day

Average trade size

Average leverage

Long/Short ratio

🔹 Behavioral Segmentation

Traders were grouped into interpretable segments:

High vs Low Leverage traders

Frequent vs Infrequent traders

Consistent vs Volatile performers (PnL stability proxy)

🔹 Analysis

Compared distributions across Fear vs Greed days

Evaluated interaction effects between sentiment and trader segments

Used charts and summary tables to support findings

📈 Key Insights

Risk Amplification During Fear

High-leverage traders experience significantly larger drawdowns on Fear days.

Median returns compress while volatility increases.

Behavioral Shifts by Sentiment

Trade frequency and leverage tend to increase during Greed regimes.

Long bias is stronger during Greed but less profitable for certain segments.

Segment-Specific Sensitivity

Frequent traders benefit during Greed days but underperform during Fear.

Low-leverage traders show more stable performance across regimes.

🎯 Actionable Strategy Ideas

Strategy 1 — Sentiment-Aware Risk Control

During Fear regimes, impose stricter leverage limits for high-leverage traders to reduce downside risk without materially impacting median returns.

Strategy 2 — Selective Aggression Framework

Increase trade frequency only for historically consistent traders during Greed days; throttle activity during Fear periods.

🤖 Bonus: Automation / Systems Thinking

As a personal extension, this project is designed to support:

Automated daily sentiment ingestion

Rule-based alerts for risk regimes

Optional n8n workflow for scheduled analysis & notifications

(Automation pipeline can be plugged into this analysis with minimal changes.)

👤 Author

Richa Sharma
Data Science | Quantitative Analysis | Behavioral Finance
(WorldQuant University – Data Science Program and MSc Financial Engineering Program)