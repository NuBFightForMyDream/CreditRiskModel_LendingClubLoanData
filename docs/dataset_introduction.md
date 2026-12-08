# Dataset Introduction

Source: [Lending Club 2007 to 2018 Q4 on Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club)

> **Nothing here has been checked against the file yet.** "Published" means public sources report it. "Pending" means we must check it. Step 02 turns both into "Verified".

## The two files

![Accepted loans, 151 columns, have outcomes and are used. Rejected applications, 9 columns, have none and are not used for now](images/readme/05-two-files.svg)

| File | One row is | Reported size | Use | Status |
|---|---|---|---|---|
| Accepted loans | One issued loan | About 2.26 million rows, 151 columns | Main dataset | Published |
| Rejected applications | One declined application | Far more rows, about 9 columns | Optional, selection bias only | Pending |

The two files appear to share no ID, so they cannot be joined row by row.

**One row is one loan, not one person.** The same borrower may appear more than once.

## What one row looks like

![เงินกู้ 1 ราย มีข้อมูล 6 กลุ่ม เรียงตามเวลา](images/data-dictionary/00-map.svg)

An invented row, shortened:

| `loan_amnt` | `term` | `annual_inc` | `dti` | `fico_range_low` | `issue_d` | `loan_status` | `total_rec_prncp` | `recoveries` |
|---:|---|---:|---:|---:|---|---|---:|---:|
| 10,000 | 36 months | 55,000 | 18.2 | 690 | Mar-2014 | Charged Off | 2,944 | 800 |

The first six values are known when the loan is issued. The last three are the ending of the story. **A row mixes the beginning and the end**, which makes leakage very easy.

## It is a snapshot, not a history

![ข้อมูลนี้เป็นรูปถ่าย ไม่ใช่หนัง](images/explain/doc-snapshot.svg)

We see each loan once, at the end of the data. There is no month-by-month payment table.

| We can see | We cannot see |
|---|---|
| Whether a finished loan was repaid | The exact default date |
| Total principal repaid | The balance in each month |
| Total recovered | When each recovery arrived |
| Status on the snapshot date | Past late payments that were caught up |

**Recent loans have no ending yet.** This is the reason for proposing loans issued from 2012 to 2015.

![36-month loans by issue year: those issued after 2015 are unfinished when the data ends](images/which-loans.svg)

The gaps in the table are why LGD and EAD need proxies and IFRS 9 staging can only be simulated.

## Check in Step 02

- [ ] File names, row counts and column counts
- [ ] Unique loan ID, duplicates and non-data footer rows
- [ ] First and last `issue_d`; last `last_pymnt_d` (the real end of the data)
- [ ] All `loan_status` values and counts
- [ ] Missing values **by issue year**: some credit bureau columns may exist only for later years
- [ ] Whether `recoveries` is before or after `collection_recovery_fee`
- [ ] Whether `total_rec_prncp` excludes recoveries
- [ ] Share of 36-month loans by issue year that have a final outcome
