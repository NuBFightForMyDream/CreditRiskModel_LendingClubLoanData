# Phase 00 — Foundation & Business Understanding

## 1. What Are We Doing?

ทำความเข้าใจ **ธุรกิจปล่อยกู้และข้อมูลที่มี** ก่อนเริ่มเขียนโค้ด ใช้เวลาอ่านราว 45 นาที

ถ้าไม่รู้ว่าผู้ให้กู้ได้เงินและเสียเงินตอนไหน จะตีความตัวเลขใน 18 ขั้นหลังจากนี้ไม่ได้

## 2. Overview

![ภาพรวม Phase 00: 8 เรื่องที่ต้องเข้าใจก่อนเริ่ม Step 01](../../docs/images/steps/phase-00-overview.svg)

| ใช้ | ได้ |
|---|---|
| เอกสารใน [docs/](../../docs/) (ภาษาอังกฤษ) หรือ [คู่มือ PDF ภาษาไทย](../../docs/document/thai/) | เข้าใจ PD, LGD, EAD, ECL และโหลดข้อมูลไว้ใน Drive แล้ว |

## 3. Objectives

- **คำถามธุรกิจ:** เวลาคนเบี้ยว ใครเสียเงิน และเสียเท่าไร?
- **เทคนิค:** รู้ว่าแต่ละคอลัมน์บอกอะไร และรู้ค่าเมื่อไร
- **การเงิน:** อธิบาย PD, LGD, EAD, ECL ด้วยคำของตัวเองได้
- **ส่งต่อ:** ความเข้าใจสำหรับตัดสินใจ D1–D6 ใน Step 01

## 4. Step-by-Step Tasks

### Task 01 — Introduction to Lending Club

**ทำอะไร:** อ่าน [Business introduction](../../docs/business_introduction.md) หัวข้อแรก

**ทำไม:** ต้องรู้ว่าใครเป็นใครก่อน: คนกู้ นักลงทุน และตัวกลาง

![Investors fund loans through Lending Club and borrowers repay them. If a borrower stops paying, investors take the loss](../../docs/images/readme/01-lending.svg)

**Insight ที่ควรได้:** เงินมาจากนักลงทุน ไม่ใช่ Lending Club

**ผลลัพธ์:** ตอบได้ว่าใครเสียเงินเมื่อคนกู้เบี้ยว

### Task 02 — Lending business model

**ทำอะไร:** อ่าน [Business introduction](../../docs/business_introduction.md) ส่วนที่เหลือ

**ทำไม:** เพื่อเข้าใจว่าทำไมปล่อยง่ายไปก็แย่ เข้มไปก็แย่

![ปล่อยง่ายไปก็แย่ เข้มไปก็แย่](../../docs/images/explain/doc-policy.svg)

**Insight ที่ควรได้:** กำไรสูงสุดอยู่ตรงกลาง ไม่ใช่ที่ความเสี่ยงต่ำสุด

**ผลลัพธ์:** อธิบายตารางนโยบาย 3 แบบในเอกสารได้

### Task 03 — Loan lifecycle

**ทำอะไร:** อ่าน [Loan lifecycle](../../docs/loan_lifecycle.md)

**ทำไม:** แต่ละช่วงของเงินกู้ให้ข้อมูลไม่เหมือนกัน

![One loan: apply, assess, fund, repay. It ends Fully Paid after 36 payments, or Charged Off when payments stop](../../docs/images/readme/02-one-loan.svg)

**Insight ที่ควรได้:** เบี้ยวเร็วค้างเยอะ เพราะเงินต้นยังลดไปไม่มาก

**ผลลัพธ์:** เล่าชีวิตเงินกู้ 1 ก้อน ตั้งแต่สมัครจนจบได้

### Task 04 — Dataset introduction

**ทำอะไร:** อ่าน [Dataset introduction](../../docs/dataset_introduction.md) แล้วรัน [setup notebook](00_setup.ipynb) เพื่อโหลดข้อมูล

**ทำไม:** ต้องรู้ว่าข้อมูลมีอะไรและขาดอะไร

![ข้อมูลนี้เป็นรูปถ่าย ไม่ใช่หนัง](../../docs/images/explain/doc-snapshot.svg)

