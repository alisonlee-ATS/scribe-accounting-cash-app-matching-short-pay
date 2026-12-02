# Practice case (made-up data)

Say clearly that this data is made up.

**Deposit A.** Payer: Northwind Traders. Amount: $9,850.00. Date: Mar 3. Rillet shows No suggested match. The automation's `apply_results` row reads `SUCCESS`, method `no_remit_exact`, invoice INV-10234 for $9,850.00. The invoice in Rillet is INV-10234 for $9,850.00. The difference is $0.00. The correct draft proposes INV-10234 and the user clicks Match.

**Deposit B.** Payer: Contoso Ltd. Amount: $4,925.00. Rillet shows No suggested match. The `review_queue` row lists INV-20871 for $5,000.00. The difference is $75.00. This is over $50. The correct draft sends it to a person.

**Deposit C.** Payer: Fabrikam Inc. Amount: $11,250.00. The invoice is $12,000.00 with $750.00 of tax. The difference equals the tax. The correct draft hands it to stage 2.

**Deposit D.** A No Match tile in `#ar_cash_app` reads: payer "ACME HOLDINGS LLC", $3,200.00, method `unmatched`. The `payer_map` tab has no row for it. A remittance email from Acme Holdings names invoice INV-40112 for $3,200.00 for the Stripe customer Acme Holdings (customer ID cus_SAMPLE001). The correct draft gives Map Payer values: bank payer name "ACME HOLDINGS LLC", customer Acme Holdings, ID cus_SAMPLE001, with the remittance as evidence. The user clicks Map Payer in Slack, then matches the deposit in Rillet.
