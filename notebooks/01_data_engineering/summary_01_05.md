# Data Engineering Summary

Steps 01–05 define the default target, prepare the Lending Club data, explore default patterns, and build features for modeling.

| Step | What we did | Key result |
| --- | --- | --- |
| [01 · Business Understanding](01_business_understanding.ipynb) | Defined default over the full 36-month loan term using information available at application. Labeled `Fully Paid` as 0 and `Charged Off` or `Default` as 1. | Set the split by issue year. Train on 2012–2013, validate on 2014, and test on 2015. |
| [02 · Data Acquisition](02_data_acquisition.ipynb) | Converted accepted loans to `loans_raw.parquet` and checked loan IDs, outcome coverage, and missing values. | Found 2,260,668 unique loan IDs and 589,635 loans with 36-month terms issued in 2012–2015, before the final filters. |
| [03 · Data Cleaning](03_data_cleaning.ipynb) | Filtered to individual 36-month loans with known outcomes, standardized dates and categories, and created `default_flag`. | Retained 589,249 loans. Wrote `loans_clean.parquet` for modeling and `loans_outcomes.parquet` for grade and payment analysis. |
| [04 · Exploratory Data Analysis](04_eda.ipynb) | Profiled loans from 2012–2015, then compared default rates by feature, grade, and issue quarter in the 2012–2013 training cohort. | FICO showed the largest default-rate gap among the six numeric features. The heatmap peaked at 21.9% across 6,430 loans with FICO 660–670 and DTI above 23.66% through 34.99%. |
| [05 · Feature Engineering](05_feature_engineering.ipynb) | Built 12 features for affordability, credit history, and borrower stability. Documented 33 source and engineered fields in the feature register. | In the 2012–2013 training cohort, the default rate rose from 10.25% in the lowest loan-to-income group to 16.66% in the highest, a gap of 6.41 percentage points. |

> **Time split (D5)** เราแบ่งตามปีที่ปล่อยกู้เพื่อจำลองการใช้อดีตทำนายอนาคต ตอนสำรวจว่าอะไรสัมพันธ์กับการเบี้ยวจึงดูเฉพาะปี 2012–2013 และเก็บปี 2015 ไว้ทดสอบขั้นสุดท้าย

## Graphics

### 01 · Cost of default

![Illustrative loan showing how principal repayment and recoveries affect the loss after default](../../docs/images/readme/03-cost-of-default.svg)

### 02 · Outcome coverage

![Share of 36-month loans with final outcomes by issue year](../../docs/images/data-engineering/02-outcome-coverage-by-year.png)

### 03 · Loan counts after cleaning

![Number of loans remaining after each cleaning filter](../../docs/images/data-engineering/03-loan-counts-after-cleaning.png)

> **Which file to use** `loans_clean.parquet` ใช้สร้างตัวแปรและโมเดล ส่วน `loans_outcomes.parquet` ใช้ดูเกรดและข้อมูลการชำระย้อนหลัง เชื่อมสองไฟล์ด้วย `id` เมื่อต้องวิเคราะห์ผล

### 04 · Default patterns

![Default rates across six borrower and loan characteristics](../../docs/images/data-engineering/04-default-rates-by-feature.png)

![Default rate and loan count by FICO score band and debt-to-income band](../../docs/images/data-engineering/04-default-rates-by-fico-and-dti.png)

![Default rates by issue quarter and grade, including the Grade G spike in 2013Q2](../../docs/images/data-engineering/04-default-rates-by-quarter-and-grade.png)

**Grade G in 2013Q2**  
The 100% default rate came from a single loan that defaulted (1 of 1).

> เวลาอ่านกราฟให้ดูจำนวนสินเชื่อควบคู่กับเปอร์เซ็นต์ด้วย สำหรับ Grade G ใน 2013Q1 ไม่มีสินเชื่อเลย กราฟจึงเว้นแท่งไว้เพราะคำนวณอัตราไม่ได้

### 05 · Loan-to-income ratio

![Default rates rise across five loan-to-income groups in the 2012–2013 training cohort](../../docs/images/data-engineering/05-default-rate-by-loan-to-income.png)

> **Reading the ratio** `loan_to_income` คือยอดกู้หารด้วยรายได้ต่อปี เช่น กู้ $10,000 และมีรายได้ปีละ $60,000 จะได้ 16.7% ส่วน `payment_to_income` ใช้ค่างวดหารด้วยรายได้ต่อเดือน

**Next step**  
Run the full feature comparison on the 2012–2013 training cohort and export `loans_features.parquet` for all years 2012–2015. Then use it in [Step 06 · Data Splitting & Feature Selection](../02_credit_risk_modeling/06_feature_selection.ipynb).
