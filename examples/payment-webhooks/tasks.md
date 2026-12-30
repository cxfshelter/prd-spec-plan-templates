# Tasks: Payment webhooks

- [ ] 1. Store endpoints with address, events, secret and state
  - Refuse http:// and private addresses
  - Covers: 1.1, 1.2, 1.3. Done when: a test covers each refusal
- [ ] 2. Limit who can manage endpoints, and how many
  - Covers: 1.4, 1.5. Done when: a member who isn't an admin gets "not allowed"
- [ ] 3. Send invoice.paid, signed and with a fixed ID
  - Covers: 2.1, 2.2, 2.3. Done when: a test server can check the signature
- [ ] 4. Send a test event
  - Covers: 2.4. Needs: 3
- [ ] 5. Try again, pause and turn back on
  - Covers: 3.1, 3.2, 3.3, 3.4. Needs: 3. Waits for: Q1
- [ ] 6. List deliveries and resend one
  - Covers: 4.1, 4.2, 4.3. Needs: 3. Waits for: Q2
- [ ] 7. Run the existing API tests without changing them
  - Covers: Must not change
