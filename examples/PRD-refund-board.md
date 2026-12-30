# PRD: Refund request board

Status: draft | Owner: Dana, support lead | Last updated: 2026-12-26

## 1. Problem
Support agents at a 14-person SaaS company ask for refunds in a Slack channel.
Requests get buried, and twice last month a customer was refunded twice because
two people each thought the other had missed it.

## 2. Users
- Support agent: ask for a refund and tell the customer what was decided.
- Support lead: approve each refund and see what is still waiting.

## 3. First version
- R1. An agent can file a refund request with the customer, invoice number, amount and reason.
- R2. The lead can approve or decline a request, with a short note.
- R3. An agent can mark an approved request as refunded after paying it back in the billing tool.
- R4. Everyone on the team can see what is waiting, what is approved and what was refunded this month.

## 4. Not in this version
Do not build these, and do not add groundwork for them.
- Refunds sent through the payment provider. Revisit when the team handles more than 30 a month.
- A refund form for customers. Revisit when half the requests start with the same question.
- Partial credits. Revisit when finance has a rule for them.

## 5. Rules and edge cases
- If an invoice already has a request that is waiting, approved or refunded, a new one can't be filed. The screen shows the existing request instead.
- The amount can't be higher than the invoice total the agent typed in.
- If the lead declines, the agent can file again, and the earlier note stays visible.

## 6. Acceptance checks
- R1: Given invoice 1042 has no request, when Ana files one for $49, then it shows as waiting with her name.
- R2: Given Ana's request is waiting, when the lead approves it, then Ana sees "Approved" and the note.
- R3: Given invoice 1042 is approved, when Ben marks it refunded, then nobody can mark it a second time.
- R4: Given one refund this month, when any agent opens the board, then they see it with the date and who paid it.

## 7. Technical constraints
- Stack: propose one and wait for approval. One person will maintain it.
- Must work with: desktop browsers. No connection to the billing tool.
- Do not: add a paid service.

## 8. Open questions
Stop and ask before building anything that depends on these.
- Q1. Can the lead approve a request they filed themselves? Affects: R1, R2.
- Q2. How do people sign in? Affects: R1 to R4.

## 9. Decisions
- 2026-12-18: Refunds are still paid by hand in the billing tool, because a wrong payment is hard to take back.
