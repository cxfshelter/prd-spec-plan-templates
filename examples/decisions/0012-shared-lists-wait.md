# 12. Shared family lists wait until after version 2.0

Date: 2026-09-14
Status: replaced by 15
Decided by: Priya (product), with Tom (engineering)

## Situation
Version 2.0 of our meal planner is due in five weeks. Support has had 9 requests for
a shopping list that a whole family can edit. The current sync keeps only the last
change, so two people editing at once would lose items.

## Options
- Ship shared lists in 2.0: answers the requests. Needs new sync first, about four weeks.
- Ship a "send a copy" button: ready in two days. The copies drift apart.
- Do nothing: families keep sending screenshots.

## Decision
We will ship "send a copy" in 2.0 and leave shared lists out, because losing
somebody's shopping items is worse than not offering the feature yet.

## What we give up
- The 9 people who asked get a workaround and not the feature.

## Evidence
- Support tag "family list": 9 requests since June. Counted by hand, fairly sure.
- Sync test on September 10: 3 of 20 simultaneous edits disappeared. Sure.

## Revisit when
The new sync passes the same test with no lost edits. Watched by: Tom.
