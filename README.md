<p align="center"><img src="images/chapter1-1.png" width="420" alt="YOLTRIX Chapter 1: Most converters extract. YOLTRIX proves."></p>

# YOLTRIX™: AI suggests. Verification proves.

YOLTRIX is a bookkeeping tool I'm building. It turns a bank statement PDF into books you can trust. It doesn't just extract the lines; it **proves** them first.

**▶ Live showcase:** https://anwar-ali-data.github.io/yoltrix/  
**▶ Try the demo yourself:** https://anwar-ali-data.github.io/yoltrix/demo/

## Chapter 1: PDF conversion that proves itself

Before a single line goes into the books, every statement is checked three ways:

1. **The bank's own totals.** Money in, money out and the closing balance must match to the cent.
2. **The running balance on every row.** Previous balance − money out + money in = the printed balance.
3. **A second, independent reader.** A different PDF engine reads the statement again, and every value must be found twice.

The result is a clean Excel workbook, or a CSV ready for QuickBooks or Xero. If anything disagrees, YOLTRIX shows which line and why, and the statement never leaves the computer.

| Before: the bank's PDF | After: proved, then converted |
|---|---|
| <img src="images/chapter1-1.png" width="300"> | <img src="images/chapter1-3.png" width="300"> |

## What the demo lets you do

You act as the bookkeeper for an imaginary renovation contractor and close October 2026 in five steps:

1. **Read and verify** the statement (10 checks)
2. **Categorise**: the clear lines are sorted automatically, and the unclear ones become questions for the client
3. **Reconcile** to a $0.00 difference
4. **Close** the month with a required reason for every sign-off
5. **See November**: how the system learns from October's answers (illustrative)

## Principles

- **Privacy first.** Client statements stay on the computer, and any cloud AI use requires the client's written consent and Canadian hosting.
- **AI suggests, the accountant decides.** Every category comes with its reason, and nothing is booked as certain when it isn't.
- **Every figure is explained.** Each check shows how it was done.

## Roadmap

| Module | Status |
|---|---|
| Bank statement reading and verification | Built |
| Categorisation, reconciliation and month-end close | Built |
| Receivables | Started |
| Construction (companies, projects, subcontracts) | Started |
| Fixed assets | Next |
| Inventory | Next |
| Treasury | Next |

## About this repository

This repository is a **public showcase**. It holds the showcase page, the interactive demo and images. The YOLTRIX application itself is kept private.

**Every company, bank, person and figure shown here is imaginary**, created for demonstration. No client data appears anywhere in this repository.

## The builder

I'm **Anwar Ali**, a finance and accounting professional with 22+ years of experience, most recently as a Finance Manager. In Canada I completed the Applied AI Solutions Development Program at George Brown College, and I'm now finishing the Cloud Computing Technologies program there (Azure and AWS).

YOLTRIX is where those come together: finance that AI can speed up and verification can prove.

**Connect:** [linkedin.com/in/anwar-ali-07484083](https://www.linkedin.com/in/anwar-ali-07484083/)

---
<sub>YOLTRIX™ is a work in progress. Screens marked "illustrative" or "next" show planned behaviour, not finished features.</sub>
