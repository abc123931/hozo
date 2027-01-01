---
name: setup
description: Makes a project's hozo settings (.claude/hozo.md), or fixes settings that are out of date. Use in a project that is new to hozo, or when asked, in any language, to review the settings or to set up the weekly and monthly upkeep.
---

# Make the project's settings

Copy `${CLAUDE_SKILL_DIR}/template.md` to `.claude/hozo.md` and fill in only what you know. If the file exists, do not overwrite it. Fix only what is out of date. If it is missing but an older one is in git, use that one's answers as hints and ask again. Keep the headings in English. Write the answers, and talk to the user, in the language the user writes in.

1. Find out what the repository can tell you: README, CLAUDE.md, commands in package.json and the like, CI settings, `.ael/`, `.claude/skills/`.
2. At the end of each line you fill in, write where you found it, like `(README.md)`, or `(user, <date>)` for what the user told you. If a command does no harm, run it once to check. If you did not run it, write `(not checked)`.
3. Leave fields you do not know empty, and write "None" where you checked and there is none. Do not guess. "Score changes" may stay empty: that means the shared rules.
4. Ask the user only what the repository cannot tell you and the work cannot go on without. Ask it all at once. Usually that is "Where requests and bugs come from", "Handle with care", "Security points", "How to land", and the upkeep below.
5. Never write the value of a key or password. Write only its name and where it is kept.

Do not bring in AEL, formal verification, CI, or any other tool here. Only write that it is not there.

## Upkeep: ask before you schedule

Upkeep is the weekly `pstack:correct`, and the monthly `pstack:no-prose` that follows it in the first week of the month. A plugin cannot carry a schedule, so each project sets its own.

1. **If "Upkeep" in the settings already has an answer,** follow it and do not ask again, unless the user brought it up.
2. **Look for something that already does the job.** Look at the schedules you can list, skills in `.claude/skills/`, and CI workflows with a schedule. Judge by what it does, not by its name. Look for the weekly and the monthly job separately.
   - Both are there: create nothing and change nothing. Write where they are in the settings.
   - One is there: ask only about the other.
   - You have no way to list schedules: say so, and ask the user whether one exists.
3. **Ask whether to run it on a schedule in this project.** Say what it does, the day and time you suggest, and that it uses their plan. Say that nothing lands without their yes. If this session has no tool for a lasting schedule (see 5), say here that they would have to make it themselves.
4. **On a no,** create nothing. Write "No" and the date on both lines.
5. **On a yes,** create one schedule with a scheduling tool this session really has. It has to last after this session ends. In Claude Code that is a cloud scheduled task (`/schedule`) or a Desktop scheduled task. `CronCreate` and `/loop` belong to one session and expire, so do not use them for this. Use one of these prompts.

   - Both, every week: `In this repository, use the hozo:flow skill and do the weekly and monthly upkeep.`
   - Weekly only, when a monthly job exists: `In this repository, use the hozo:flow skill and do only the weekly upkeep.`
   - Monthly only, when a weekly job exists: `In this repository, use the hozo:flow skill and do only the monthly upkeep.` Put it in the first week of the month, after the weekly one.

   Then list the schedules again to see that it is there, and write where it lives in the settings.
6. **If there is no such tool,** say so. Give the user the prompt and tell them they can make a scheduled task with it where hozo and pstack are installed: a cloud one if the repository is on GitHub, or a Desktop one on their computer. Write "Yes, not set up yet".

When you are done, tell the user in short which fields are filled and which are empty. Do not commit the file unless they ask. Say that it is not committed yet, and that other sessions and cloud schedules see it only after it is pushed.
