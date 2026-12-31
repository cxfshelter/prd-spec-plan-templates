# PRD prompts: from an idea to a PRD

For any AI chat, without a template file. Replace `[IDEA]` with a few sentences about what you want to build.

## It asks first

```text
I want to write a PRD, but don't write it yet.

My idea: [IDEA]

First find out what my idea leaves open. Ask me up to 8 questions, the most important ones first. Only ask when the answer would change what gets built. For each question, give me two or three possible answers and say which one you would pick.

Then wait. I may answer "you choose" or "I don't know yet".

After my answers, write the PRD in Markdown, two pages at most, with these sections:
1. Problem, and who has it
2. Goal, and how we will know it worked
3. Requirements, each with a check that shows it is done
4. Not in this version
5. Assumptions
6. Open questions

Under Assumptions, list everything you decided because I said "you choose" or because neither of us mentioned it. Under Open questions, list everything I don't know yet and the requirement it blocks. Don't invent numbers, research or quotes. Where a number is missing, write [number needed].
```

You can answer "you choose" or "I don't know yet". The first ends up under Assumptions, the second under Open questions.

## One prompt, one answer

Use this one when you can't answer questions right now.

```text
Write a PRD for my idea in Markdown, two pages at most.

My idea: [IDEA]

Use these sections:
1. Problem, and who has it
2. Goal, and how we will know it worked
3. Requirements, each with a check that shows it is done
4. Not in this version
5. Assumptions
6. Open questions

My idea leaves things open. Don't settle them silently. When a requirement depends on something I didn't tell you, mark it with (A1), (A2) and so on, and list it under Assumptions with what you chose and the best alternative. If a wrong guess would be expensive to change later, don't choose: put it under Open questions and name the requirement it blocks. Don't invent numbers, research or quotes. Where a number is missing, write [number needed].
```

Read Assumptions and Open questions before the rest.

What each prompt decided without saying so, next to two common prompts, in 20 runs on one idea: [planclue.com/en-US/templates/prd-prompt](https://planclue.com/en-US/templates/prd-prompt)