**Insight ที่ควรได้:** เราเห็นเงินกู้แต่ละก้อนครั้งเดียวตอนจบ ไม่มีประวัติรายเดือน LGD และ EAD จึงต้องประมาณ

**ผลลัพธ์:** ไฟล์ข้อมูลใน Drive

### Task 05 — Financial terminology

**ทำอะไร:** อ่าน [Financial concepts](../../docs/financial_concepts.md) ข้อ 1 (ข้ออื่นกลับมาอ่านเมื่อถึงขั้นที่ใช้)

**ทำไม:** เป็นคำที่จะเจอทุกขั้น

![กลุ่ม 2: นาย A จ่ายไหวไหม?](../../docs/images/data-dictionary/02-income.svg)

**Insight ที่ควรได้:** DTI คือภาระหนี้ต่อรายได้, FICO คือคะแนนเครดิต, charge-off คือผู้ให้กู้ลงบัญชีเป็นขาดทุน

**ผลลัพธ์:** แปลคำเหล่านี้เป็นภาษาง่าย ๆ ได้

### Task 06 — Dataset column categorization

**ทำอะไร:** อ่าน [Data dictionary](../../docs/data_dictionary.md)

**ทำไม:** 151 คอลัมน์จำไม่ไหว แต่จำเป็นกลุ่มได้

![เงินกู้ 1 ราย มีข้อมูล 6 กลุ่ม เรียงตามเวลา](../../docs/images/data-dictionary/00-map.svg)

**Insight ที่ควรได้:** แบ่งได้ 5 กลุ่ม: เงินกู้ การเงิน ข้อมูลส่วนตัว ประวัติเครดิต และการจ่ายคืน

**ผลลัพธ์:** เห็นชื่อคอลัมน์แล้วบอกกลุ่มได้

### Task 07 — Feature availability timeline

**ทำอะไร:** อ่าน [Feature availability](../../docs/feature_availability.md)

**ทำไม:** ใช้ข้อมูลที่ยังไม่เกิด โมเดลจะเห็นเฉลย (leakage)

![ถามทุกคอลัมน์ว่า 'วันที่เขามาขอกู้ รู้ค่านี้หรือยัง?'](../../docs/images/steps/step-02-idea-leakage.svg)

**Insight ที่ควรได้:** คำถามเดียวที่ต้องจำ: **วันที่มาขอกู้ รู้ค่านี้หรือยัง?**

**ผลลัพธ์:** ตอบได้ว่าทำไม `recoveries` ใช้ทำนายไม่ได้

### Task 08 — Relationship between PD, LGD, EAD and ECL

**ทำอะไร:** อ่าน [Financial concepts](../../docs/financial_concepts.md) ข้อ 2–5 แล้วดู [ข้อจำกัดและ D1–D6](../../docs/assumptions_and_limitations.md)

**ทำไม:** ทั้งโปรเจกต์คือการหา 3 ตัวนี้มาคูณกัน

![คูณ 3 ตัวเข้าด้วยกัน ได้เงินที่คาดว่าจะเสีย](../../docs/images/steps/step-12-idea.svg)

**Insight ที่ควรได้:** ECL = PD × LGD × EAD คือ **โอกาสเบี้ยว × % ที่เสีย × หนี้ที่ค้าง**

**ผลลัพธ์:** คิด ECL ของเงินกู้ 1 ก้อนด้วยมือได้

## 5. Results & Key Insights

ตอบได้โดยไม่เปิดดู:

- [ ] ใครเสียเงิน เมื่อคนกู้ Lending Club หยุดจ่าย?
- [ ] ทำไม EAD มักน้อยกว่ายอดกู้?
- [ ] เงินกู้ที่ PD 10%, LGD 80%, EAD \$5,000 มี ECL เท่าไร?
- [ ] ทำไม `recoveries` ใช้ทำนาย PD ไม่ได้?
- [ ] ทำไมเงินกู้สถานะ Current นับเป็น Good ไม่ได้?

## 6. Next Step

เข้าใจธุรกิจแล้ว ขั้นต่อไป **ตกลงให้ชัดว่าจะทำนายอะไร ของใคร และทำนายวันไหน**

**Next:** [Step 01: Business Understanding](../01_data_engineering/01_business_understanding.ipynb)
