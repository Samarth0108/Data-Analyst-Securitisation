Securitisation Risk Assessment Platform

A full-stack securitisation analytics project built around a real auto loan ABS pool (500 loans, ₹54.61 Cr original balance). Covers IFRS 9 ECL modelling, cash flow waterfall calculations, vintage analysis, stress testing, Power BI DAX measures, and a gamified Risk Arena simulation.


What's Inside

├── data/                          Source CSV files (4 datasets)
├── powerbi_dax/                   Power BI / Analysis Services DAX measures
│   ├── 01_pool_and_ecl_measures.dax
│   ├── 02_waterfall_and_stress.dax
│   └── 03_investor_reporting_vintage.dax
├── python_models/                 Python analytics scripts
│   ├── ifrs9_ecl_model.py         IFRS 9 staging + scenario ECL
│   ├── waterfall_stress.py        Sequential pay waterfall + stress testing
│   ├── vintage_analysis.py        Static pool age curves
│   └── risk_arena.py              Gamified CLI simulation
├── sql_queries/
│   └── securitisation_queries.sql 10 analytics queries (PostgreSQL / SQL Server)
├── web_dashboard/
│   └── dashboard.html             Interactive browser dashboard (no install)
└── output/                        Auto-generated on running Python scripts


Pool at a Glance

MetricValuePool IDZAAUTO2024-1Asset ClassAuto Loans (India)No. of Loans500Original Balance₹54.61 CrCurrent Balance₹31.78 CrPool Factor58.19%WA Interest Rate~12.4% paWA CIBIL Score742WA LTV (Current)67.54%ECL Provision₹1.1663 CrCoverage Ratio3.67%90+ DPD Rate5.57%CPR (Oct-24)5.68%Excess Spread₹10.25 L/monthReporting DateOct-2024

Tranche Structure

ClassSizeCouponCredit EnhancementA160% of pool8.00% pa~40% (subordination)A215% of pool9.25% pa~25%B10% of pool11.00% pa~15%OC / Reserve15%—First-loss buffer


Getting Started

Browser Dashboard (zero setup)

bash# Just open this in Chrome or Firefox
web_dashboard/dashboard.html

Six tabs: Pool Overview, IFRS 9 ECL, Waterfall, Vintage Analysis, Stress Testing, Risk Arena.


Python Models

Requirements

bashpip install pandas numpy

Run IFRS 9 ECL Model

bashcd python_models
python ifrs9_ecl_model.py

Outputs: ecl_output.csv, stage_summary.csv, scenario_ecl.csv, transition_matrix.csv

Run Waterfall & Stress Testing

bashpython waterfall_stress.py

Outputs: waterfall_monthly.csv, stress_ecl_results.csv, breakeven_analysis.csv

Run Vintage Analysis

bashpython vintage_analysis.py

Outputs: vintage_age_curve.csv, vintage_summary.csv, delinquency_by_mob.csv

Run Risk Arena (CLI Game)

bashpython risk_arena.py

A turn-based simulation — you manage the pool through 6 macro events and try to protect the A1 tranche. Scored out of 500.


Power BI Setup


Open Power BI Desktop
Import all 4 CSVs from data/ folder
Rename tables exactly as below:


CSV FileTable Name in Power BIauto_loan_securitisation_data.csvLoansTabledpd_snapshot_history.csvDPDHistorydynamic_loss_monthly.csvDynamicLossstatic_pool_vintage_data.csvVintagePool


Create a DateTable using the M code in 03_investor_reporting_vintage.dax
Set relationships:

LoansTable[LoanID] → DPDHistory[LoanID] (1:Many)
DPDHistory[SnapshotDate] → DateTable[Date] (Many:1, active)
DynamicLoss[ReportingDate] → DateTable[Date] (Many:1, active)



Copy-paste measures from all three .dax files into the model


For stress testing sliders, create a StressParams table:

StressParams = { (1.0, 1.0) }   -- columns: PD_Mult, LGD_Mult

Then expose both columns as numeric slicers on the stress page.


SQL Queries

Works on PostgreSQL 14+ or SQL Server 2019+. Import the CSVs as tables using the original filenames (without .csv), then run:

sql-- example: full pool overview
\i sql_queries/securitisation_queries.sql

Queries included:


Pool overview snapshot
Delinquency bucket summary
IFRS 9 stage summary
Scenario ECL (base / adverse / severe)
DPD transition / roll-rate matrix
Monthly dynamic loss trend
Vintage age curve
Regional concentration
Borrower risk segment heatmap (CIBIL × LTV)
Trigger monitoring view



Key Concepts Covered

IFRS 9 ECL
Three-stage model per RBI guidelines. Stage 1 = 12-month ECL, Stage 2/3 = lifetime ECL. Scenario-weighted provision with Base (50%) / Adverse (35%) / Severe (15%) weights. PD adjusted by CIBIL tier; LGD adjusted by LTV band.

Waterfall (Sequential Pay)
Priority: Servicer fee → A1 coupon → A1 principal → A2 coupon → A2 principal → B coupon → B principal → OC/Residual. OC trigger at 1.05x flips to sequential pay mode.

Credit Enhancement
Subordination (junior tranches below senior), overcollateralisation, and excess spread. A1 breakeven loss rate ~40% of current pool — stress-tested at 2.5x PD / 1.5x LGD still shows A1 safe.

Vintage Analysis
15 cohorts (2021-Q1 to 2024-Q3). Age curves show peak cumulative NL rate of 1.67% at 42 MOB (2021-Q2). Earlier vintages nearly fully amortised. Current vintages performing better than prior-year cohorts at equivalent MOB.

Stress Testing
Four scenarios: Base, Mild (1.3x PD), Adverse (1.5x PD / 1.2x LGD), Severe (2.5x PD / 1.5x LGD). Interactive slider in the HTML dashboard. A1 tranche protected in all scenarios.

Risk Arena Scenarios
Four real-world crisis analogues analysed: IL&FS liquidity freeze (2018), COVID-19 moratorium (2020), US Subprime model failure (2007-08), Yes Bank AT1 write-down (2020).


Data Dictionary

auto_loan_securitisation_data.csv — 500 rows, 58 columns
Key fields: LoanID, CurrentBalance, IFRS9_Stage, PD_Estimate, LGD_Estimate, EAD, ECL_Provision, DelinquencyStatus, CIBIL_Score_Current, LTV_Current, Region, EmploymentType, IsDefaulted

dpd_snapshot_history.csv — 6,000 rows, 18 columns
Key fields: SnapshotDate, LoanID, DPD_Bucket, DPD_Bucket_Prior, TransitionType (Static / Roll / Cure), RBI_SMA_Class

dynamic_loss_monthly.csv — 12 rows (Dec-23 to Oct-24), 20 columns
Key fields: ReportingDate, CollectionsTotal, NetLoss_ThisMonth, MonthlyDefaultRate, CPR_Annualised, ExcessSpread_Monthly, CollectionEfficiency

static_pool_vintage_data.csv — 375 rows (15 vintages × up to 25 MOB), 16 columns
Key fields: VintageID, MonthsOnBook, CumulativeNetLossRate, PoolFactor, MarginalLossRate, CurrentDelinq30Plus
