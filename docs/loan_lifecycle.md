# Loan Lifecycle

```mermaid
flowchart LR
    A[Application] --> B{Approved?}
    B -- No --> R[Rejected]
    B -- Yes --> C[Loan issued]
    C --> D[Monthly payments]
    D --> E[Fully paid]
    D --> F[Payment missed]
    F -- Catches up --> D
    F -- Keeps missing --> G[Default]
    G --> H[Charged off]
    H --> I[Recoveries, if any]
```

A charge-off is an accounting step. The borrower usually still owes the money, which is why some is recovered later.

## Stage by stage

![One loan: apply, assess, fund, repay. It ends Fully Paid after 36 payments, or Charged Off when payments stop](images/readme/02-one-loan.svg)

| Stage | What happens | What we learn | Use in this project |
|---|---|---|---|
| Application | Borrower states income, purpose and amount; credit report is pulled | Income, DTI, FICO, credit history | PD features |
| Approval and pricing | Lender sets a grade and interest rate | Grade, rate, installment | Benchmark (see [open decisions](assumptions_and_limitations.md#open-decisions)) |
| Issue | Money is sent | Issue date, funded amount | Time split |
| Repayment | Equal monthly payments | Payments to date | Never a PD feature |
| Late | One or more payments missed | Days past due | Status at the snapshot only |
| Default and charge-off | Lender gives up expecting normal payment | Outcome | PD target |
| Recovery | Some money may be collected later | Amount recovered | LGD |

## How a loan is repaid

![เงินที่จ่ายแต่ละงวด ไปไหน?](images/explain/11-payment-split.svg)

Example: $10,000 at 12% a year for 36 months. The payment is **$332.14** each month.

| After payment | Interest part | Principal part | Balance left |
|---:|---:|---:|---:|
| 1 | $100.00 | $232.14 | $9,767.86 |
| 12 | $73.15 | $258.99 | $7,055.84 |
| 24 | $40.30 | $291.84 | $3,738.30 |
| 36 | $3.29 | $328.85 | $0.00 |

![Loan balance over 36 months: stopping after payment 12 leaves $7,056 owed](images/loan-balance.svg)

Early payments are more interest; later ones are more principal. So **a borrower who defaults early leaves a much bigger balance**. That is why EAD is not simply the loan amount.

## Loan status and proposed target

![กลุ่ม 6: ตอนจบมี 3 แบบ](images/data-dictionary/06-loan-status.svg)

Status names and meanings are pending verification in Step 02. The labels are a proposal to confirm in Step 01.

| `loan_status` | Meaning | Proposed label |
|---|---|---|
| Fully Paid | Repaid in full, on time or early | Good (0) |
| Charged Off | Lender no longer expects payment | Bad (1) |
| Default | Long overdue, not yet charged off | Bad (1) |
| Late (31-120 days) | Seriously late at the snapshot | Excluded: outcome unknown |
| Late (16-30 days), In Grace Period | Slightly late | Excluded: outcome unknown |
| Current | Still paying | Excluded: outcome unknown |
| Does not meet the credit policy... | Older loans outside later policy | Excluded, pending decision |

Excluding "Current" loans is only safe in issue years where nearly all loans have finished. See right censoring in [assumptions_and_limitations.md](assumptions_and_limitations.md).
