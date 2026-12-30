# Invoice Matching Agent

An AI agent that reads an invoice email, checks it against purchase orders (POs), and decides whether to **approve** it, **flag** a problem, or send it to a **human**. It logs every decision with a reason.

**Personal project. All companies, invoices and POs are invented.**

**Built with:** Python, Google Colab, Gemini API (`gemini-3.5-flash-lite`), pandas

## The problem

Before a company pays an invoice, someone needs to check that the order exists, the amount and supplier match, and it hasn't already been submitted.

**Without an agent**, a person opens every invoice and checks it by hand, including the ones with nothing wrong. Fixed-rule code can compare neat data, but it struggles when each supplier writes their email differently.

**With this agent**, clean invoices are approved, and people only see the exceptions, with the reason already written down.

## How it works

Think of the AI as a new employee, the tools as its calculator and filing cabinet, and the rules as the company policy.

```mermaid
flowchart TD
    A[Invoice email] --> B[AI chooses a tool]
    B --> C[Python runs the tool]
    C --> D[AI reads the result]
    D -->|Needs more facts| B
    D -->|Ready to decide| E[Log decision and reason]
    E --> F[APPROVE]
    E --> G[FLAG]
    E --> H[HUMAN]
```

The AI chooses which tool to use next. Python does the calculations, so the AI never has to do the maths.

| Tool | What it covers |
|---|---|
| `lookup_po` | Rule 3: PO missing or not found |
| `check_duplicate` | Rule 2: duplicate invoice |
| `compare_to_po` | Rules 1, 4 and 5: amount, supplier name, over $1,000 |
| `log_decision` | Saves the outcome and reason |

## Decision rules

| # | Check | Outcome | Why |
|---|---|---|---|
| 1 | Amount is more than 2% above or below the PO | FLAG | Smaller gaps aren't worth the checking time |
| 2 | Same supplier and invoice number seen before | FLAG | It may be a duplicate |
| 3 | PO number is missing or not found | HUMAN | Someone must confirm the order exists |
| 4 | Supplier name differs from the PO | FLAG | It may be a naming difference or the wrong supplier |
| 5 | Invoice is above $1,000 | HUMAN | A mistake on a large payment costs more |
| - | None of the above | APPROVE | |

- **FLAG** means something is wrong and needs fixing.
- **HUMAN** means something is missing or the risk is high, so a person must confirm.
- If both apply, **FLAG wins**, so the known problem is fixed before a manager spends time on it.

## Example: invoice 10

> Invoice INV-010 from Orbanne Devices, PO-107, tablets and delivery: $1,500 in total.

1. **Get the facts:** it isn't a duplicate. PO-107 exists for $1,200, and the supplier matches. The invoice is 25% above the PO and over $1,000.
2. **Apply the rules:** Rule 1 says FLAG and Rule 5 says HUMAN. FLAG wins.
3. **Log it:** FLAG, with both reasons.

## Test results

I wrote the expected answer for 10 invoices before running the agent, then compared the results.

| Run | Correct outcomes | What the steps showed |
|---|---|---|
| 1 | 10 out of 10 | For an invoice with no PO number, the agent searched for the invoice number instead. The outcome was still right, but the step was wrong. |
| 2, after adding one instruction | 10 out of 10 | The agent skipped the PO lookup, as it should. |

The score alone would have hidden that mistake. It only showed up when reviewing the agent's steps one by one.

## Limits

- The test set is small: 10 invented invoices, with emails written for this test. It doesn't show how accurate the agent would be on real invoices.
- I tested the fix on the same invoices that revealed the problem.
- With neat data and rules this clear, plain code could do the whole job. AI becomes useful when invoices arrive as messy text and the next step depends on what it finds.
- The agent only logs decisions. It doesn't make payments or contact suppliers.

## What I delivered

- A working agent with four tools and a decision log
- Five business rules, each with a reason
- A test set of 10 invoices with an answer key
- Two test runs, with one mistake found, fixed and re-tested

**Potential value:** less time spent checking clean invoices, and a recorded reason for every decision. This hasn't been used in a company, so I haven't measured any time or cost savings.

## My role

- I chose the decision rules. For example, I tightened the amount limit from 5% to 2%, because in payments the difference is real money.
- I decided that FLAG wins over HUMAN, so a manager doesn't spend time on an invoice that already has a known problem.
- I wrote the answer key, ran the tests and reviewed the results.

**AI assistance:** I built this with step-by-step guidance and code from Claude.

## What I learned

**Building an agent follows a similar path to an end-to-end BI project:**

| BI project | This project |
|---|---|
| Understand the business need | Decide when an invoice is safe to approve |
| Understand the available data | Invoices, POs and past decisions |
| Transform the data | Write the rules and build the tools |
| Build and run the report | Run the agent |
| Validate the results | Compare with the answer key and read each step |
| Improve after launch | Fix the missing PO mistake and test again |

- **Always review the AI's results.** A correct answer can hide a wrong step.
- **It's related to RPA, but not the same.** RPA follows steps that a person fixed in advance. Here, the AI chooses the next step within limits I set.

## What I'd do next

- Test with more invoices, including new ones the agent hasn't seen, and messier formats such as PDFs.
- Keep the POs and decision log in a database instead of the notebook's memory.
- Use a paid, company-approved AI service for real invoices, for higher usage limits and better data privacy.

## Run it yourself

1. Open `Invoice_Matching_AI_Agent.ipynb` in Google Colab.
2. Create a Gemini API key in Google AI Studio.
3. In Colab, save the key under **Secrets** as `GEMINI_API_KEY` and turn on notebook access.
4. Click **Runtime > Run all**.

Use invented data only. Google may use content sent on the free tier to improve its products.
