# Skillsmith

Skills for day-to-day work on repositories such as Kepler and Kepler Operator. They use `git` and `gh`, and they do not depend on one agent harness.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [ship-away](skills/ship-away/SKILL.md) | "ship away" | Proves and reviews the change, follows the PR through checks and feedback, and merges the verified commit. |
| [leave-ready](skills/leave-ready/SKILL.md) | "leave ready" | Prepares the PR, clears its queue entry and auto-merge, and leaves the merge to you. |
| [watch-checks](skills/watch-checks/SKILL.md) | "watch checks" | Follows CI, expected reviews, and inline threads on the current PR head. |
| [council](skills/council/SKILL.md) | "council" | Asks Claude, Codex, and Gemini to review, fixes shared defects, and reports the council as satisfied, unresolved, or incomplete. |
| [ask-sol](skills/ask-sol/SKILL.md) | "ask sol" | Sends the diff to Sol, takes a pass-or-revise decision, and repeats after agreed fixes. |
| [solid-principles](skills/solid-principles/SKILL.md) | "Review this change for SOLID." | Guides code contributions and reviews using five design principles, with findings tied to actual callers and change paths. |
| [open-pr](skills/open-pr/SKILL.md) | "open a PR" | Opens a PR whose title and body lead with the effect. |
| [pr-note](skills/pr-note/SKILL.md) | (when commenting) | Posts a GitHub note that says who is speaking, then the comment. |

## Install

Copy the desired folders under `skills/` into your agent's skills directory. `leave-ready` uses `ship-away`, which calls `ask-sol`, `open-pr`, and `watch-checks`. Include `pr-note` for comments. Use `solid-principles` on its own or install it alongside `ship-away`, `watch-checks`, `ask-sol`, and `council` for their code changes and reviews.
