# SEBI-capital-market-insurance-monitor
India's Primary Capital Market Tracker: FY 2024–25 vs. FY 2025–26
A Python-Driven Exploratory Analysis of SEBI Fundraising Data
> Program: MBA Applied Finance (2026) | Institution: Chitkara Business School
> Track 9: Capital Market Activity Tracker | Team: Group 7
> Interactive Notebook: Launch Analysis in Google Colab
> 
Executive Summary
Between FY 2024–25 and FY 2025–26, total equity fundraising in India’s primary market expanded modestly by 4.90%, rising from ₹4,29,870.33 crore to ₹4,50,945.58 crore. However, this headline growth masks sharp divergence across market instruments. While Rights Issues (+134.22%) and Preferential Allotments (+76.28%) surged, Qualified Institutional Placements (QIPs) contracted by nearly half (-49.96%), and Public Equity Issues (IPOs + FPOs) held essentially flat (-0.93%).
This study uses Python to clean, verify, analyze, and visualize three official SEBI primary-market datasets to deliver an objective, segment-level view of corporate capital raising.
At a Glance: Market Performance Dashboard
| Equity Market Segment | YoY Change in Capital Raised | Trend Indicator | Analytical Takeaway |
|---|---|---|---|
| Total Equity Fundraising | +4.90% | 🟢 Moderate Growth | Expanded from ₹4,29,870.33 Cr to ₹4,50,945.58 Cr |
| Rights Issues | +134.22% | 🚀 Surge | Primary driver of YoY incremental equity inflow |
| Preferential Allotments | +76.28% | 📈 Strong Growth | Significant uptick in targeted corporate fundraising |
| Public Equity (IPO + FPO) | -0.93% | ⚪ Stable | Marginal dip; remained the steady anchor of the market |
| QIPs | -49.96% | 🔻 Contraction | Sharp pullback in institutional placement volume |
Project Scope & Objectives
Rather than reviewing aggregate fundraising in isolation, this tracker breaks down primary market issuance across five core categories: Public Equity Issues (IPO + FPO), Rights Issues, Preferential Allotments, QIPs, and Debt Issues.
Core Goals:
 * Quantify Year-on-Year Shifts: Measure exact changes in both capital mobilized (₹ crore) and deal volume (number of issues) between FY 2024–25 and FY 2025–26.
 * Pinpoint Segment Leaders & Laggards: Identify which fundraising routes expanded rapidly and which cooled off.
 * Ensure Data Integrity: Apply programmatic validation checks and document discrepancies directly from source files.
 * Translate Code into Insight: Use Python visualizations to communicate clear financial takeaways for business stakeholders.
Data Architecture & Tech Stack
Dataset Specifications
 * Source: Three primary market CSV files published by SEBI
 * Coverage Window: FY 2024–25 and FY 2025–26
 * Units: Capital raised in ₹ Crore | Activity volume in Issue Count
 * Tracked Fields: Market Category, FY 2024–25 Issue Count, FY 2024–25 Amount Raised, FY 2025–26 Issue Count, and FY 2025–26 Amount Raised
Tools & Libraries
| Tool / Library | Role in Workflow |
|---|---|
| Python & Google Colab | Cloud-based scripting, reproducibility, and execution environment |
| Pandas | CSV ingestion, data wrangling, grouping, and summary tables |
| NumPy | Vectorized numerical operations and percentage change math |
| Matplotlib & Seaborn | Publication-ready comparative bar charts and statistical visuals |
Analytical Workflow
The project follows a structured, six-stage data pipeline designed for transparency and repeatability:
 * Ingestion: Imported the three raw SEBI CSV files into Google Colab while preserving unmodified master copies for auditability.
 * Profiling & Exploration: Audited dataset dimensions (rows/columns), column schemas, data types, missing entries, and potential duplicate categories.
 * Sanitization & Logging: Cast text-formatted numeric strings into proper floats/integers, standardized "not found" entries as NaN, and maintained a dedicated correction log for flagged source values.
 * Metric Computation: Calculated segment-wise totals, year-over-year percentage changes (for both value and volume), and average ticket size (amount raised per issue).
 * Visual Storytelling: Built three targeted charts isolating total capital raised, growth variance, and average issue size.
 * Automated Verification: Cross-checked all equity subtotals manually and embedded Python assert statements to catch calculation drift before flagging discrepancies for source review.
Visual Gallery
1. Segment-Wise Equity Capital Mobilized
Compares total capital raised (₹ crore) across each equity segment in FY 2024–25 versus FY 2025–26.
2. Year-on-Year Growth: Capital vs. Deal Count
Contrasts percentage shifts in rupee volume against percentage shifts in the number of issues to distinguish between "more deals" and "larger deals."
3. Average Deal Size (Amount per Issue)
Illustrates how the average fundraising ticket size shifted across the four core equity segments year-over-year.
> Setup Note: Replace the relative file paths above with your uploaded GitHub image URLs to render these charts directly in the repository.
> 
Strategic Takeaways & Next Steps
Based on the empirical patterns uncovered in this study, future market monitoring and corporate finance research should focus on:
 * Segment-Level Tracking: Relying solely on headline equity totals hides major structural shifts; each issuance channel requires independent tracking.
 * Volume vs. Value Pairing: Always evaluate deal counts alongside rupee amounts to avoid misinterpreting a handful of mega-issues as broad market momentum.
 * Deep-Dive Drivers: Investigate the macroeconomic or regulatory catalysts behind the surge in Rights Issues and Preferential Allotments, as well as the sharp slowdown in QIPs.
 * Higher-Frequency Data: Transition from annual snapshots to monthly or quarterly datasets to capture seasonality and turning points earlier.
 * Broader Context: Pair primary issuance figures with secondary market turnover, valuation multiples, and liquidity indicators.
Caveats & Data Limitations
 * Short Horizon: Two financial years provide a clear YoY comparison but cannot establish long-term cyclical trends.
 * Annual Granularity: Intra-year volatility is masked due to the absence of monthly or quarterly breakdowns.
 * Missing Source Entries: Certain fields were unavailable in the raw files, notably the FY 2024–25 public debt issues figure.
 * Reconciliation Flag: The FY 2025–26 Rights Issue amount exhibits a ₹4.53 crore variance relative to the value implied by its accompanying source note and warrants further verification.
 * Scope Constraints: Secondary market turnover is excluded, and this analysis measures correlation and change, not causation.
 * Academic Use Only: All findings are strictly educational and do not constitute investment advice.
Reproducing This Analysis
To inspect the code or re-run the pipeline yourself:
 * Open the SEBI Capital Market Activity Analysis Colab Notebook.
 * Upload the three raw SEBI CSV files into the session storage.
 * Run all notebook cells sequentially to reproduce the data tables, assertion checks, and charts.
Closing Note
This project demonstrates how accessible Python workflows can transform raw regulatory filings into clear, verified financial intelligence. While India's overall equity fundraising edged higher from FY 2024–25 to FY 2025–26, segment-level divergence tells the real story—reinforcing the value of disciplined data cleaning, programmatic verification, and structured visualization in applied finance.
