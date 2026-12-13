# Roadmap

6 phase 18 ขั้น รายละเอียดและเกณฑ์ "เสร็จเมื่อ" ของแต่ละขั้นอยู่ในโน้ตบุ๊กของขั้นนั้น ส่วนแผนภาพระบบอยู่ใน [architecture](architecture.md)

![แผนที่ 18 ขั้น: PD, LGD และ EAD สร้างแยกกัน แล้วมารวมกันที่ Step 12](images/project-map.svg)

## ลำดับการทำ

ทำตามเลขได้เลย ไม่มีขั้นไหนต้องรอขั้นหลัง

- **Step 01–06 เป็นเส้นตรง** แต่ละขั้นใช้ผลของขั้นก่อนหน้า
- **หลัง Step 06 แยกเป็น 3 ทาง:** PD (07–09), LGD (10) และ EAD (11)
- **Step 12 รวมทั้งสามทาง** เป็น ECL

**แกนหลัก:** Step 01–13 **ส่วนเสริม:** Step 14–18

## Phase 00: Foundation & Business Understanding

อ่านพื้นฐานและโหลดข้อมูล เริ่มที่ [Phase 00](../notebooks/00_setup/README.md)

## Phase 01: Data Engineering & Analytics

![ถามทุกคอลัมน์ว่า 'วันที่เขามาขอกู้ รู้ค่านี้หรือยัง?'](images/steps/step-02-idea-leakage.svg)

| Step | คำถาม | ต้องเสร็จก่อน | ได้ | ข้อมูล |
|---|---|---|---|---|
| [01 Business Understanding](../notebooks/01_data_engineering/01_business_understanding.ipynb) | ทำนายอะไร ของใคร วันไหน? | Phase 00 | นิยาม Good/Bad, ช่วงปี, D1–D6 | ตรง |
| [02 Data Acquisition & Understanding](../notebooks/01_data_engineering/02_data_acquisition.ipynb) | ปีไหน คอลัมน์ไหน ใช้ได้จริง? | 01 | `loans_raw.parquet`, คอลัมน์ที่ใช้ได้ | ตรง |
| [03 Data Cleaning & Preprocessing](../notebooks/01_data_engineering/03_data_cleaning.ipynb) | ใครเบี้ยว ใครคืนครบ? | 02 | `loans_clean.parquet`, `loans_outcomes.parquet` | ตรง |
| [04 Exploratory Data Analysis](../notebooks/01_data_engineering/04_eda.ipynb) | คนเบี้ยวกับคนคืนครบต่างกันตรงไหน? | 03 | กราฟ และข้อค้นพบ 5 ข้อ | ตรง |
| [05 Feature Engineering](../notebooks/01_data_engineering/05_feature_engineering.ipynb) | คนนี้ผ่อนไหวไหม? | 04 | `loans_features.parquet` | สร้าง feature |

## Phase 02: Credit Risk Modeling

![โมเดลรวมทุกเบาะแส ออกมาเป็น 'โอกาสเบี้ยว' ตัวเดียว](images/steps/step-07-idea.svg)

| Step | คำถาม | ต้องเสร็จก่อน | ได้ | ข้อมูล |
|---|---|---|---|---|
| [06 Data Splitting & Feature Selection](../notebooks/02_credit_risk_modeling/06_feature_selection.ipynb) | feature ไหนผ่านเกณฑ์จากข้อมูลปี 2012? | 05 | `train`, `valid`, `test_oot`, `selected_features.joblib` ที่มี WoE สองชุด | ตรง |
| [07 Probability of Default Modeling](../notebooks/02_credit_risk_modeling/07_pd_modeling.ipynb) | โอกาสเบี้ยวกี่ %? | 06 | โมเดล PD | ตรง |
| [08 Model Evaluation & Validation](../notebooks/02_credit_risk_modeling/08_model_validation.ipynb) | โมเดลยังแม่นกับปีใหม่ไหม? | 07 | คำตัดสินพร้อมหลักฐาน | ตรง |
| [09 Credit Scorecard Development](../notebooks/02_credit_risk_modeling/09_credit_scorecard.ipynb) | แปลงเป็นคะแนนยังไง? | 08 | ตารางคะแนน และ bands | ตรง |

