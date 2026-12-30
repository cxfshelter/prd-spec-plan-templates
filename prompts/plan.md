# Prompts for plan.md

Copy [plan.md](../templates/plan.md) into your project first. In Claude Code, `@` and a file name puts the file into the conversation. In other tools, write the path instead.

## Draft it

```text
I want to [change in one or two sentences]. Read the code this touches first. Then fill in @plan.md and keep its headings. Under Decisions, write only what I told you. Put everything else you would have to choose under Open questions, each with your suggestion. Don't write code yet.
```

## Check it in plan mode

```text
Plan the change described in @plan.md and keep its decisions. At the end, list every choice you made that the file doesn't cover, and anything in the file that works against its goal.
```

## Build one step

```text
Do step 1 from @plan.md and nothing else. Run the check of the step. If it passes, tick the step and write under Notes what turned out differently. If something contradicts a decision, stop and ask me.
```

## Go on in a new session

```text
Read @plan.md and the commits since it was last changed. Tell me which step is next, and whether anything under Notes changes the steps after it. Don't write code yet.
```

More about each step, with a filled example: [planclue.com/en-US/templates/plan-md](https://planclue.com/en-US/templates/plan-md)
