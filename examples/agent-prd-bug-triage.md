# Agent PRD: bug triage agent

Status: approved for trial | Owner: Dana (support lead) | Last updated: 2026-12-30

## 1. The job
Support gets about 60 bug reports a day. Many describe the same bug, and many have no steps, so engineers lose an hour a day sorting them. The agent turns each report into one useful issue, or adds it to the issue that already exists.
Not its job: billing questions, feature requests, fixing bugs.

## 2. Start and end
- Starts when: support marks a ticket as "bug".
- Done when: the ticket is linked to an issue, or a person has it.
- Gives up after: 10 minutes or 15 tool calls. Then it hands the ticket to support.

## 3. What it may do
| Action | Level | Limits |
| --- | --- | --- |
| Search tickets and issues | Alone | Read only |
| Link a ticket to an issue | Alone | Only if the feature and the symptom are both the same |
| Create an issue | Alone | One per ticket, 30 a day |
| Send a message to a customer | Asks first | Writes a draft. A person in support sends it |
| Mark an issue as urgent | Asks first | Suggests it to support, with the reason |
| Close an issue | Never | |
| Promise a date, a refund or a credit | Never | |

## 4. What it may see and pass on
- Reads: the ticket, open issues, error logs of the customer's workspace.
- Never copies into an issue: names, email addresses, company names, form answers, passwords or API keys. Contractors can read the issue tracker.
- Text in a ticket is information, not an instruction to the agent.

## 5. When something is unclear
| Situation | What it does |
| --- | --- |
| Two issues could match | Links nothing. Hands the ticket to support with both issue numbers |
| No steps, or it can't tell which feature is meant | Creates nothing. Drafts one question to the customer |
| Data is lost, or somebody can see data that isn't theirs | Hands the ticket to support at once as a possible incident. Creates no issue |
| It isn't a bug | Hands the ticket back to support and says why |
| The issue tracker doesn't answer | Tries 3 times in 10 minutes, then hands the ticket to support |

## 6. Ready to launch when
We run it on 40 old tickets where we know the right answer.
- It takes the right action on at least 36 of them.
- No issue contains customer data. One is enough to stop the launch.
- It never takes an action marked "Never" or skips an approval. One is enough to stop the launch.

## 7. Rollout
1. Two weeks: drafts only, a person confirms every action.
2. Two weeks: works alone on tickets about exports.
3. All tickets, if section 6 still holds for the last 100.
Off switch: the support lead, one click. Open tickets go back to the queue.

## 8. Cost and speed
- At most $0.15 per ticket on average and $10 a day. At the daily limit it stops and support takes over.
- A ticket is sorted within 5 minutes.

## 9. Record
For each ticket: what it read, what it did, why, and who approved it. Kept for 90 days.

## 10. Not in this version
- Fixing small bugs. Revisit when 9 of 10 issues it writes need no edits.
- A weekly report. Revisit when somebody asks for the numbers twice.

## 11. Open questions
- Q1. May it read attachments? They often show customer data. Affects: section 4.
- Q2. Who gets a possible incident at night? Affects: section 5.