รัน Step 06 ถึง Task 05 เพื่อสร้าง `selected_features.joblib` ก่อนเริ่ม Step 07 จูนบนปี 2013 แล้วค่อยเปรียบเทียบและเลือกโมเดลบนปี 2014 Step 08 ใช้ปี 2015 ทดสอบโมเดลที่เลือกแล้ว [รายละเอียดการแบ่งชุดข้อมูล](assumptions_and_limitations.md#pd-time-split)

## Phase 03: Financial Risk Modeling

![คูณ 3 ตัวเข้าด้วยกัน ได้เงินที่คาดว่าจะเสีย](images/steps/step-12-idea.svg)

| Step | คำถาม | ต้องเสร็จก่อน | ได้ | ข้อมูล |
|---|---|---|---|---|
| [10 Loss Given Default Modeling](../notebooks/03_financial_risk_modeling/10_lgd_modeling.ipynb) | เบี้ยวแล้วเสียกี่ %? | 06 | ตาราง LGD | proxy |
| [11 Exposure at Default Estimation](../notebooks/03_financial_risk_modeling/11_ead_estimation.ipynb) | ตอนเบี้ยวค้างเท่าไร? | 06 | ตาราง EAD | proxy |
| [12 Expected Credit Loss Calculation](../notebooks/03_financial_risk_modeling/12_ecl_calculation.ipynb) | คาดว่าจะเสียกี่ดอลลาร์? | 08, 10, 11 | `ecl_loan_level.parquet` | proxy |

## Phase 04: Business & Portfolio Strategy

![ไม่เข้มไป ไม่หลวมไป: หาจุดที่กำไรสูงสุด](images/steps/step-13-idea.svg)

| Step | คำถาม | ต้องเสร็จก่อน | ได้ | ข้อมูล |
|---|---|---|---|---|
| [13 Credit Decision Strategy](../notebooks/04_business_strategy/13_credit_decision.ipynb) | อนุมัติใครถึงกำไรสุด? | 09, 12 | นโยบายอนุมัติ | จำลอง |
| [14 Portfolio Risk Management](../notebooks/04_business_strategy/14_portfolio_analysis.ipynb) | ความเสี่ยงกระจุกตรงไหน? | 12 | ภาพรวมความเสี่ยง | ตรง |
| [15 Stress Testing & Scenario Analysis](../notebooks/04_business_strategy/15_stress_testing.ipynb) | เศรษฐกิจแย่ เสียเพิ่มเท่าไร? | 14 | ECL แต่ละสถานการณ์ | ข้อมูลภายนอก |

## Phase 05: Deployment & Governance

![กรอกข้อมูล กดปุ่มเดียว เห็นคะแนน ผล และเหตุผล](images/steps/step-17-idea.svg)

| Step | คำถาม | ต้องเสร็จก่อน | ได้ | ข้อมูล |
|---|---|---|---|---|
| [16 Explainable AI & Model Governance](../notebooks/05_deployment_governance/16_explainable_ai.ipynb) | ตัดสินจากอะไร ยุติธรรมไหม? | 08, 10, 11 | เหตุผล และ Model card | ตรง |
| [17 Deployment & Dashboard](../notebooks/05_deployment_governance/17_deployment.ipynb) | ให้คนอื่นลองใช้ยังไง? | 13–16 | แอป Streamlit | จำลอง |
| [18 Model Monitoring](../notebooks/05_deployment_governance/18_model_monitoring.ipynb) | รู้ได้ยังไงว่าโมเดลเริ่มพัง? | 17 | แผนติดตามโมเดล | จำลอง |

## ช่อง "ข้อมูล" หมายถึงอะไร

| คำ | แปลว่า |
|---|---|
| ตรง | ข้อมูลตอบได้ตรง ๆ |
| สร้าง feature | ต้องคำนวณจากคอลัมน์ที่มี |
| proxy | ไม่มีข้อมูลตรง ต้องประมาณ |
| ข้อมูลภายนอก | ต้องหาข้อมูลเศรษฐกิจเพิ่ม |
| จำลอง | มีตัวเลขสมมติ ใช้กับธุรกิจจริงไม่ได้ |
