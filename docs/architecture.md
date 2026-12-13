# Architecture

How the pieces fit together, from the whole project down to each part.

## Project mind map

```mermaid
mindmap
  root((Credit risk project))
    00 Foundation
      Business model
      Loan lifecycle
      Financial concepts
    01 Data
      01 Business understanding
      02 Data acquisition
      03 Data cleaning
      04 EDA
      05 Feature engineering
    02 Credit risk models
      06 Split and select
      07 PD model
      08 Validation
      09 Scorecard
    03 Financial risk
      10 LGD
      11 EAD
      12 ECL
    04 Strategy
      13 Credit decision
      14 Portfolio
      15 Stress testing
    05 Deployment
      16 Explainability
      17 App and dashboard
      18 Monitoring
```

## 1. Lending business lifecycle

Money flows out through approval and back through payments. Credit risk is the part that does not come back.

```mermaid
flowchart LR
    B[Borrower applies] --> S[Platform scores and prices]
    S -- Declined --> X[Rejected]
    S -- Approved --> O[Bank issues loan]
    I[Investor] -- Funds --> O
    O --> P[Monthly payments]
    P -- Principal and interest --> I
    P -- Payments stop --> D[Default and charge-off]
    D -- Small recoveries --> I
    D --> L[Loss to investor]
```

## 2. Dataset structure

![สุดท้าย แต่ละกลุ่มไปอยู่ไฟล์ไหน?](images/data-dictionary/07-two-files.svg)

Each accepted loan is one row mixing application data with the ending. Pending verification in Step 02.

```mermaid
flowchart TD
    K[Kaggle dataset] --> ACC[Accepted loans: one row per loan]
    K --> REJ[Rejected applications: few columns, no outcome]
    ACC --> L[Loan terms]
    ACC --> F[Income and debt]
    ACC --> D[Job and location]
    ACC --> C[Credit history]
    ACC --> R[Repayment and outcome]
    L --> PD[PD features]
    F --> PD
    C --> PD
    D -- Location excluded --> PD
    R --> T[PD target, LGD and EAD]
    REJ -. Context only .-> SB[Selection bias discussion]
```

## 3. End-to-end workflow

Three models are built separately and meet at Step 12.

```mermaid
flowchart TD
    subgraph P1[Phase 01: Data]
        S01[01 Business] --> S02[02 Acquire] --> S03[03 Clean] --> S04[04 EDA] --> S05[05 Features]
    end
    subgraph P2[Phase 02: Credit risk models]
        S06[06 Split and select] --> S07[07 PD] --> S08[08 Validate] --> S09[09 Scorecard]
    end
    subgraph P3[Phase 03: Financial risk]
        S10[10 LGD]
        S11[11 EAD]
        S12[12 ECL]
        S10 --> S12
        S11 --> S12
    end
    subgraph P4[Phase 04: Strategy]
        S13[13 Decision]
        S14[14 Portfolio] --> S15[15 Stress test]
    end
    subgraph P5[Phase 05: Deployment]
        S16[16 Explain] --> S17[17 App] --> S18[18 Monitor]
    end
    S05 --> S06
    S06 --> S10
    S06 --> S11
    S08 --> S12
    S09 --> S13
    S12 --> S13
    S12 --> S14
    S08 --> S16
    S10 --> S16
    S11 --> S16
    S13 --> S17
    S14 --> S17
    S15 --> S17
    S18 -. Retrain .-> S06
```

## 4. Feature availability timeline

![เงินกู้ 1 ราย มีข้อมูล 6 กลุ่ม เรียงตามเวลา](images/data-dictionary/00-map.svg)

Only the first box may feed the PD model. Details: [feature_availability.md](feature_availability.md).

```mermaid
flowchart LR
    A["Application<br/>income, DTI, FICO"] --> B["Pricing<br/>grade, rate"]
    B --> C["Repayment<br/>payments, balance"]
    C --> D["Outcome<br/>status, recoveries"]
    A --> U1[PD features]
    B --> U2[Benchmark and pricing]
    C --> U3[EAD]
    D --> U4[PD target and LGD]
```

## 5. PD, LGD, EAD and ECL

```mermaid
flowchart LR
    F[Application features] --> PD[PD: how likely?]
    R[Recoveries and fees] --> LGD[LGD: what share is lost?]
    E[Funded amount and principal repaid] --> EAD[EAD: how much is owed?]
    EAD -- Denominator --> LGD
    PD --> ECL[ECL = PD x LGD x EAD]
    LGD --> ECL
    EAD --> ECL
```

## 6. Credit decision workflow

![แบ่งผู้สมัครเป็น 3 โซน](images/explain/13-zones.svg)

Thresholds come from the analysis in Step 13.

```mermaid
flowchart TD
    A[New application] --> V{Data valid?}
    V -- No --> Q[Ask for correction]
    V -- Yes --> S[Calculate PD and score]
    S --> C{Score band}
    C -- High --> E{Does interest cover expected loss?}
    C -- Middle --> M[Manual review]
    C -- Low --> R[Reject with reason codes]
    E -- Yes --> OK[Approve]
    E -- No --> M
```

## 7. Portfolio risk management

```mermaid
flowchart LR
    L[Loan-level ECL] --> G[Group by grade, purpose, state and vintage]
    G --> C[Concentration]
    G --> V[Vintage curves]
    G --> P[Loss versus return]
    L --> ST[Stress scenarios]
    C --> D[Portfolio report]
    V --> D
    P --> D
    ST --> D
    D --> A[Adjust limits and cut-offs]
```

## 8. Model monitoring loop

![ต้องสอนโมเดลใหม่ไหม?](images/explain/18-retrain.svg)

Drift appears at once; actual defaults take months. Watch both.

```mermaid
flowchart LR
    N[New applications] --> M[Model in use]
    M --> F[Fast: input and score drift]
    M --> S[Slow: actual defaults and calibration]
    F --> T{Threshold crossed?}
    S --> T
    T -- No --> M
    T -- Yes --> I[Investigate]
    I --> R[Retrain and revalidate]
    R -- New version --> M
```

## Where files live

![ข้อมูลเดินทางยังไง?](images/explain/doc-setup.svg)

Colab is wiped after each session, so anything worth keeping goes elsewhere.

| What | Where | In Git? |
|---|---|---|
| Notebooks, docs, later `src/` | GitHub | Yes |
| Raw `.csv.gz` | Drive: `MyDrive/Personal Projects/Lending Club Loan Data/Data` | No |
| Processed Parquet | Drive: `.../Lending Club Loan Data/Processed` | No |
| PD feature list and WoE fits (`selected_features.joblib`) | Drive: `.../Lending Club Loan Data/Models` | No |
| Trained models | Drive: `.../Lending Club Loan Data/Models` | No |
| Final figures and reports | `reports/` | Yes |
| Kaggle credentials | Colab Secrets | Never |

Rules: each notebook starts by mounting Drive and loading the previous step's file, and ends by saving its own. Model files carry a version and date, for example `pd_logistic_v1_YYYYMMDD`. Folders such as `reports/`, `src/` and `app/` are created when a step first needs them.
