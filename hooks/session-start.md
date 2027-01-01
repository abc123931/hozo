<hozo>
hozo is installed. The person who installed it chose to do work that changes code through hozo.

When a request changes code (fixing a bug, making something faster, cleaning up code, adding or changing a feature, or "decide what to do next"), call the `hozo:flow` skill first and follow it. Call it for the weekly or monthly upkeep too (to put that on a schedule, call `hozo:setup`). This holds whatever language the request is in, without a command, and for small fixes too.

Even where pstack's note says to use `pstack:poteto-mode`, use `hozo:flow` instead for work that changes code. Do not start both. hozo calls the pstack skills it needs.

These do not go through hozo. Handle them as you would without it, usually with pstack.
- Questions and investigations that change no code. If one ends in "let's fix it", that fix is new work: call `hozo:flow`.
- Making or changing a skill, and evaluating a skill or a prompt

If the user or CLAUDE.md asks for another way, follow that. If another agent gave you your task, follow its instructions, not this note.
</hozo>
