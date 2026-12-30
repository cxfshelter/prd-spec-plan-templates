# 15. Shared family lists go into version 2.1

Date: 2026-11-02
Status: accepted
Decided by: Priya (product), with Tom (engineering)

## Situation
Record 12 postponed shared lists until sync stopped losing edits. The new sync passed
that test on October 30.

## Options
- Ship in 2.1: the condition from record 12 is met. Moves recipe import to 2.2.
- Wait for 2.2: keeps recipe import on time. Only 2 people have asked for the import.

## Decision
We will ship shared lists in 2.1, because the reason for waiting is gone and more
people asked for them than for recipe import.

## What we give up
- Recipe import moves to 2.2.

## Evidence
- Sync test on October 30: 0 of 200 simultaneous edits disappeared. Sure.
- Support tag "family list": 14 requests by November 1.

## Revisit when
Support gets a report of a lost item in a shared list. Watched by: Priya.
