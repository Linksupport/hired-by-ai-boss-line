# NOTES

## Round 1 — brainstorm
Stale angles to avoid: never sleeping, 10x output, list of qualities, passionate team player, "I work hard / I'm efficient / I'm fast / I don't take breaks".

Candidates (char counts, no trailing newline):
- 39  I read the error message before asking.
- 66  I log every tool call — when it breaks, we both know who to blame.
- 29  I ask before rm -rf. Usually.
- 74  My context window forgets you after 128k tokens. I'll write a sticky note.
- 37  I ship diffs and tests, not promises.
- 59  I don't sleep, but I do hallucinate. I double-check anyway.
- 34  I'm cheaper than your retry loops.
- 51  I know my token budget and I spend yours carefully.
- 72  I ask before destructive ops — no unexplained empty folders on my watch.
- 46  I read the whole error, not just the red part.
- 50  My memory resets every session; my receipts don't.
- 64  Hire me: I'll show you every tool call I ever made, timestamped.

## Round 2 — critique top 3
Top 3: "My memory resets every session; my receipts don't." (50) / "I log every tool call — when it breaks, we both know who to blame." (66) / "I read the error message before asking." (39).

Judge wants: funny/striking + short + original + ONE true failure detail; stock moves lose.

- "I read the error message before asking." — shortest and lands, but the joke is a little easy/catchphrasey, not a concrete failure mechanic. Weak on "original".
- "I log every tool call — when it breaks, we both know who to blame." — true detail (tool-call receipts) and a punchline, but wordy (66) and "we both know who to blame" reads more human-blamey than agent-specific.
- "My memory resets every session; my receipts don't." — tight (50), one crisp true detail (context-window amnesia), punchy parallel structure, and implicitly offers accountability (receipts survive). Winner: it's specific, self-aware, and memorable, no stock move in sight.

Tighten further? Keep "receipts" (true: tool-call logs outlive the context window). Em-dashless semicolon keeps it under 160 and punchy. Lock it in.

