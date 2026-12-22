# Meridian Retail Sdn. Bhd. — Data Dictionary

All data is fictional and generated for educational audit analytics practice.
Currency: MYR. Financial year: 1 Jan–31 Dec 2025. AR ageing date: 31 Jan 2026.

## Tables

- `customers`: customer master data; primary key `customer_id`.
- `invoices`: invoice records; `invoice_id` is intended to identify an invoice. A small number of duplicate rows are deliberately included for testing.
- `sales_transactions`: sales transaction extract derived from invoice records; `transaction_id` is unique. Duplicate invoice references are deliberately retained.
- `general_ledger`: double-entry journal lines; `journal_id` is unique. `document_reference` groups the debit and credit lines of an entry.
- `payments`: customer receipts allocated to invoices; `payment_id` is unique.
- `ar_balances`: invoice-level outstanding balances as at 31 Jan 2026, calculated from invoice amounts less recorded payments.

## Important fields

- `customer_id`: joins customer-related records.
- `invoice_id`: joins invoices, sales, payments and AR balances.
- `invoice_amount_myr`: invoice amount in Malaysian ringgit.
- `debit_myr` / `credit_myr`: general ledger debit and credit amounts.
- `journal_source`: identifies subledger-generated versus manual journal entries.
- `days_overdue` / `aging_bucket`: receivables ageing as at 31 Jan 2026.

## Known limitations

This is a synthetic teaching dataset, not a full accounting system. It simplifies tax, returns, credit notes, foreign currency, cut-off, inventory cost and cash application. Some deliberately unusual records are risk indicators, not evidence of fraud or misstatement.

`data/qa/known_scenarios.csv` is a validation-only answer key. Do not use it as an input to audit tests or dashboard calculations.
