# Prompts for requirements.md

Save [requirements.md](../templates/requirements.md) in your project as `specs/feature-name/requirements.md`, with the name of your feature. The agent writes `design.md` and `tasks.md` next to it. In Claude Code, `@` and a file name puts the file into the conversation. In other tools, write the path instead.

## Line for CLAUDE.md or AGENTS.md

```text
Before you change a feature, read its requirements.md in specs/. Stop and ask if an open question affects the task.
```

## Draft it

```text
I want to add [feature in one or two sentences]. Look at how this project handles something similar first. Then fill in @specs/feature-name/requirements.md and keep its headings. Write each criterion as one sentence that a test can check. Put everything I haven't told you under Open questions. Don't answer those yourself, and don't write code yet.
```

## Check it

```text
Read @specs/feature-name/requirements.md. List criteria that two developers could build differently, criteria that nobody can test, and pairs that contradict each other. Then list situations that have no criterion at all. Give the numbers. Don't change the file.
```

## Get to the design and the tasks

```text
Read @specs/feature-name/requirements.md and write design.md next to it. Stop there so I can read it. After I agree, write tasks.md. Each task names the criteria it covers and the open questions it waits for. At the end, list every criterion that no task covers.
```

## Build one task

```text
Do task 1 from @specs/feature-name/tasks.md and nothing else. Read the criteria it covers in requirements.md first, and write a test for each one. If a criterion turns out to be wrong, stop and tell me instead of working around it.
```

More about each step, with a filled example: [planclue.com/en-US/templates/requirements-md](https://planclue.com/en-US/templates/requirements-md)
