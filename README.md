# Credit Risk Modeling and Portfolio Risk Management

Predicting which Lending Club loans will fail, how much that will cost, and which loans are worth making.

![The project in five stages: loan history, default risk, credit score, expected loss, decision](docs/images/readme/00-pipeline.svg)

> **Status:** The PD notebooks cover feature selection and tuning. The final model evaluation is pending. Borrowers and dollar amounts in the pictures are made-up examples.

## Start here

| Open this | To |
|---|---|
| [docs/document/](docs/document/) | **Read:** PDF guides in Thai and English, numbered in reading order |
| [notebooks/](notebooks/) | **Do:** the 18 steps, numbered in order, after setup in folder 00 |
| [PROGRESS.md](PROGRESS.md) | **Track:** tick off each step |

First time here? Read the [foundation guide](notebooks/00_setup/README.md), run the [setup notebook](notebooks/00_setup/00_setup.ipynb), then begin [Step 01](notebooks/01_data_engineering/01_business_understanding.ipynb).

## The problem

These loans are usually unsecured: when a borrower stops paying, there is nothing to repossess.

![Investors fund loans through Lending Club and borrowers repay them. If a borrower stops paying, investors take the loss](docs/images/readme/01-lending.svg)

### One loan, two endings

![One loan: apply, assess, fund, repay. It ends Fully Paid after 36 payments, or Charged Off when payments stop](docs/images/readme/02-one-loan.svg)

### What the bad ending costs

![A $10,000 loan: $4,000 of principal repaid, $6,000 still owed at default, $1,500 recovered, $4,500 lost, so LGD is 75%](docs/images/readme/03-cost-of-default.svg)

### Putting a price on the risk

Most borrowers do repay, so the loss is weighted by the chance of default.

![PD 10% times LGD 75% times EAD $6,000 equals an expected credit loss of $450](docs/images/readme/04-expected-loss.svg)

More: [financial concepts](docs/financial_concepts.md)

## The data

[Lending Club loans, 2007 to 2018](https://www.kaggle.com/datasets/wordsforthewise/lending-club), in two files. Each row is one loan or application.

![Accepted loans, 151 columns, have outcomes and are used. Rejected applications, 9 columns, have none and are not used for now](docs/images/readme/05-two-files.svg)

### What the columns tell us

![Columns grouped by meaning: borrower, loan, credit profile and pricing are known when the loan is made; repayment and outcome only afterward](docs/images/readme/06-column-groups.svg)

### Three measures to know

![DTI 20%, credit utilization 75%, and the FICO scale from 300 to 850](docs/images/readme/07-borrower-measures.svg)

More: [data dictionary](docs/data_dictionary.md)

## The model

![The model learns from finished loans labeled good or bad, then gives a new application a 28% chance of default](docs/images/readme/08-machine-learning.svg)

### Rule 1: no peeking at the future

A model that sees payment data already knows the answer. It would look excellent in testing and be useless on a new application.

![Only columns known before lending may be model inputs. Columns filled in after lending would leak the answer](docs/images/readme/09-leakage.svg)

For PD modeling, select features and fit preprocessing on 2012 loans, tune on 2013, then refit on 2012–2013. Use 2014 to compare models and check calibration. Reserve 2015 for the final out-of-time test. [PD time split](docs/assumptions_and_limitations.md#pd-time-split)

### Rule 2: learn only from finished loans

A borrower who is paying today can still default next year, so `Current` does not mean good.

![Fully Paid is good, Charged Off and Default are bad, and loans still being repaid are left out because their outcome is unknown](docs/images/readme/10-loan-status.svg)

More: [feature availability](docs/feature_availability.md) · [assumptions](docs/assumptions_and_limitations.md)

### Why the scorecard points add up

For one borrower, logistic regression adds an intercept $\beta_0$ and one term $\beta_i w_i$ per feature, where $w_i$ is the Weight of Evidence (WoE) for the borrower's bin. This gives the default log-odds $z=\beta_0+\sum_{i=1}^{n}\beta_i w_i$. Step 09 reverses the sign so that higher scores mean lower risk, then uses a factor $F$ and an offset $C$ to set the score scale.

$$
\mathrm{Score}=C-Fz
=\underbrace{(C-F\beta_0)}_{\text{base points}}
-F\sum_{i=1}^{n}\beta_i w_i
$$

The scorecard puts an equal share of the base points in each of the $n$ feature rows. Each row also includes that feature's adjustment in full. Adding the rows gives

$$
\begin{aligned}
\sum_{i=1}^{n}\mathrm{Points}_i
&=\sum_{i=1}^{n}\left(\frac{C-F\beta_0}{n}-F\beta_i w_i\right)\\
&=\underbrace{n\cdot\frac{C-F\beta_0}{n}}_{\text{full base points}}
-F\sum_{i=1}^{n}\beta_i w_i\\
&=C-Fz=\mathrm{Score}.
\end{aligned}
$$

For example, with two features and 560 base points, each row starts at 280. A FICO adjustment of $+12$ and a DTI adjustment of $-9$ give $292+271=563$, the same as $560+12-9=563$. The equality holds before rounding the points in each row. [Full derivation in Thai](docs/glossary/scorecard_explained.md#36-พิสูจน์ว่าผลรวมของแต้มเท่ากับคะแนนจาก-pd) · [Step 09 notebook](notebooks/02_credit_risk_modeling/09_credit_scorecard.ipynb)

## The plan

![Map of the 18 steps: PD, LGD and EAD are built separately and meet at step 12, expected loss](docs/images/project-map.svg)

Order and dependencies: [roadmap](docs/roadmap.md) · [architecture](docs/architecture.md). Each step is explained in its own [notebook](notebooks/).

**Planned tools:** Google Colab, pandas, DuckDB, statsmodels, optbinning, scikit-learn, LightGBM, SHAP, Streamlit

## Limitations

- **Approved borrowers only.** Results may not apply to people who were rejected.
- **One snapshot.** Without monthly history, LGD and EAD are estimates.
- **Little recession data.** Stress tests depend on assumptions.
- **Simplified expected loss.** It is not IFRS 9 compliant.
