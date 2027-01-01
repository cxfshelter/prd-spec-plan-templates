# Proposal

## Why

Customers create invoices by mistake (wrong customer, wrong amount) and have to write to support to get them removed. They should be able to withdraw such an invoice themselves through the API.

## What Changes

- New `POST /invoices/{id}/cancel`, which sets an invoice of the calling account to status `cancelled`. The invoice is kept, not deleted, and stays readable.
- Only invoices with nothing paid on them can be cancelled. Invoices with recorded payments are rejected, since the API has no refunds or payment reversal.
- Payments on a cancelled invoice are rejected.
- Cancelling an already cancelled invoice succeeds without changing it, so retries are safe.
- Any holder of the account's API key can cancel, as with creating invoices and recording payments. Keys belong to accounts, so the `admin`/`member` user roles cannot be applied.
- `status` gains the value `cancelled`. Clients that expect only `open`, `partly_paid` and `paid` will see a new value on invoices that have been cancelled.

Out of scope: deleting invoices, undoing a cancellation, editing an invoice, reversing payments and listing invoices. To correct a mistake, the customer cancels and creates a new invoice.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `invoices`: adds cancellation and its rejection cases, and extends payment rejection to cancelled invoices.

## Impact

- `src/invoices.js`: new cancel rule; payment recording refuses cancelled invoices.
- `src/server.js`: new route.
- `test/`: new tests.
- No database schema change and no new dependencies.
