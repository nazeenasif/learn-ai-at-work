# Week 44 payments: summary for Rosa

Prepared by Claude for Nazeen to check. Sources: `copperleaf/payments-week-44.csv`, `copperleaf/invoices.csv` (the ledger before these payments), `copperleaf/customers.csv` and the Credit and Collections Policy, section 8. Customer emails were not used to decide anything. Full detail is in `payment-matches.csv`.

## The week at a glance

| | Payments | Total |
| --- | ---: | ---: |
| Received (26 to 30 October 2026) | 42 | 31,367.91 |
| Matched and ready to apply | 34 | 25,784.54 |
| Needs a person (nothing applied) | 8 | 5,583.37 |

The files name no currency, so amounts are shown as they appear. A payment counts as matched only when the payer is the invoice's customer, the reference is that invoice number, and the amount equals what is still open on it.

## Payments that need a person

Under policy 8.1, each of these stays in the unallocated payments account and is not applied by guesswork. Under 8.2, the Credit Controller contacts the customer within 5 working days.

| Payment | Payer | Amount | What I think it is | What Rosa should do |
| --- | --- | ---: | --- | --- |
| PAY-9039 | Sunny Side Diner | 792.45 | A duplicate of PAY-9001 (same amount and reference, INV-4215), paid 3 days later. INV-4215 is cleared by PAY-9001. | Hold it as unallocated (8.1). Ask the customer whether they want a refund or a credit. Any refund goes only to the bank account on file, with your approval (8.3). |
| PAY-9040 | Quarry Lane Café | 152.91 | INV-4122 was already paid in full in August, so this looks like a second payment of an old invoice. | Hold it as unallocated (8.1). Contact the customer (8.2); refund or credit as in 8.3. |
| PAY-9035 | Bluebell Tea House | 50.49 | A part payment: INV-4247 has 100.99 open, leaving 50.50 if applied. | Hold it (8.1). Confirm with the customer that it is for INV-4247 (8.2), then decide whether to apply it as a part payment. |
| PAY-9036 | Station Square Kiosks | 401.05 | An overpayment of INV-4242 (281.05 open) by 120.00. | Hold it (8.1). Ask the customer what the extra 120.00 is for (8.2). Any refund needs your approval, to the account on file (8.3). |
| PAY-9037 | Riverside Deli | 495.46 | Reference "OCT STATEMENT". The amount equals open INV-4220 exactly, so it is probably that invoice, but the reference doesn't say so. | Hold it (8.1). Ask the customer to confirm INV-4220 (8.2), then apply it. |
| PAY-9038 | Westgate College Catering | 2,838.61 | One payment for two invoices, INV-4256 (1,442.92) and INV-4197 (1,395.69), which add up exactly. | Hold it until a person confirms the split (8.1). If it is confirmed, apply it to both invoices. |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Not a Copperleaf customer, and "KESTREL 2211" is not an invoice number. It could be a misdirected payment. | Hold it as unallocated (8.1). Find out who sent it before doing anything else (8.2). Don't refund it unless that is approved and verified (8.3). |
| PAY-9042 | Little Fern Café | 212.40 | INV-9999 does not exist. Little Fern has no open invoice of 212.40 (INV-4271 has 431.80 open). | Hold it (8.1). Ask the customer which invoice it is for (8.2). |

## Worth knowing

- PAY-9016 (Station Square Kiosks, 511.09) clears INV-4118, a July invoice that was 85 days past due by 2 November.
- PAY-9022 (Brickyard Bistro) pays INV-4200, not the disputed INV-4199, so the dispute is unchanged.
- Nothing in the `copperleaf` folder was changed, and no one was contacted.
