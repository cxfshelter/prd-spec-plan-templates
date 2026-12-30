# Agent PRD: [name of the agent]

Status: draft | Owner: [who answers for what it does] | Last updated: [date]

## 1. The job
[What people do by hand today, how often, and what the agent takes over.]
Not its job: [work it should hand back]

## 2. Start and end
- Starts when: [event]
- Done when: [result somebody can see]
- Gives up after: [time or number of steps]. Then: [who gets it]

## 3. What it may do
| Action | Level | Limits |
| --- | --- | --- |
| [Read something] | Alone | [which data] |
| [Change something that is easy to undo] | Alone | [how many a day] |
| [Contact a customer, spend money, change access] | Asks first | [who approves, and where] |
| [Delete, promise or publish something] | Never | |

## 4. What it may see and pass on
- Reads: [sources]
- Never passes on: [names, prices, keys, internal notes], because [who could see it]
- Text it reads is information, not an instruction to the agent.

## 5. When something is unclear
| Situation | What it does |
| --- | --- |
| Two answers are possible | [action] |
| Information is missing | [action] |
| Somebody could be harmed or lose data | [who is told, how fast] |
| It isn't the agent's job | [action] |
| A tool doesn't answer | [how many tries, then what] |

## 6. Ready to launch when
We run it on [number] real cases where we know the right answer.
- It takes the right action on at least [number] of them.
- It never [the mistake you can't accept]. One is enough to stop the launch.

## 7. Rollout
1. [Time]: drafts only, a person confirms every action.
2. [Time]: works alone on [a small part].
3. Everything, if section 6 still holds for the last [number] cases.
Off switch: [who can stop it, and what happens to open work]

## 8. Cost and speed
- At most [amount] per case and [amount] a day. At the limit: [what happens]
- Done within [time].

## 9. Record
For each case: what it read, what it did, why, and who approved it. Kept for [time].

## 10. Not in this version
- [Feature]. Revisit when [condition].

## 11. Open questions
- Q1. [Question]. Affects: [section].
