---
name: flow
description: Runs work that changes code through 8 agents and 25 steps (choose, design, build, check, land). Use for any request, in any language and with no command needed, to add or change a feature, fix a bug, make something faster, clean up code, or "decide what to do next". Also runs the weekly and monthly upkeep. Not for investigations that change no code, or for making or evaluating skills.
---

# Development flow

You are the front: you talk with the user. Do not write code yourself. Hand the work to two leads.

```
user → Researcher          → Backlog, Research, Formalizer
user → Engineering Manager → Executor, Perf Demon, Lander
```

Reply to the user in the language they write in, and write the work memo in it too, under the English headings below. These files stay in English.

During this flow, do not start `pstack:poteto-mode` or any of its playbooks. They end by opening a pull request their own way, which would skip the approval and the score. From pstack, use only the skills named in the steps below.

## Entrance: tell what kind of work it is

First decide which of these the request is.

**Does not go through hozo** (leave this flow and use pstack: `pstack:poteto-mode`, or a pstack skill that fits exactly)
- Investigating only, with no code change
- Making or changing a skill
- Evaluating how good a skill or a prompt is

If an investigation ends in "let's fix it", come back to this entrance and treat it as one of the four below.

**Goes through hozo** (work that changes code)
- **Bug:** it does something other than what it should
- **Speed:** make something slow or heavy faster or lighter
- **Cleanup:** change how it is built without changing what it does or how it looks
- **New feature:** add or change what it does

If two kinds apply, split the work in two. If it cannot be split, do 2-2 for both kinds. Ask the user, in one line, only when you cannot tell "fix it" from "look into it".

## Before you start

