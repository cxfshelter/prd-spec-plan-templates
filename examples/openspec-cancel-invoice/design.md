# Design

## Context

`invoice.status` is a `TEXT` column without a constraint. `recordPayment` recomputes the status from the amounts, so without a check a payment would turn a cancelled invoice back into `partly_paid` or `paid`. Routing in `src/server.js` splits the URL, and errors thrown by the rules become 400 responses.

## Goals / Non-Goals

**Goals:** cancellation as a status change, with the rule kept in `src/invoices.js` beside payment recording.

**Non-Goals:** recording who cancelled or when. See proposal.md for the functional exclusions.

## Decisions

- **Status value instead of deleting the row.** The record of what was issued survives and needs no schema change. Deleting would lose that history.
- **`POST /invoices/{id}/cancel` instead of `DELETE /invoices/{id}`.** The invoice still exists afterwards, and the route follows the shape of `/payments`.
- **Rejections are 400**, as for the existing `POST` routes, rather than 404 or 409.
- **Eligibility is `paid_cents = 0`**, checked after the ownership lookup. An already cancelled invoice is returned as it is.
- **No transaction or locking.** The database calls are synchronous with no `await` between check and update, within the single server process.

## Risks / Trade-offs

- [A payment was recorded by mistake, so the invoice cannot be cancelled] → Stays a support case.
- [Money arrives for a cancelled invoice and recording it is refused] → The caller gets `invoice cancelled` and has to handle the money outside this API.
- [No cancellation time is stored] → Adding it later needs a migration, and earlier cancellations will have no time.
- [Rollback to the old code] → Cancelled rows keep their status, but the old code would accept payments on them and overwrite it.
