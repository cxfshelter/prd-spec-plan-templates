# Prompts for PRD.md

Copy [PRD.md](../templates/PRD.md) into your project first. In Claude Code, `@` and a file name puts the file into the conversation. In other tools, write the path instead.

## No PRD yet: get interviewed

```text
I want to build [idea in one or two sentences]. Read @PRD.md, which is an empty template. Interview me one question at a time until you can fill it in. Push back when I add something that could wait. If I don't know an answer, put it in section 8 instead of choosing for me.
```

## Before any code: find the gaps

```text
Read @PRD.md. List every assumption you would have to make, then the open questions that block each requirement. Plan only what section 8 does not block.
```

## Build one requirement at a time

```text
Build R1 from @PRD.md and nothing else. Write a test for its acceptance check first, then make it pass. If you need a decision that is not in the file, stop and ask.
```

## Review in a new session

```text
Compare the code in this project with @PRD.md. For each requirement, say whether it is done, partial or missing, and name the file. Then list anything in the code that section 4 says not to build.
```

More about each step, with a filled example: [planclue.com/en-US/templates/claude-code-prd](https://planclue.com/en-US/templates/claude-code-prd)