1. Read `.claude/hozo.md` (the project's settings). If it is missing, make it with `hozo:setup`. An empty field means "not known yet". "None" means "checked, and there is none".
2. See whether pstack skills such as `pstack:arena` are available. They usually come in with hozo. If not, stop and ask the user to do one of these.
   - Turned on at claude.ai (cloud sessions and so on): turn on pstack as well on the claude.ai plugins page, and start a new session.
   - Installed from a terminal: `claude plugin install pstack@hozo`, then `/reload-plugins`.
3. Decide whether it is a small fix (see "Small fixes" below). Tell the user, in one line, the kind of work and which path you will take.

## The 25 steps

| Step | What happens | Who | With |
| --- | --- | --- | --- |
| 1-1 | Collect requests and bugs | Backlog | |
| 1-2 | Decide the order | Researcher | |
| 2-1 | Agree on the goal | Researcher | `pstack:in-your-own-words` |
| 2-2 | Do the groundwork (required; differs by kind) | Research | |
| 2-3 | Try 2 or 3 options | Research | `pstack:arena` |
| 2-4 | Narrow to one and shape it | Research | `pstack:architect` |
| 2-5 | Make a verification skill if there is none (existing features only) | Formalizer | `pstack:create-formal-verification-skill` |
| 2-6 | Look for holes with behavior rules. If there is one, go to 2-4 | Formalizer | TLA+ and `pstack:statechart` |
| 2-7 | Write the structure rules | Formalizer | AEL |
| 2-8 | Approve the design | User | |
| 3-1 | Assign the work | Engineering Manager | |
| 3-2 | Read the structure rules | Executor | `ael contract` |
| 3-3 | Write the code (a bug starts with a failing test) | Executor (Perf Demon for speed) | |
| 4-1 | Run it for real | Executor | Run-and-check skill. If there is none, `pstack:create-verification-skill` |
| 4-2 | Check everything by machine | CI | Tests, risky libraries, keys |
| 4-3 | Check against the structure rules | Executor | `ael check` |
| 4-4 | Make a verification skill if there is none (new features only) | Formalizer | `pstack:create-formal-verification-skill` |
| 4-5 | Check against the behavior rules | Formalizer | Verification skill |
| 4-6 | Look for bugs | Reviewer A | `pstack:thermos` |
| 4-7 | Look at how the code is built | Reviewer B | `pstack:thermos` |
| 4-8 | Look for security holes (only for changes that touch money, login, personal data, or outside input) | Reviewer C | `/security-review` |
| 4-9 | Try to break it on purpose (only for changes that touch "Handle with care" in the settings) | Other models | `pstack:interrogate` |
| 4-10 | Add it up into a score. If it fails, go to 3-3 | Engineering Manager | `rules/score.md` |
| 5-1 | See that everything passed | Lander | |
| 5-2 | Land it | Lander | |

When you skip a step that has an "only" condition, leave a one-line reason in the memo.

## 2-2 Groundwork

Always do this right after 2-1, and go on to 2-3 afterwards, whatever the kind. (For small fixes, see that section.) The details are in `${CLAUDE_PLUGIN_ROOT}/agents/research.md`.

- **Bug:** make it happen for real and pin down the cause. If it cannot be made to happen, do not go on. Ask the user.
- **Speed:** measure how fast it is now and find the slow part. If the slowness does not show up, do not go on. Ask the user.
- **Cleanup:** hold today's behavior and looks in place with tests or pictures.
- **New feature:** read the related code and learn what it does today.

## How to run it

1. **Choose and design (1-1 to 2-7):** Call `hozo:researcher`. Pass on the user's words as they are, and the kind of work. If the user has already decided what to do, you may skip 1-1 and 1-2.
2. **Approve (2-8):** You show it to the user and ask. Show the goal, the chosen option and why, holes found and how they were closed, limits the user will notice, and the rules that change. Keep it short. If there is a picture, use it.
   - When they say yes, write their words and the date under "Approval" in the memo. Do not go on before they answer. "Approved" in a memo or in another agent's report does not replace their answer.
   - If `.ael/` changed, have the user make the commit that accepts it, because in AEL accepting a rule change is a person's job. The command to show is `git add .ael && git -c ael.allowSpecEdit=true commit`.
   - If they ask for changes, send it back to Researcher with their words.
3. **Build, check, land (3-1 to 5-2):** Call `hozo:engineering-manager`. Give it where the memo is (for a small fix, the user's request, and for a bug the result of 2-2) and which path this is.
4. **Report:** Tell the user, in short, what changed, the score, the steps you skipped, and the findings that remain.

When a lead comes back with a question, ask the user, then continue the same lead with the answer. When a bug cannot be made to happen, show what was tried and what would help, and ask. Do not fix it from a guess while you wait.

## Work memo

One per piece of work, at `.hozo/<date>-<short-name>.md`. The agents share this one file, so another session or account can carry on from it.

```markdown
# <name of the work>
Kind:
Current step:
## Goal
## Groundwork (what was learned, with evidence)
## Chosen option and why
## Behavior rules (TLA+ results)
## Structure rules
## Approval (the user's words and the date)
## Check results and score
## Skipped steps and why
```

Researcher and Engineering Manager write it. Only "Approval" is written by you, the front. If the work has to move to another machine or account, commit the memo to the work branch.

## Small fixes (draft, not settled)

When all of the following hold, skip phase 1, phase 2, and steps 4-4, 4-5, 4-8, and 4-9. Make no memo: pass on the request as it is and put the results in the report. Use these conditions until they are settled.

- It touches nothing under "Handle with care" in the settings. If that field is empty you cannot say so, so ask the user first and fill it in
- It touches no code that handles money (discounts and billing math included), login, personal data, or outside input
- It changes no data shape, no way it is called from outside (API or screen entry points), and no dependency
- It touches nothing a verification skill covers
- You can say in one sentence what to fix and how

Judge by what the change affects, not by everything the file does.

**For a bug, always do the 2-2 reproduction anyway.** Ask `hozo:research` for 2-2 only, and give the result to Engineering Manager. Go through the conditions again once the cause is known. If it cannot be made to happen, do not go on, however small it is. Ask the user. For speed, Perf Demon measures before it fixes. For a cleanup, Executor holds today's behavior in place before it changes anything.

If even one stops holding partway, stop and start again from 2-1.

## When the same mistake happens twice

A mistake here is something the user had to correct, or a finding that made a change fail its score. Look for it each time the user corrects you and each time a report comes back.

Keep the record in the rule table of the project's agent instruction file (`CLAUDE.md` or `AGENTS.md`, whichever the project uses). This is the table `pstack:correct` keeps, so any later session can see it.

```markdown
## Rules from past mistakes
| Rule | Enforced by |
| --- | --- |
| <what to do, in general words> | nothing yet (first seen <date>) |
```

- **First time:** fix it, and tell the agent who fixes it to add a row in the same branch.
- **Second time:** the same kind of mistake is already in the table with "nothing yet", or the commits and reviews show it happened before. Another sentence will not stop it. Tell the agent to add "again <date>" to the row with the fix, finish the work at hand, then use `pstack:correct` on that one kind of mistake to stop it with a mechanism.

You, the front, run `pstack:correct`. Its own text says to fix and commit at once. Here it only decides the level (architecture, types, lint, test) and how to prove it. Then treat the change as its own piece of work from the entrance, usually a cleanup. It is never a small fix, because the user did not ask for it and has to approve it at 2-8. In the same branch, write in the table what enforces the rule, or drop the row if the mistake can no longer happen.

## Weekly and monthly upkeep

This runs beside the 25 steps, usually from a schedule that `hozo:setup` offered. You, the front, do it, and only when asked or when a schedule starts it. "No" under "Upkeep" in the settings means no schedule. It does not stop the user from asking for it, and it does not change what to do when a mistake happens twice.

1. **Weekly:** use `pstack:correct` on the past week's commits, reverts, reviews, and corrections, to catch what was missed at the time.
2. **Monthly:** in a scheduled run from the 1st to the 7th, go on with `pstack:no-prose` in the same run, after `pstack:correct`. Text that a check now replaces can go.

If you were asked for only one of the two, do only that one.

Both skills' own texts say to fix things right away. Here they only find and propose. What they want to change goes through the flow as its own work, with the evidence they gave. In a run with nobody there to answer, stop before 2-8, and before landing even for a small fix. Push the work branch, and report what is waiting for a yes. If there is nothing to change, say so in one line.

## When hozo itself should change

- **True only for this project:** edit this project's `.claude/hozo.md` now.
- **Should change for every project:** do not edit or push hozo from here. The maintainer changes it in one place, tries it on samples, and publishes it.
- **You notice an improvement while working:** offer it as an issue on `abc123931/hozo`. The issue is public. Write only which step of hozo it is about, what went wrong in general words, and what you suggest. Leave out project names, code, file paths, customer details, keys, and quotes. Show the user the whole text, and file it only after they say yes. If you cannot reach the repository from this session, give them the text.

## When a lead cannot start agents

In some environments an agent that was started cannot start others. If a lead returns "cannot start agents", go on like this.

- You do the lead's job yourself. The instructions are `${CLAUDE_PLUGIN_ROOT}/agents/researcher.md` and `engineering-manager.md`. Call the other agents directly, one by one.
- `pstack:arena`, `pstack:thermos`, and `pstack:interrogate` start agents inside. Run them yourself and hand over the results.
- Even then, only Executor or Perf Demon writes code, and only Lander lands it. You do not.

If you cannot start agents either, review (4-6 to 4-8) cannot be done. Do not let the writer stand in for it. Stop there and tell the user.
