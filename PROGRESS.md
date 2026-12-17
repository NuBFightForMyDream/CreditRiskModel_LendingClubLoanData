# Progress

Tick a step when every "เสร็จเมื่อ" (done when) box in its notebook is met.

## Project setup

- [x] Folder structure
- [x] Foundation documents
- [x] Roadmap and architecture
- [x] Notebook templates

## Phase 00: Foundation

- [ ] Foundation documents read
- [ ] Self-check questions answered
- [ ] Open decisions D1 to D6 reviewed

## Phase 01: Data Engineering & Analytics

- [ ] **[Step 01: Business Understanding](notebooks/01_data_engineering/01_business_understanding.ipynb)**
  - [ ] Problem statement
  - [ ] Decisions D1 to D6 updated in `docs/assumptions_and_limitations.md`
- [ ] **[Step 02: Data Acquisition & Understanding](notebooks/01_data_engineering/02_data_acquisition.ipynb)**
  - [x] Verified `docs/data_dictionary.md`
  - [x] Verified `docs/feature_availability.md`
- [ ] **[Step 03: Data Cleaning & Preprocessing](notebooks/01_data_engineering/03_data_cleaning.ipynb)**
  - [ ] Clean dataset
  - [ ] Row-count audit table
- [ ] **[Step 04: Exploratory Data Analysis](notebooks/01_data_engineering/04_eda.ipynb)**
  - [ ] EDA report in `reports/eda/`
- [ ] **[Step 05: Feature Engineering](notebooks/01_data_engineering/05_feature_engineering.ipynb)**
  - [ ] Feature dataset
  - [ ] Feature register table

## Phase 02: Credit Risk Modeling

- [ ] **[Step 06: Data Splitting & Feature Selection](notebooks/02_credit_risk_modeling/06_feature_selection.ipynb)**
  - [ ] Feature selection report
  - [ ] Run Task 05 on the project data and verify both WoE fits in `selected_features.joblib`
- [ ] **[Step 07: Probability of Default Modeling](notebooks/02_credit_risk_modeling/07_pd_modeling.ipynb)**
  - [ ] Run tuning on 2013 and refit on 2012–2013 before comparing models on 2014
  - [ ] PD model (Drive)
  - [ ] Model comparison table
- [ ] **[Step 08: Model Evaluation & Validation](notebooks/02_credit_risk_modeling/08_model_validation.ipynb)**
  - [ ] Validation report in `reports/model_validation/`
- [ ] **[Step 09: Credit Scorecard Development](notebooks/02_credit_risk_modeling/09_credit_scorecard.ipynb)**
  - [ ] Credit scorecard
  - [ ] Score band report

## Phase 03: Financial Risk Modeling

- [x] **[Step 10: Loss Given Default Modeling](notebooks/03_financial_risk_modeling/10_lgd_modeling.ipynb)**
  - [x] LGD table with documented method
- [x] **[Step 11: Exposure at Default Estimation](notebooks/03_financial_risk_modeling/11_ead_estimation.ipynb)**
  - [x] EAD table with documented method
- [x] **[Step 12: Expected Credit Loss Calculation](notebooks/03_financial_risk_modeling/12_ecl_calculation.ipynb)**
  - [x] ECL table
  - [x] ECL assumptions document

## Phase 04: Business & Portfolio Strategy

- [ ] **[Step 13: Credit Decision Strategy](notebooks/04_business_strategy/13_credit_decision.ipynb)**
  - [ ] Cut-off analysis
  - [ ] One-page policy recommendation
- [ ] **[Step 14: Portfolio Risk Management](notebooks/04_business_strategy/14_portfolio_analysis.ipynb)**
  - [ ] Portfolio report in `reports/business_insights/`
- [ ] **[Step 15: Stress Testing & Scenario Analysis](notebooks/04_business_strategy/15_stress_testing.ipynb)**
  - [ ] Stress testing report

## Phase 05: Deployment & Governance

- [ ] **[Step 16: Explainable AI & Model Governance](notebooks/05_deployment_governance/16_explainable_ai.ipynb)**
  - [ ] Model card
  - [ ] Reason code table
  - [ ] Fairness notes
- [ ] **[Step 17: Deployment & Dashboard](notebooks/05_deployment_governance/17_deployment.ipynb)**
  - [ ] Streamlit app in `app/`
  - [ ] Screenshots for the README
- [ ] **[Step 18: Model Monitoring](notebooks/05_deployment_governance/18_model_monitoring.ipynb)**
  - [ ] Monitoring plan
  - [ ] Replay report

## Final

- [ ] Conclusions and business recommendations
- [ ] README updated with real results
