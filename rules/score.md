# Scoring rules (draft; the numbers are not settled)

Use these numbers until they are settled. If the project's settings have "Score changes", those win.

## 1. Four must-haves first

Each is "pass", "fail", or "not applicable". If even one fails, give no score and go back to 3-3. Never mark something you did not look at as a pass or not applicable.

- **It works for real (4-1):** Can never be not applicable. If there is no screen, call it the way a user would. It passes when you have seen the following. Bug: with the groundwork's steps, it no longer happens. Speed: it is faster when measured the same way. Cleanup: it matches the tests or pictures from before. New feature: it does what was asked.
- **CI (4-2):** Can never be not applicable. In a project without CI, run every test, type check, and lint in the settings locally instead. It passes if all of them pass. Report checks the settings do not list as "not checked". That alone is not a fail.
- **AEL (4-3):** Not applicable if `.ael/` has no `.k` files. Reviewer B then checks against "Structure rules" in the memo (a small fix has no memo, so this is left out too).
- **Formal verification (4-5):** Not applicable if the change is outside every verification skill and touches nothing under "Handle with care". If it touches such an area and there is no verification skill, make one in 2-5 or 4-4. If one cannot be made, give the reason and have the user decide. For a small fix, the conditions make this always not applicable.

The user decides whether to bring in AEL or formal verification. Do not add them on your own.

## 2. Take points off 100

| Weight | Points off | What kind of finding | Example |
| --- | --- | --- | --- |
| Critical | Fails at once | The live version breaks, data leaks, or money goes wrong | Someone else's data is visible, a paid feature works without paying, costs can grow without limit |
| Medium | -15 | Goes wrong when certain conditions meet | The screen freezes when the connection drops |
| Minor | -5 | Works, but will be hard to change later | The same logic is in two places |

- Go by the descriptions above. A reviewer's own label, such as High or P1, is only a hint.
- Findings with the same cause count as one.
- Drop a wrong finding only after you have read or run the code to show it is wrong, and have written why.
- Take nothing off for a problem that was there before this change. List it under "findings that remain".

## 3. 80 or more passes

- One medium and one minor: 80, pass
- Two medium: 70, fail

After a fix, go through the four must-haves again, and have a different agent look at the fix. After three fails in a row, stop fixing and ask the user whether to rethink the design (2-4).

## How to write the result

```
Must-haves: works=pass / CI=pass / AEL=n/a (no .ael) / formal=n/a (out of scope)
Findings: medium 1 (where and what), minor 1 (where and what), dropped 1 (why)
Score: 80, pass
Commit: <hash>
```
