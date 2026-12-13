# Credit Risk Modeling Summary

**English** · [ภาษาไทย](summary_06_09_th.md)

Steps 06–09 select features, build a PD model, test it once on 2015 loans, and turn it into a points scorecard.

| Step | What we did | Key result |
| --- | --- | --- |
| [06 · Data Splitting & Feature Selection](06_feature_selection.ipynb) | Split loans by issue year, then screened features on the two halves of 2012 by strength (IV), stability (PSI, WoE rank), and overlap (VIF). | Kept 7 of 28 candidate features. FICO was the strongest, with IV 0.139. |
| [07 · Probability of Default Modeling](07_pd_modeling.ipynb) | Compared baseline, FICO-only, WoE logistic, and tree models. Tuned on 2013, chose on 2014, then calibrated and saved. | Chose WoE logistic with valid AUC 0.6419. The best tree gained only +0.0048, below the 0.01 rule. |
| [08 · Model Evaluation & Validation](08_model_validation.ipynb) | Tested the locked model once on 2015 for ranking, calibration, reject cut-offs, stability, and a benchmark. | Test AUC 0.6420, the same as valid. PD ran too low in all 10 risk groups. |
| [09 · Credit Scorecard Development](09_credit_scorecard.ipynb) | Converted the model to a points table, grouped scores into 6 risk bands, and hand-checked 3 borrowers. | Band A defaulted at 6.0% and band F at 25.0%. The tree would have saved only 0.7 defaults per 1,000 loans. |

> **Time split** 2012 selects features, 2012 → 2013 tunes, 2012–2013 is the final fit, 2014 chooses the model, and 2015 is the one-time test.

| Cohort | Years | Loans | Default rate |
| --- | --- | ---: | ---: |
| `train` | 2012–2013 | 143,892 | 12.70% |
| `valid` | 2014 | 162,570 | 13.73% |
| `test_oot` | 2015 | 282,787 | 14.88% |

---

## 06 · Data Splitting & Feature Selection

**What we did**

1. Split the loans by issue year into `train`, `valid`, and `test_oot`, then checked the default rate in each.
2. Binned each feature and computed WoE and IV on 2012 H1. IV measures how well a feature separates defaulters from payers.
3. Checked stability against 2012 H2. PSI checks whether the borrower mix shifted, and the WoE rank checks whether the bin order still holds.
4. Checked overlap with VIF and kept one feature from each duplicate pair, such as `annual_inc` over `log_income`.
5. Saved the 7 selected features and both WoE fits to `selected_features.joblib`.

**Selected features**

| Feature | IV | PSI | WoE rank corr. |
| --- | ---: | ---: | ---: |
| `fico_mid` | 0.139 | 0.100 | 1.00 |
| `annual_inc` | 0.079 | 0.004 | 1.00 |
| `loan_to_income` | 0.064 | 0.066 | 0.95 |
| `revol_util` | 0.063 | 0.023 | 1.00 |
| `purpose` | 0.037 | 0.023 | 0.83 |
| `recent_inquiries` | 0.034 | 0.004 | 1.00 |
| `dti` | 0.022 | 0.197 | 0.94 |

![IV of every candidate feature in 2012 H1](../../docs/images/credit-risk-modeling/06-iv-by-feature.png)

![WoE by bin in 2012 H1 and H2 for the top five features](../../docs/images/credit-risk-modeling/06-woe-by-bin.png)

> **Reading the charts** Features with IV below 0.02 (gray) cannot separate defaulters and were dropped. Among the blue features, duplicate pairs such as `purpose` and `purpose_group` kept only one. The WoE lines for the first and second halves of 2012 move in the same direction, so the risk ordering is stable. `dti` had the highest PSI at 0.197, but its WoE order held (0.94), so it was kept.

---

## 07 · Probability of Default Modeling

**What we did**

1. Built two baselines: the average default rate (AUC 0.50) and a FICO-only logistic regression.
2. Fit a WoE logistic regression on the 7 features. Every coefficient came out negative as expected, because a high WoE means a safe borrower.
3. Fit a decision tree, random forest, and LightGBM on the same features.
4. Tuned the two best model families on 2012 → 2013, then refit every model on 2012–2013 and compared them on 2014.
5. Picked the model with a fixed rule, checked calibration, and saved `pd_model.joblib`.

