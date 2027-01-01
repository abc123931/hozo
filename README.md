# hozo: the same way of building in every project

A Claude Code plugin where 8 AI agents take development through 25 steps.

```
choose → design → [you approve] → build → check and score → land
```

Your part is approving the design. hozo also asks when it is stuck, for example when a bug cannot be reproduced.

Just ask, as in "fix this bug". You do not need a command, and you can write in any language: Claude answers in yours. Investigations that change no code, and making or evaluating skills, do not go through hozo. They use pstack.

Here are all 25 steps (labels are in Japanese). The right side shows who does each step and what they use. Step 2-2, the groundwork, differs by the kind of work. [The same steps in English](skills/flow/SKILL.md#the-25-steps).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/flow-dark.svg">
  <img src="docs/flow-light.svg" width="680" alt="The development flow. At the entrance, work is sorted by kind. Investigations, and making or evaluating skills, skip hozo and use a pstack playbook. Development work goes through five phases and 25 steps: choose, design, build, check, land. The groundwork in 2-2 splits into bug, speed, cleanup, and new feature, and all four join again at 2-3. A hole in the design goes back to 2-4, and a failed score goes back to 3-3. Only 2-8, approving the design, is done by you.">
</picture>

Boxes with a dashed line are steps done only when needed.

## When the same mistake happens twice

Writing another rule does not stop a repeated mistake, so hozo puts a mechanism in its place.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/upkeep-dark.svg">
  <img src="docs/upkeep-light.svg" width="680" alt="Three ways the usual 25 steps are kept healthy. On the spot: the second time the same mistake happens, /correct stops it with a mechanism. Weekly: /correct looks over the past week and catches what was missed. Monthly, in the first week only: /no-prose follows /correct and removes text that is no longer needed. All three make the same mistake less likely in the next piece of work.">
</picture>

- **On the spot:** the second time, `/correct` (from pstack) stops it with a type, a lint, a test, or a better structure.
- **Weekly:** `/correct` looks over the past week.
- **Monthly:** in the first week of the month, `/no-prose` (from pstack) follows and removes text that a check has replaced.

A plugin cannot carry a schedule. `/hozo:setup` asks whether you want the weekly and monthly runs in that project, and makes a schedule only if you say yes and nothing already does the job. What these runs want to change goes through the same flow, and nothing lands without your yes.

## What is inside

- **agents/**: instructions for the 8 agents, plus reviewer C, who looks at security
- **skills/flow/**: the 25 steps. You can also start it with `/hozo:flow`
- **skills/setup/**: makes a project's settings, with `/hozo:setup`
- **rules/score.md**: the scoring rules
- **hooks/**: gives Claude a short note at the start of a session, saying that work that changes code goes through hozo

What is shared lives in this plugin. What differs by project goes in that project's `.claude/hozo.md`. So there is only one place to fix.

## Install

### In a terminal

```sh
claude plugin install hozo --marketplace abc123931/hozo
```

pstack comes with it. Once per computer is enough.

If you installed pstack straight from its own repository, remove that one first, so you do not have two.

```sh
claude plugin uninstall pstack@pstack-claude
```

### On a claude.ai account (cloud sessions and so on)

Do this once per account.

1. On the [plugins page](https://claude.ai/customize/plugins), press **Add > Add marketplace** and enter `abc123931/hozo`.
2. Add both **hozo** and **pstack**. Here pstack does not come along by itself.
3. If you uploaded pstack yourself before, remove it. An uploaded copy does not update.

### Once per project

Type `/hozo:setup`. It makes the settings with the parts it can work out filled in. Check "Handle with care", "Security points", and "How to land" yourself.

## How it stays up to date

- **claude.ai:** updates by itself.
- **Terminal:** not automatic at first. In `/plugin`, under **Marketplaces**, turn on auto-update for `hozo`. To update by hand: `claude plugin marketplace update hozo`, `claude plugin update hozo@hozo`, `claude plugin update pstack@hozo`.
- **When hozo is changed:** putting it on GitHub is enough. It has no version number on purpose.
- **pstack:** read from the latest version of its own repository, so changes there arrive as they are.

## Changing hozo

- **True only for one project:** edit that project's `.claude/hozo.md`.
- **Should change for every project:** the maintainer changes it here, in one place, tries it on samples, and then publishes it. Do not edit or push hozo from a project's session.
- **Claude notices an improvement while working:** it shows you the text, and opens an [issue](https://github.com/abc123931/hozo/issues) here after you say yes. Issues are public, so they describe only hozo: which step, what went wrong in general words, and what to change. No project names, code, file paths, customer details, or keys.

## Not settled yet (runs on a draft for now)

- 80 points to pass, 15 off for a medium finding, 5 off for a minor one
- When a "small fix" may skip the design (a bug is always reproduced first)
- Marking AEL and formal verification as "not applicable" in projects that do not have them
- Asking whether to rethink the design after three fails in a row

## Good to know

- With hozo installed, work that changes code goes through hozo in every project. It comes before poteto-mode, which is what pstack starts on its own.
- To leave a project out, write "Do not use hozo" in its CLAUDE.md, or turn hozo off in `/plugin`. Installing hozo does not change your own files or pstack's settings.
- When an AEL rule changes, you make the commit that accepts it. AEL works that way.
- "Only Lander lands" is a promise in the instructions. To enforce it, use branch protection on GitHub.
- Where an agent cannot start other agents, the Claude you talk to does the work of the two leads.

pstack is a port by Michael Denyer (MIT). The original is by Lauren Tan (poteto). None of it is copied here.
