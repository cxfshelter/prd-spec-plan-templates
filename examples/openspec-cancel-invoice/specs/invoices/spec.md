# Spec Delta

## ADDED Requirements

### Requirement: Invoice cancellation

`POST /invoices/{id}/cancel` SHALL set the status of the calling account's invoice to `cancelled` when nothing has been paid on it, and return the updated invoice. No request body is needed. The invoice SHALL be kept and remain retrievable.

#### Scenario: Unpaid invoice

- **WHEN** a caller cancels their own `open` invoice of 5000
- **THEN** the response is 200 with the invoice, with `status` `cancelled`, `amount_cents` 5000 and `paid_cents` 0

#### Scenario: Retrieval after cancellation

- **WHEN** a caller requests a cancelled invoice of their own account
- **THEN** the response is 200 with `status` `cancelled`

#### Scenario: Repeated cancellation

- **WHEN** a caller cancels an invoice of their own account that is already `cancelled`
- **THEN** the response is 200 with the unchanged invoice

### Requirement: Cancellation rejection

The API SHALL reject cancellation of an invoice the calling account does not have, or of one with a recorded payment, with status 400, and SHALL leave every invoice unchanged.

#### Scenario: Invoice with payments

- **WHEN** a caller cancels their own invoice that is `partly_paid` or `paid`
- **THEN** the response is 400 with `{"error": "invoice has payments"}`

#### Scenario: Unknown or foreign invoice

- **WHEN** a caller cancels an id that does not exist or belongs to another account
- **THEN** the response is 400 with `{"error": "not found"}`

## MODIFIED Requirements

### Requirement: Payment rejection

The API SHALL reject a payment on an invoice the calling account does not have, on a cancelled invoice, or with an amount that is not a positive integer, and SHALL leave every invoice unchanged. All these rejections use status 400.

#### Scenario: Unknown or foreign invoice

- **WHEN** a caller records a payment on an id that does not exist or belongs to another account
- **THEN** the response is 400, not 404, with `{"error": "not found"}`

#### Scenario: Invalid amount

- **WHEN** `cents` is missing, not an integer, or not greater than zero on the caller's own invoice that is not cancelled
- **THEN** the response is 400 with `{"error": "invalid payment"}`

#### Scenario: Cancelled invoice

- **WHEN** a caller records a payment of a positive integer amount on their own `cancelled` invoice
- **THEN** the response is 400 with `{"error": "invoice cancelled"}`
