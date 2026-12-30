# Prompts for spec.md

Save [spec.md](../templates/spec.md) in your project as `specs/feature-name.md`, with the name of your feature. In Claude Code, `@` and a file name puts the file into the conversation. In other tools, write the path instead.

## Draft the spec

```text
I want to add [feature in one or two sentences]. Look at how this project handles something similar first. Then fill in sections 1 to 6 of @specs/feature-name.md. Describe behavior, not code. Put everything I haven't told you in section 6 as a question. Don't answer those yourself.
```

## Look for what is missing

```text
Read @specs/feature-name.md as someone who has to test it. Which situations have no answer? Think about repeated clicks, expired links, missing permissions, two people at once and existing data. List at most ten, the most expensive mistakes first. Don't change the file.
```

## Split it into tasks

```text
Fill in section 7 of @specs/feature-name.md. Each task must be small enough to review on its own, name the B and E items it covers, and say how we check it. Mark tasks that wait for a U item. Then tell me which B or E items no task covers.
```

## Build one task

```text
Do T1 from @specs/feature-name.md and nothing else. Write the check first, then the code. If the spec turns out to be wrong or incomplete, stop and tell me instead of working around it.
```

## Compare the code with the spec

```text
Compare the changes on this branch with @specs/feature-name.md. For every B and E item, say done, partial or missing, and name the test that proves it. Then list behavior in the code that the spec doesn't mention.
```

More about each step, with a filled example: [planclue.com/en-US/templates/spec-driven-development](https://planclue.com/en-US/templates/spec-driven-development)
