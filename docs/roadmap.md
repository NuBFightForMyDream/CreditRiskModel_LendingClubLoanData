# Roadmap

Six phases, 18 steps. Background reading starts at the [foundation guide](../notebooks/00_setup/README.md); diagrams are in [architecture](architecture.md).

![Map of the 18 steps: PD, LGD and EAD are built separately and meet at step 12, expected loss](images/project-map.svg)

## Order of work

Work in number order; it satisfies every dependency. Three points matter most:

- **Steps 01 to 06 are a straight line.** Each needs the one before.
- **After Step 06 the path splits.** PD (07 to 09), LGD (10) and EAD (11) do not depend on each other.
- **Step 12 joins them.** ECL needs all three.

**Core project:** Steps 01 to 13. **Extensions:** Steps 14 to 18.

## Summary

| Step | Needs | Output |
|---|---|---|
| Phase 00: Foundation | Nothing | Understanding of the business and data |
| [01 Business Understanding](#step-01-business-understanding) | Phase 00 | Confirmed target definition, time windows and decisions |
| [02 Data Acquisition & Understanding](#step-02-data-acquisition--understanding) | 01 | `loans_raw.parquet` and a verified data dictionary |
| [03 Data Cleaning & Preprocessing](#step-03-data-cleaning--preprocessing) | 02 | `loans_clean.parquet` with `default_flag` |
| [04 Exploratory Data Analysis](#step-04-exploratory-data-analysis) | 03 | Charts and written findings |
| [05 Feature Engineering](#step-05-feature-engineering) | 04 | `loans_features.parquet` and a feature register |
| [06 Data Splitting & Feature Selection](#step-06-data-splitting--feature-selection) | 05 | `train`, `valid` and `test_oot` files, saved bins, selected features |
| [07 Probability of Default Modeling](#step-07-probability-of-default-modeling) | 06 | Chosen PD model and predictions |
| [08 Model Evaluation & Validation](#step-08-model-evaluation--validation) | 07 | Validation verdict with evidence |
| [09 Credit Scorecard Development](#step-09-credit-scorecard-development) | 08 | Scorecard table and risk bands |
| [10 Loss Given Default Modeling](#step-10-loss-given-default-modeling) | 06 | LGD estimate for each segment |
| [11 Exposure at Default Estimation](#step-11-exposure-at-default-estimation) | 06 | EAD estimate as a share of the loan |
| [12 Expected Credit Loss Calculation](#step-12-expected-credit-loss-calculation) | 08, 10, 11 | `ecl_loan_level.parquet` |
| [13 Credit Decision Strategy](#step-13-credit-decision-strategy) | 09, 12 | Recommended approval policy |
| [14 Portfolio Risk Management](#step-14-portfolio-risk-management) | 12 | Portfolio risk view |
| [15 Stress Testing & Scenario Analysis](#step-15-stress-testing--scenario-analysis) | 14 | ECL under each scenario |
| [16 Explainable AI & Model Governance](#step-16-explainable-ai--model-governance) | 08, 10, 11 | Explanations and model documentation |
| [17 Deployment & Dashboard](#step-17-deployment--dashboard) | 13, 14, 15, 16 | Working prototype |
| [18 Model Monitoring](#step-18-model-monitoring) | 17 | Monitoring framework |

## Phase 00: Foundation & Business Understanding

- **Objective:** Understand how lending works and what the dataset can and cannot show.
- **Business motivation:** You cannot model a business you do not understand.
- **Prerequisite knowledge:** None
- **Input:** None
- **Planned methodology:** Read the seven documents listed in the [foundation guide](../notebooks/00_setup/README.md).
- **Expected output:** You can explain PD, LGD, EAD and ECL in your own words.
- **Dependencies:** None
- **Deliverables:** Foundation documents (written during setup)
- **Definition of done:**
  - [ ] All five self-check questions answered without looking

## Phase 01: Data Engineering & Analytics

### Step 01: Business Understanding

[Open notebook](../notebooks/01_data_engineering/01_business_understanding.ipynb)

- **Objective:** Agree on exactly what we predict, for whom, and when, before touching data.
- **Business motivation:** If "default" is vague, every later number is vague too. Changing the definition later means redoing everything.
- **Prerequisite knowledge:** Phase 00 reading
- **Input:** Foundation documents (`docs/`)
- **Planned methodology:**
  1. Problem statement: Say what we decide, for whom, and what a mistake costs
  2. Default definition: Give every loan status exactly one label
  3. Windows and time split: Choose loans that had time to finish
  4. Decisions log: Accept or change D1 to D6
- **Expected output:** Confirmed target definition, time windows and decisions
- **Dependencies:** Phase 00
- **Deliverables:** Problem statement; Decisions D1 to D6 updated in `docs/assumptions_and_limitations.md`
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] Someone else could label a loan using only your definition
  - [ ] D1 to D6 are confirmed or changed, with reasons

### Step 02: Data Acquisition & Understanding

[Open notebook](../notebooks/01_data_engineering/02_data_acquisition.ipynb)

- **Objective:** Get the data into Colab and learn what every column means and when it becomes known.
- **Business motivation:** Most failed credit models fail here, by using information the lender would not have had.
- **Prerequisite knowledge:** Colab, Drive, reading a table with pandas or DuckDB
- **Input:** Accepted loans CSV (KaggleHub, saved to Drive)
- **Planned methodology:**
  1. Acquire and store: Download once, then always load from Drive
  2. Schema and profile: Know the size and shape of every column
  3. Coverage by year: Find out which years and columns are usable
  4. Availability audit: Confirm what the PD model may use
- **Expected output:** `loans_raw.parquet` and a verified data dictionary
- **Dependencies:** Step 01
- **Deliverables:** Verified `docs/data_dictionary.md`; Verified `docs/feature_availability.md`
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] No "pending" marks remain in the two documents
  - [ ] The data loads from Drive in a fresh session

### Step 03: Data Cleaning & Preprocessing

[Open notebook](../notebooks/01_data_engineering/03_data_cleaning.ipynb)

- **Objective:** Turn the raw file into a trustworthy table with one clear target column.
- **Business motivation:** A wrong label teaches the model the wrong lesson, however good the algorithm.
- **Prerequisite knowledge:** Filtering, data types, missing values
- **Input:** `loans_raw.parquet` (Step 02); Target definition (Step 01)
- **Planned methodology:**
  1. Scope filter: Keep only the loans the project is about
  2. Target construction: Create `default_flag`
  3. Types and dates: Make every column the type it should be
  4. Blanks and impossible values: Decide each case and write it down
  5. Save with an audit trail: Make the result repeatable
- **Expected output:** `loans_clean.parquet` with `default_flag`
- **Dependencies:** Step 02
- **Deliverables:** Clean dataset; Row-count audit table
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] `default_flag` has only 0 and 1
  - [ ] Row counts reconcile from raw to clean
  - [ ] Rerunning gives the same file

### Step 04: Exploratory Data Analysis

[Open notebook](../notebooks/01_data_engineering/04_eda.ipynb)

- **Objective:** Look for the patterns that separate borrowers who repay from those who do not.
- **Business motivation:** The model should confirm things a lender can understand. EDA is where you learn what to expect.
- **Prerequisite knowledge:** Histograms, group averages, correlation
- **Input:** `loans_clean.parquet` (Step 03)
- **Planned methodology:**
  1. Borrower and loan profile: Describe who is in the data
  2. Drivers of default: Find what moves the default rate
  3. Combinations: See whether two factors together say more
  4. Vintages and grades: See how risk changed over time
- **Expected output:** Charts and written findings
- **Dependencies:** Step 03
- **Deliverables:** EDA report in `reports/eda/`
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] Every chart has a one-sentence finding
  - [ ] Five findings a non-technical person can follow

### Step 05: Feature Engineering

[Open notebook](../notebooks/01_data_engineering/05_feature_engineering.ipynb)

- **Objective:** Build variables that describe whether a person can afford the loan.
- **Business motivation:** $500 a month is easy on one income and impossible on another. Ratios capture that; raw amounts do not.
- **Prerequisite knowledge:** EDA findings, ratios, logarithms
- **Input:** `loans_clean.parquet` (Step 03); EDA findings (Step 04)
- **Planned methodology:**
  1. Affordability features: Measure the weight of the loan
  2. Credit history features: Measure how they have handled credit
  3. Stability features: Measure how settled their life is
  4. Feature register: Give every feature an ID card
- **Expected output:** `loans_features.parquet` and a feature register
- **Dependencies:** Step 04
- **Deliverables:** Feature dataset; Feature register table
- **Data support:** Requires feature engineering (to confirm in Step 02)
- **Definition of done:**
  - [ ] Every feature is in the register
  - [ ] Every feature passes the application-day question

## Phase 02: Credit Risk Modeling

### Step 06: Data Splitting & Feature Selection

[Open notebook](../notebooks/02_credit_risk_modeling/06_feature_selection.ipynb)

- **Objective:** Separate past from future, then keep only features that are useful, stable and not duplicates.
- **Business motivation:** A lender always predicts the future from the past, so the test must work the same way.
- **Prerequisite knowledge:** Train and test sets, WoE and IV
- **Input:** `loans_features.parquet` (Step 05)
- **Planned methodology:**
  1. Time split: Separate past from future
  2. Class balance: See how rare bad loans are
  3. Binning, WoE and IV: Measure each feature's strength
  4. Redundancy and stability: Remove copies and unreliable features
  5. Final list: Decide, with reasons
- **Expected output:** `train`, `valid` and `test_oot` files, saved bins, selected features
- **Dependencies:** Step 05
- **Deliverables:** Feature selection report
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] No issue month appears in two sets
  - [ ] Everything learned comes from training data
  - [ ] Each kept feature has a reason

### Step 07: Probability of Default Modeling

[Open notebook](../notebooks/02_credit_risk_modeling/07_pd_modeling.ipynb)

- **Objective:** Estimate each applicant's chance of default.
- **Business motivation:** PD drives everything after it: the score, the expected loss and the approval.
- **Prerequisite knowledge:** Logistic regression, overfitting, cross-validation
- **Input:** `train` and `valid` (Step 06); Saved bins and selected features (Step 06)
- **Planned methodology:**
  1. Baselines: Set the bar
  2. WoE logistic regression: Build the model we hope to keep
  3. Tree models: See if complexity pays
  4. Tuning: Improve carefully
  5. Calibration and choice: Trust the percentages, then pick one
- **Expected output:** Chosen PD model and predictions
- **Dependencies:** Step 06
- **Deliverables:** PD model (Drive); Model comparison table
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] Every model beats the baseline or is dropped
  - [ ] The choice uses validation data only
  - [ ] The model reloads and gives the same predictions

### Step 08: Model Evaluation & Validation

[Open notebook](../notebooks/02_credit_risk_modeling/08_model_validation.ipynb)

- **Objective:** Test the chosen model once on loans from a later period.
- **Business motivation:** A model that worked on past applicants may fail on future ones. Better to find out now.
- **Prerequisite knowledge:** AUC, calibration, confusion matrix
- **Input:** `test_oot` (Step 06); PD model (Step 07)
- **Planned methodology:**
  1. Discrimination: Can it tell good from bad?
  2. Calibration: Are the percentages right?
  3. Classification: What happens at a real cut-off?
  4. Stability: Is it wearing out?
  5. Benchmark and verdict: Is it better than what existed?
- **Expected output:** Validation verdict with evidence
- **Dependencies:** Step 07
- **Deliverables:** Validation report in `reports/model_validation/`
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] The test set was used once
  - [ ] Results are explained in business terms
  - [ ] Weaknesses are written down

### Step 09: Credit Scorecard Development

[Open notebook](../notebooks/02_credit_risk_modeling/09_credit_scorecard.ipynb)

- **Objective:** Turn the PD model into points a person can add up.
- **Business motivation:** "Score 587, medium risk" is easier to use and explain than a log-odds formula.
- **Prerequisite knowledge:** WoE logistic model, logarithms
- **Input:** WoE logistic model (Step 07); Validation results (Step 08)
- **Planned methodology:**
  1. Scaling: Set the ruler
  2. Points table: Give every answer a number of points
  3. Risk bands: Group the scores
  4. Borrower profiles: Score three people by hand
  5. Comparison: Was simplicity expensive?
- **Expected output:** Scorecard table and risk bands
- **Dependencies:** Step 08
- **Deliverables:** Credit scorecard; Score band report
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] A hand-calculated score matches the notebook
  - [ ] Default rate falls in every higher band

## Phase 03: Financial Risk Modeling

### Step 10: Loss Given Default Modeling

[Open notebook](../notebooks/03_financial_risk_modeling/10_lgd_modeling.ipynb)

- **Objective:** For loans that failed, estimate the share of the balance that was lost.
- **Business motivation:** Two borrowers with equal PD can cost very different amounts.
- **Prerequisite knowledge:** Recoveries and charge-off
- **Input:** Charged-off loans in `train` and `valid` (Step 06); Recovery columns, joined by loan ID (Step 03)
- **Planned methodology:**
  1. Proxy definition: Build LGD from what we have
  2. Distribution: See its shape
  3. Segment averages: Find out whether LGD depends on who or what
  4. Optional regression: Try to beat the average
  5. Final LGD table: Hand over to ECL
- **Expected output:** LGD estimate for each segment
- **Dependencies:** Step 06
- **Deliverables:** LGD table with documented method
- **Data support:** Requires proxy variables (to confirm in Step 02)
- **Definition of done:**
  - [ ] Formula and limits are written down
  - [ ] Values outside 0 to 100% are explained
  - [ ] Any model beats the segment average

### Step 11: Exposure at Default Estimation

[Open notebook](../notebooks/03_financial_risk_modeling/11_ead_estimation.ipynb)

- **Objective:** Estimate how much a borrower would still owe when they stop paying.
- **Business motivation:** Defaulting in month 3 costs far more than in month 33.
- **Prerequisite knowledge:** Amortization example in the loan lifecycle document
- **Input:** Charged-off loans in `train` and `valid` (Step 06); Principal columns, joined by loan ID (Step 03)
- **Planned methodology:**
  1. What can we really see?: Be clear about the target first
  2. Observed proxy: Measure past failures
  3. Schedule estimate: Compare with theory
  4. Comparison: Find where theory and data part
  5. Approach for new loans: Make it usable on application day
- **Expected output:** EAD estimate as a share of the loan
- **Dependencies:** Step 06
- **Deliverables:** EAD table with documented method
- **Data support:** Requires proxy variables (to confirm in Step 02)
- **Definition of done:**
  - [ ] The method suits a loan that has not defaulted
  - [ ] Limits are written down

### Step 12: Expected Credit Loss Calculation

[Open notebook](../notebooks/03_financial_risk_modeling/12_ecl_calculation.ipynb)

- **Objective:** Multiply PD, LGD and EAD into an expected loss in dollars.
- **Business motivation:** Managers act on dollars. This is where three models become one business number.
- **Prerequisite knowledge:** Steps 08, 10 and 11
- **Input:** PD (Step 07, validated in Step 08); LGD (Step 10); EAD (Step 11)
- **Planned methodology:**
  1. Loan-level ECL: One number per loan
  2. Portfolio ECL: Add it up
  3. Backtest: Were we right?
  4. Simulation: 12-month ECL and staging: Explore IFRS 9 ideas, clearly labeled
  5. Simulation: discounting and scenarios: Add time and uncertainty
- **Expected output:** `ecl_loan_level.parquet`
- **Dependencies:** Step 08, Step 10, Step 11
- **Deliverables:** ECL table; ECL assumptions document
- **Data support:** Requires proxy variables (to confirm in Step 02)
- **Definition of done:**
  - [ ] One loan's ECL is checked by hand
  - [ ] Loan-level ECL adds up to the total
  - [ ] The backtest gap is explained

## Phase 04: Business & Portfolio Strategy

### Step 13: Credit Decision Strategy

[Open notebook](../notebooks/04_business_strategy/13_credit_decision.ipynb)

- **Objective:** Turn scores and expected losses into approve, review or reject.
- **Business motivation:** A model creates no value until someone acts on it.
- **Prerequisite knowledge:** Scorecard and ECL
- **Input:** Scores and bands (Step 09); Loan-level ECL (Step 12)
- **Planned methodology:**
  1. Trade-off curve: See what each cut-off gives and takes
  2. Profit by cut-off: Turn the trade-off into money
  3. Three zones: Leave room for people
  4. Pricing simulation: Find the rate each band needs
  5. Selection bias note: Say what we cannot know
- **Expected output:** Recommended approval policy
- **Dependencies:** Step 09, Step 12
- **Deliverables:** Cut-off analysis; One-page policy recommendation
- **Data support:** Simulation only (to confirm in Step 02)
- **Definition of done:**
  - [ ] The cut-off is justified in dollars
  - [ ] Selection bias is stated beside the result

### Step 14: Portfolio Risk Management

[Open notebook](../notebooks/04_business_strategy/14_portfolio_analysis.ipynb)

- **Objective:** Step back from single loans and look at all of them together.
- **Business motivation:** Each loan can look fine while the portfolio leans too heavily on one risk.
- **Prerequisite knowledge:** ECL, grouping and aggregation
- **Input:** `ecl_loan_level.parquet` (Step 12)
- **Planned methodology:**
  1. Exposure: See where the money is
  2. Concentration: See where it is crowded
  3. Vintages: See whether it is getting worse
  4. Risk and return: See who was worth lending to
- **Expected output:** Portfolio risk view
- **Dependencies:** Step 12
- **Deliverables:** Portfolio report in `reports/business_insights/`
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] Segment totals equal the portfolio total
  - [ ] Three recommended actions

### Step 15: Stress Testing & Scenario Analysis

[Open notebook](../notebooks/04_business_strategy/15_stress_testing.ipynb)

- **Objective:** Ask how much worse losses become if the economy weakens.
- **Business motivation:** Lenders fail in bad years, not average ones.
- **Prerequisite knowledge:** ECL, and basic ideas of unemployment and interest rates
- **Input:** Portfolio ECL (Steps 12 and 14); Unemployment and interest rates (FRED (external))
- **Planned methodology:**
  1. Scenarios: Tell three stories
  2. Sensitivity: Move one thing at a time
  3. Borrower shocks: Let the model respond
  4. Macro link (optional): Look for evidence
  5. Scenario ECL: Compare the futures
- **Expected output:** ECL under each scenario
- **Dependencies:** Step 14
- **Deliverables:** Stress testing report
- **Data support:** Requires external data (to confirm in Step 02)
- **Definition of done:**
  - [ ] Every number is marked "assumed" or "estimated"
  - [ ] ECL is ordered optimistic, baseline, adverse

## Phase 05: Deployment & Governance

### Step 16: Explainable AI & Model Governance

[Open notebook](../notebooks/05_deployment_governance/16_explainable_ai.ipynb)

- **Objective:** Explain what the model does, to whom, and whether it is fair.
- **Business motivation:** A rejected applicant is owed a reason, and a bank must be able to defend its model.
- **Prerequisite knowledge:** The PD model, plus ideas of fairness
- **Input:** PD, LGD and EAD methods (Steps 07, 10 and 11); Validation report (Step 08)
- **Planned methodology:**
  1. Global explanation: What matters overall
  2. Local explanation: What matters for one person
  3. Reason codes: Say it to the customer
  4. Fairness check: Who is treated differently?
  5. Model card: Write its passport
- **Expected output:** Explanations and model documentation
- **Dependencies:** Step 08, Step 10, Step 11
- **Deliverables:** Model card; Reason code table; Fairness notes
- **Data support:** Directly supported by the dataset (to confirm in Step 02)
- **Definition of done:**
  - [ ] A non-technical reader understands a rejection
  - [ ] The model card lists known weaknesses

### Step 17: Deployment & Dashboard

[Open notebook](../notebooks/05_deployment_governance/17_deployment.ipynb)

- **Objective:** Put the work into a small app that others can try.
- **Business motivation:** An interactive demo shows more than a notebook, to a manager or an interviewer.
- **Prerequisite knowledge:** Saved models and basic Streamlit
- **Input:** PD model and scorecard (Steps 07 and 09); Policy and reports (Steps 13, 14 and 15); Explanations (Step 16)
- **Planned methodology:**
  1. Sketch: Design on paper first
  2. Inference pipeline: One path, used everywhere
  3. Borrower page: Answer "should we lend to this person?"
  4. Portfolio page: Answer "how are we doing overall?"
  5. Share it: Let others see
- **Expected output:** Working prototype
- **Dependencies:** Step 13, Step 14, Step 15, Step 16
- **Deliverables:** Streamlit app in `app/`; Screenshots for the README
- **Data support:** Simulation only (to confirm in Step 02)
- **Definition of done:**
  - [ ] Ten test borrowers score the same in app and notebook
  - [ ] Bad input gives a helpful message
  - [ ] An educational notice is visible

### Step 18: Model Monitoring

[Open notebook](../notebooks/05_deployment_governance/18_model_monitoring.ipynb)

- **Objective:** Plan how to notice when the model stops working.
- **Business motivation:** People and economies change. A model that was right in 2015 can quietly become wrong.
- **Prerequisite knowledge:** PSI and calibration
- **Input:** Scores from training years (Step 07); Loans issued after the test period (Step 02, prepared as in Steps 03 and 05)
- **Planned methodology:**
  1. Monitoring plan: Decide what to watch
  2. Replay: drift: Pretend 2016 to 2018 is arriving live
  3. Replay: performance: Only where outcomes exist
  4. Retraining policy: Decide when to act
  5. Historical or live?: Be clear about what was rehearsed
- **Expected output:** Monitoring framework
- **Dependencies:** Step 17
- **Deliverables:** Monitoring plan; Replay report
- **Data support:** Simulation only (to confirm in Step 02)
- **Definition of done:**
  - [ ] Each measure has a threshold and an action
  - [ ] Historical and live monitoring are clearly separated