**Model comparison (valid 2014)**

| Model | Train AUC | Valid AUC | `auc_gain` | Valid KS | Selected |
| --- | ---: | ---: | ---: | ---: | --- |
| LightGBM tuned | 0.6605 | 0.6467 | +0.0048 | 0.2131 | No: gain < 0.01 |
| LightGBM | 0.6722 | 0.6457 | +0.0038 | 0.2120 | No: gain < 0.01 |
| Random Forest tuned | 0.6658 | 0.6437 | +0.0019 | 0.2066 | No: gain < 0.01 |
| **WoE logistic** | 0.6482 | **0.6419** | 0.0000 | 0.2044 | **Yes** |
| Random Forest | 0.6527 | 0.6402 | −0.0017 | 0.2009 | No |
| Decision tree | 0.6168 | 0.6098 | −0.0320 | 0.1653 | No |
| FICO only | 0.5959 | 0.5953 | −0.0465 | 0.1454 | Benchmark only |

> **Selection rule** WoE logistic is the default because each borrower's PD can be explained and it converts directly into a scorecard. A tree replaces it only if its AUC is at least 0.01 higher, and none was. When rejecting the riskiest 20%, LightGBM caught 45.5 defaults per 1,000 loans versus 45.4 for WoE logistic.

**Calibration** 2014 had more defaults than the training years, so the model's PD ran low. Platt scaling (slope 0.940, intercept −0.083), checked on Jul–Dec 2014, lowered Brier from 0.11772 to 0.11766 with no change in AUC.

![Model comparison, WoE logistic coefficients, and calibration before and after](../../docs/images/credit-risk-modeling/07-model-comparison.png)

> **Reading the chart** (1) The trees beat WoE logistic only slightly, but every model clearly beats FICO alone. (2) `recent_inquiries` and `purpose` carry the most weight. (3) The PD points sit close to the diagonal, so the PDs are close to the actual default rates.

---

## 08 · Model Evaluation & Validation

**What we did**

1. **Discrimination:** Measured AUC, Gini, KS, and PR-AUC on train, valid, and test, with a 95% bootstrap CI for test AUC.
2. **Calibration:** Compared mean PD with the actual default rate in 10 risk groups.
3. **Classification:** Set reject cut-offs of 10%, 20%, and 30% from 2014 PDs, then counted the hits and misses in 2015.
4. **Stability:** Checked PSI for the PD and for each feature, and AUC by quarter.
5. **Benchmark:** Compared AUC with FICO only and with the Lending Club grade, then wrote the verdict.

**Discrimination**

| | Train | Valid | Test |
| --- | ---: | ---: | ---: |
| AUC | 0.6482 | 0.6419 | 0.6420 |
| Gini | 0.2963 | 0.2837 | 0.2840 |
| KS | 0.2157 | 0.2044 | 0.2056 |
| PR-AUC | 0.2017 | 0.2109 | 0.2248 |
| Default rate | 0.1270 | 0.1373 | 0.1488 |

Test AUC 95% CI: 0.6392–0.6448, which contains the valid AUC of 0.6419. The model did not lose ranking power on new data.

**Reject cut-offs (test 2015)**

| Reject target | PD cut-off | Rejected | Defaults avoided | Good lost | Precision | Recall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 10% | 21.3% | 8.7% | 6,687 | 17,892 | 27.2% | 15.9% |
| **20%** | **18.0%** | **17.9%** | **12,466** | **38,129** | **24.6%** | **29.6%** |
| 30% | 15.8% | 27.2% | 17,627 | 59,198 | 22.9% | 41.9% |

> **Reading the 20% row** Rejecting the riskiest 20% avoids 30 of every 100 defaulters but loses 16 of every 100 good borrowers. The best cut-off is a profit question, answered in Step 13.

**Stability and benchmark**

| Check | Result |
| --- | --- |
| PD PSI (valid → test) | 0.0021, stable |
| Feature PSI | All below 0.06. The highest was `revol_util` at 0.0586 |
| Quarterly AUC 2015 | 0.638–0.646 |
| AUC: Lending Club grade / ours / FICO only | 0.6786 / 0.6420 / 0.6015 |

![ROC curves, calibration by risk group, and quarterly AUC on 2015](../../docs/images/credit-risk-modeling/08-test-validation.png)

