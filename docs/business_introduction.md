# Business Introduction

## What Lending Club did

Lending Club ran an online marketplace for personal loans in the United States. Someone who needed money, often to pay off credit cards, applied online. Investors supplied the money and earned the interest.

![Investors fund borrowers through Lending Club and take the loss if payments stop](images/lending-model.svg)

| Party | What they do | How they gain | What they can lose |
|---|---|---|---|
| Borrower | Takes a fixed-rate loan and repays it monthly | Cash now, often at a lower rate than a credit card | Credit standing, if they stop paying |
| Lending Club | Screens applicants, sets the grade and rate, collects payments | Origination and servicing fees | Reputation and future business |
| Issuing bank (mainly WebBank) | Legally makes the loan, then sells it | Fees | Little, because the loan is sold |
| Investor | Funds the loan | Interest | The unpaid balance |

The platform stopped offering notes to retail investors in 2020 and became part of a bank in 2021. This dataset covers the marketplace years only.

## The business problem

![คูณ 3 ตัวเข้าด้วยกัน ได้เงินที่คาดว่าจะเสีย](images/steps/step-12-idea.svg)

The loans are **unsecured**: there is no house or car to take back. When a borrower stops paying, most of the remaining balance may be lost.

So for every application, a lender needs three answers:

1. Will this person repay? (**PD**)
2. If not, how much will they still owe? (**EAD**)
3. How much of that will we lose? (**LGD**)

Multiplied together, they give the expected loss in dollars (**ECL**).

## Why this is a balance

![ปล่อยง่ายไปก็แย่ เข้มไปก็แย่](images/explain/doc-policy.svg)

Suppose a lender makes 100 loans of $10,000. These numbers are illustrative.

| Policy | Loans approved | Defaults | Interest earned | Credit losses | Result |
|---|---:|---:|---:|---:|---:|
| Approve everyone | 100 | 20 | $150,000 | $127,000 | $23,000 |
| Approve the safer 70 | 70 | 8 | $110,000 | $51,000 | $59,000 |
| Approve the safest 20 | 20 | 1 | $30,000 | $6,000 | $24,000 |

Too loose and losses eat the interest. Too strict and there is too little business. Step 13 looks for the middle.

## Our point of view

![ถามทุกคอลัมน์ว่า 'วันที่เขามาขอกู้ รู้ค่านี้หรือยัง?'](images/steps/step-02-idea-leakage.svg)

This project acts as **a lender deciding whether to approve an application**, using only what is known on the application date. This choice decides which columns the model may use. See [feature_availability.md](feature_availability.md).

## Who would use the results

| Stakeholder | Question they ask | Answered in |
|---|---|---|
| Underwriting | Should we approve this person? | Steps 09, 13 |
| Pricing | What rate covers the risk? | Step 13 |
| Finance | How much loss should we set aside? | Step 12 |
| Portfolio management | Where is the risk concentrated? | Steps 14, 15 |
| Model validation | Can we trust this model? | Steps 08, 16, 18 |
