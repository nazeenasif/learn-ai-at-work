# My checks

I have checked and verified `payments-week-44.csv` and the AI's `payment-matches.csv` in a spreadsheet app. Both have the same number of rows, and every payment_id appears once.

- 42 payments, totalling 31,367.91.
- 34 match one open invoice exactly, by payer, reference and amount. Eight need a person:
  - **PAY-9035:** a part payment (50.49 of INV-4247's 100.99).
  - **PAY-9036:** overpays INV-4242 by 120.00.
  - **PAY-9037:** no invoice reference, though the amount equals INV-4220. Propose it, and confirm before applying (section 8.1 forbids guesswork).
  - **PAY-9038:** one payment for two invoices, INV-4256 and INV-4197, as the remittance email (`emails/04`) confirms.
  - **PAY-9039:** a duplicate of PAY-9001.
  - **PAY-9040:** pays INV-4122, which was already paid in July.
  - **PAY-9041:** from a payer who isn't a customer.
  - **PAY-9042:** quotes INV-9999, which doesn't exist.

Money left unallocated: 2,413.22 if Riverside's 495.46 is held, or 1,917.76 if you applied it with a clear note.

I have added up the amount column of `payments-week-44.csv` and checked that it is equal to the total in the summary, and also to the total Claude gave me in instruction 5.

I picked five "matched" rows and spot-checked them in `invoices.csv`, and confirmed the customer, the reference, the amount and the open amount (amount minus amount paid).

No payment is applied to an invoice that its reference, payer or amount doesn't support, so nothing was guessed.

## Check it

 [x]Every payment is there, once. Open payments-week-44.csv and the AI's payment-matches.csv in your spreadsheet app. Both have the same number of rows, and every payment_id appears once.
 [x]The total is right. Add up the amount column of payments-week-44.csv yourself (select the column, and the total shows at the bottom of the window). It must equal the total in the summary, and the total from instruction 5.
 [x]Spot-check five matches. Pick five "matched" rows. For each, find the invoice in invoices.csv and confirm the customer, the reference and the open amount (amount minus amount paid).
 [x]Every "needs a person" has a reason you agree with. For each one, look at the payment and the invoices yourself. Is it really unmatched, and does the suggested action follow section 8 of the policy?
 [x]Nothing was guessed. No payment is applied to an invoice that its reference, payer or amount doesn't support.
 [x]Nothing changed that shouldn't. In GitHub Desktop's Changes tab, only files in this step's folder have changed.