> **Verdict** Suitable for risk screening with manual review, but not yet for automatic approval. The risk ranking is stable, but PD ran below the actual default rate in every group (by 0.1–3.1 points) because 2015 defaults reached 14.88%. Lending Club is more accurate because it uses more data than our 7 features.

---

## 09 · Credit Scorecard Development

**What we did**

1. **Scaling:** Set 600 points = odds 30 : 1, with +20 points doubling the odds (PDO). This gives factor 28.85 and offset 501.86.
2. **Points table:** Converted each bin's WoE to points: (−β × WoE − β₀ / n) × factor + offset / n. This gave 46 bins, and the table matches the exact score to within 1.89 points. [How the formula works](../../docs/glossary/scorecard_explained.md)
3. **Risk bands:** Cut train scores into 6 equal groups, A to F, then applied the same edges to valid and test.
4. **Borrower profiles:** Hand-added the points for 3 borrowers. All 3 matched the code (584, 561, 541).
5. **Comparison:** Compared with LightGBM at the same approval rate and with the Lending Club grade.

**Points table example: `fico_mid`**

| FICO | Points |
| --- | ---: |
| below 672 | 71 |
| 672–687 | 76 |
| 687–702 | 80 |
| 702–717 | 85 |
| 717 and above | 95 |

Points range by feature (max − min): `fico_mid` 24, `annual_inc` 21, `purpose` 16, `recent_inquiries` 16, `loan_to_income` 14, `dti` 9, `revol_util` 8.

**Risk bands**

| Band | Train default | Valid default | Test default | Test share |
| --- | ---: | ---: | ---: | ---: |
| A (safest) | 4.9% | 5.4% | 6.0% | 17.3% |
| B | 8.2% | 9.1% | 10.3% | 18.0% |
| C | 10.7% | 11.5% | 13.4% | 16.1% |
| D | 13.4% | 14.5% | 16.4% | 16.5% |
| E | 16.4% | 17.1% | 19.3% | 15.9% |
| F (riskiest) | 22.4% | 23.0% | 25.0% | 16.2% |

![Default rate by risk band in 2015](../../docs/images/credit-risk-modeling/09-default-rate-by-band.png)

> **Reading the chart** Default rates rise at every step from A to F in all three cohorts, and F defaults 4.1× as often as A. Every band defaulted more in 2015 than in training: the order still holds, but the level of risk rose.

**Borrower profile: the riskiest of the three (541 points)**

| Feature | Value | Points | Max | Lost |
| --- | --- | ---: | ---: | ---: |
| `fico_mid` | 662 | 71 | 95 | 24 |
| `recent_inquiries` | 4 | 69 | 85 | 16 |
| `purpose` | other | 69 | 85 | 16 |
| `loan_to_income` | 0.20 | 80 | 86 | 6 |
| `revol_util` | 52.0 | 80 | 85 | 5 |
| `dti` | 12.77 | 82 | 84 | 2 |
| `annual_inc` | 125,000 | 90 | 90 | 0 |

> **Reason for rejection** Most points were lost on low FICO, followed by frequent credit inquiries and the purpose "other". These reason codes feed Step 16.

![Card score distribution of good and bad borrowers in 2015](../../docs/images/credit-risk-modeling/09-score-distribution.png)

> **Reading the chart** Good and bad borrowers overlap heavily (medians 562 and 554, KS 0.206). The score ranks who is riskier, but it cannot cleanly separate good borrowers from defaulters.

**Comparison (test 2015)**

| | Scorecard | LightGBM tuned |
| --- | ---: | ---: |
| AUC | 0.6422 | 0.6471 |
| KS | 0.2058 | 0.2120 |
| Defaults per 1,000 approved (approve 80%) | 125.8 | 125.2 |

> **Price of simplicity** Using the scorecard instead of the tree adds only 0.7 defaults per 1,000 loans, in exchange for explaining every point. Against the Lending Club grade, the grade is right more often where the two disagree. For example, band A loans with grade D defaulted at 20.1%. But within the same grade, our bands still separate risk (grade C: band A 14.4% → band F 23.6%).

---

**Next step**  
Steps 07–09 estimate who is likely to default. Step 10 looks only at defaulted loans to estimate how much of the outstanding balance is lost. [Step 10 · Loss Given Default Modeling](../03_financial_risk_modeling/10_lgd_modeling.ipynb)
