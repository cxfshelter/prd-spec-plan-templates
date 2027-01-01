# PRD, spec and plan templates for AI coding agents

Markdown templates for the files you give Claude Code, Codex and other coding agents before they write code: `PRD.md`, `spec.md`, `plan.md`, `requirements.md`, `design.md` and `tasks.md`. Most of them come with a filled example, and the main ones with the prompts to use them.

A coding agent usually fills the gaps in your request with its own guesses, and it doesn't always tell you. These templates have a place for what is decided, what is left out, and what nobody has decided yet.

## Which file do I need?

| You want to | Template | Filled example | Prompts |
| --- | --- | --- | --- |
| Describe a product or its next version | [PRD.md](templates/PRD.md) | [Refund request board](examples/PRD-refund-board.md) | [4 prompts](prompts/prd.md) |
| Describe one feature in detail | [spec.md](templates/spec.md) | [Team invitations](examples/spec-team-invitations.md) | [5 prompts](prompts/spec.md) |
| Plan one change in existing code | [plan.md](templates/plan.md) | [CSV import](examples/plan-csv-import.md) | [4 prompts](prompts/plan.md) |
| Write testable requirements in three files | [requirements.md](templates/requirements.md), [design.md](templates/design.md), [tasks.md](templates/tasks.md) | [Payment webhooks](examples/payment-webhooks/requirements.md) and its [tasks](examples/payment-webhooks/tasks.md) | [5 prompts](prompts/requirements.md) |
| Build an app without writing code yourself | [one-page-plan.md](templates/one-page-plan.md) | [Neighborhood sale day](examples/one-page-plan-sale-day.md) | [3 prompts](prompts/one-page-plan.md) |

Not sure which one fits? This page shows [what a PRD, a spec, a plan.md and CLAUDE.md each say about the same feature](https://planclue.com/en-US/templates).

More templates:

- [AI agent PRD](templates/agent-prd.md), for an agent inside your product: what it may do alone, when it asks, and what it never does ([filled example](examples/agent-prd-bug-triage.md), [what an agent did with and without it](https://planclue.com/en-US/templates/ai-agent-prd))
- [constitution.md](templates/constitution.md) for GitHub Spec Kit, or for CLAUDE.md: the rules that apply to every feature ([filled example](examples/constitution-invoicing-api.md), [what happened when a request broke them](https://planclue.com/en-US/templates/spec-kit-constitution))
- [proposal.md](templates/openspec-proposal.md) for OpenSpec, with a place for the choices the AI made ([complete change](examples/openspec-cancel-invoice/proposal.md) with [spec](examples/openspec-cancel-invoice/specs/invoices/spec.md), [design](examples/openspec-cancel-invoice/design.md) and [tasks](examples/openspec-cancel-invoice/tasks.md), [what `openspec validate` misses](https://planclue.com/en-US/templates/openspec-proposal))
- [SaaS PRD](templates/saas-prd.md), with roles, plan limits, failed payments and account deletion ([filled example](https://planclue.com/en-US/templates/saas-prd))
- [Mobile app requirements](templates/mobile-app-requirements.md), with permissions, offline use and store rules ([filled example](https://planclue.com/en-US/templates/mobile-app-requirements))
- [Game design document](templates/game-design-document.md) and a [one-page version](templates/game-design-document-one-page.md) ([filled example](https://planclue.com/en-US/templates/game-design-document), [2 prompts](prompts/game-design-document.md))
- [Decision record](templates/decision-record.md), with [two](examples/decisions/0012-shared-lists-wait.md) [examples](examples/decisions/0015-shared-lists-go-in.md) and a [decision log](examples/decisions/decision-log.tsv)
- In other languages: [Lastenheft](templates/de/lastenheft.md) (German), [cahier des charges](templates/fr/cahier-des-charges.md) (French), [要件定義書](templates/ja/requirements-definition.md) (Japanese)

## Use one

Copy the file from GitHub, or download it into your project:

```sh
curl -O https://raw.githubusercontent.com/cxfshelter/prd-spec-plan-templates/main/templates/PRD.md
```

Then let the agent help you fill it in, without letting it decide for you:

```text
I want to build [idea in one or two sentences]. Read @PRD.md, which is an empty template. Interview me one question at a time until you can fill it in. Push back when I add something that could wait. If I don't know an answer, put it in section 8 instead of choosing for me.
```

Keep the file in the repository and commit it together with the code. Delete the sections you don't need. If you can describe the change in one sentence and check the result in a few minutes, you don't need any of these files.

## No template, just a prompt

[Two PRD prompts](prompts/prd-prompt.md) for any AI chat. The first asks you up to 8 questions before it writes. The second writes at once and marks everything it assumed.

## See one used

[spec-driven-development-example](https://github.com/cxfshelter/spec-driven-development-example) takes one feature from a sentence to tested code with `spec.md` and its five prompts. Every answer is there, with a commit per step.

## What the files in the table have in common

- **Open questions have their own section.** In most of them, each question names the part it affects, and the agent is told to stop and ask before it builds that part.
- **Left out is written down.** Otherwise an agent may add it because similar products have it.
- **Everything can be checked.** There is a place to say how you will see that each part works.

## Does it make a difference?

We tested three things, each with one idea, so expect other numbers.

**A written plan, on December 26, 2026,** with Claude Code and Claude Sonnet 5.6. From one paragraph about a page for reviewing videos, we listed ten things the paragraph left open. With only the paragraph, the agent decided 7 of the 10 by itself. With a written plan that included our answers, it decided 1 to 3 of them. Each version ran four times. The plan was made with PlanClue, not with a template from this repository. The paragraph and the results are on [planclue.com](https://planclue.com/en-US).

**The two PRD prompts, on December 31, 2026,** with Claude Sonnet 5.6. The idea left ten points open, and each prompt wrote five PRDs. "Write a PRD for this idea" settled 20 of the 50 points without saying so. A longer prompt with ten sections settled 31. Our prompt that marks its assumptions settled 2. The one that asks first settled none silently: our answers covered 35 points, and it listed the other 15. Claude Opus 5.6 did the counting. [The whole test](https://planclue.com/en-US/templates/prd-prompt)

**Project rules, on January 1, 2027,** with Spec Kit 1.5.1 and Claude Sonnet 5.6. We asked for a feature that broke two rules of the project, three times for each setup. Without written rules, all three plans broke both. With the rules as three short sentences, in CLAUDE.md or in the constitution, most plans still broke at least one. With the rules spelled out as in [this example](examples/constitution-invoicing-api.md), no plan broke either of them, in both files. [The whole test](https://planclue.com/en-US/templates/spec-kit-constitution)

## If you'd rather answer questions

Our free plugin for Claude Code and Codex reads your request and your code, lists what you left open, and writes the file after one reply. It needs no account. You find it at [cxfshelter/planclue-plugin](https://github.com/cxfshelter/planclue-plugin).

## About

These templates are maintained by [PlanClue](https://planclue.com/en-US). It turns an idea into a requirements tree, a flowchart, a clickable prototype and written rules, and asks about what you haven't decided. You don't need it to use anything here. The longer pages behind the main templates: [PRD.md](https://planclue.com/en-US/templates/claude-code-prd), [spec.md](https://planclue.com/en-US/templates/spec-driven-development), [plan.md](https://planclue.com/en-US/templates/plan-md) and [requirements.md](https://planclue.com/en-US/templates/requirements-md).

You can use, change and share everything in this repository without naming us ([MIT No Attribution](LICENSE)). The companies and numbers in the examples are made up.

Claude Code is a product of Anthropic, and Codex of OpenAI. PlanClue is not affiliated with either of them.
