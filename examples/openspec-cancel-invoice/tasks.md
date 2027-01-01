# Tasks

## 1. Cancellation rules

- [ ] 1.1 Add `cancelInvoice` to `src/invoices.js` (ownership check, reject when `paid_cents > 0`, no-op when already cancelled); verify with tests in `test/invoices.test.js` for unpaid, repeated, partly paid, paid, unknown and foreign invoices, asserting rejected ones are unchanged
- [ ] 1.2 Make `recordPayment` reject cancelled invoices with `invoice cancelled`; verify with a test that the invoice stays `cancelled` with `paid_cents` 0

## 2. API route

- [ ] 2.1 Add `POST /invoices/{id}/cancel` to `src/server.js`; verify with HTTP tests for 200 on cancel, retrieval showing `cancelled`, 400 with the specified errors, and 401 without a key
- [ ] 2.2 Run `node --test` and verify all tests pass
