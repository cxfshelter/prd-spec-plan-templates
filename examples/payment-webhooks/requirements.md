# Requirements: Payment webhooks

Status: agreed | Owner: Lena, product | Last changed: 2026-12-28

## Introduction
About 60 of our 900 customers ask our API every few minutes whether an invoice has
been paid. That is most of our API traffic, and they still find out late. With
webhooks, we tell their server when it happens.
Done when: half of those 60 customers have stopped asking within two months.

## Words we use
- Endpoint: the address of a customer's own server.
- Event: something that happened to an invoice, such as invoice.paid.
- Delivery: one event sent to one endpoint, with all its attempts.

## Requirement 1: Add an endpoint
**User story:** As an account admin, I want to add our server's address, so that our bookkeeping hears about payments by itself.

**Acceptance criteria**
- 1.1 WHEN an admin saves an endpoint with at least one event selected, THE SYSTEM SHALL create it and show its signing secret once.
- 1.2 IF the address does not start with https://, THEN THE SYSTEM SHALL refuse it and say why.
- 1.3 IF the address leads to a private network, THEN THE SYSTEM SHALL refuse it and say why.
- 1.4 WHERE the account has the Business plan, THE SYSTEM SHALL allow 10 endpoints instead of 2.
- 1.5 THE SYSTEM SHALL let only admins see or change endpoints.

## Requirement 2: Send events
**User story:** As a customer's developer, I want to know that an event is real and whether I have seen it before, so that no payment is booked twice.

**Acceptance criteria**
- 2.1 WHEN an invoice is paid, THE SYSTEM SHALL send invoice.paid within 60 seconds to every endpoint that selected it.
- 2.2 THE SYSTEM SHALL sign every delivery with the secret of its endpoint.
- 2.3 THE SYSTEM SHALL give each event an ID that stays the same when it is sent again.
- 2.4 WHEN an admin sends a test event, THE SYSTEM SHALL mark it as a test and show the server's answer.

## Requirement 3: Handle failed deliveries
**User story:** As an account admin, I want missed events to arrive later, so that an outage on our side doesn't cost us data.

**Acceptance criteria**
- 3.1 IF the server does not answer with a 2xx status within 10 seconds, THEN THE SYSTEM SHALL try again after 1 minute, 10 minutes, 1 hour, 6 hours and 24 hours.
- 3.2 IF every delivery to an endpoint has failed for 3 days, THEN THE SYSTEM SHALL pause the endpoint and email the account's admins.
- 3.3 WHILE an endpoint is paused, THE SYSTEM SHALL send nothing to it and keep its events for 7 days.
- 3.4 WHEN an admin turns a paused endpoint back on, THE SYSTEM SHALL send the kept events, oldest first.

## Requirement 4: Look up a delivery
**User story:** As an account admin, I want to see what was sent and what came back, so that I can fix our side without writing to support.

**Acceptance criteria**
- 4.1 THE SYSTEM SHALL list the deliveries of the last 30 days with time, event, status code and number of attempts.
- 4.2 WHEN an admin resends a delivery, THE SYSTEM SHALL send the same event with the same ID and add the attempt to the list.
- 4.3 THE SYSTEM SHALL never show the signing secret in this list.

## Not in this version
- Custom headers, event filters and changing the format of the data.

## Must not change
- The API and its rate limits. Customers who keep asking it notice nothing.

## Open questions
Stop and ask before building anything that depends on these.
- Q1. Do we promise anything about the order in which events arrive? Affects: 2.1, 3.4.
- Q2. May the list show the invoice data that was sent? It has names and amounts. Affects: 4.1.
