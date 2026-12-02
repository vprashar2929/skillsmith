---
name: ask-sol
description: Trigger this if the user says "ask sol".
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# Ask Sol

Send the current change to a read-only Sol reviewer through the harness's subagent tool. Use the Sol model the user names. If they do not name one, use the latest Sol the harness offers.

For an existing PR, read its base branch and head SHA with `gh pr view "$pr_url" --json baseRefName,headRefOid`. Fetch that branch from the PR's base repository. Verify the local revision is the PR head or contains only the intended work on top of it. For a new PR, use the intended target branch, falling back to the repository default when no target was specified. For local work without a remote, use the supplied base, or `HEAD` for uncommitted changes alone.

Review from `git merge-base HEAD "$target_ref"` through the working tree, where `target_ref` is the fetched target or local base. Include new files in scope. If unrelated dirty changes cannot be separated, ask which ones belong. Record the base and the snapshot sent each round. For a delivery review, commit the scoped changes before sending the snapshot so a pass identifies an exact head SHA.

Each round is a new review. While that round is running, leave the diff alone. If the review errors or comes back empty, that is not a `pass`. Tell Sol the goal in one or two sentences, to skip formatting notes, and not to start other reviewers. For code reviews, include the relevant questions from [SOLID principles](../solid-principles/SKILL.md) in the brief and ask which caller or change path each finding affects. Ask for this reply:

```text
Decision: pass
```

or

```text
Decision: revise
1. high | path:line | what is wrong | suggested edit
2. normal | path:line | what is wrong | suggested edit
```

`high` means the requested behavior is wrong. `normal` means a caller will hit a real bug inside that request. `low` means anything else. Later rounds also receive the earlier findings and what you did with each one.

For a `high` or `normal` finding, fix it with the smallest edit, reject it in one sentence, or mark it as a follow-up. Leave `low` findings as follow-ups. Run the repository check that covers a fix.

Run another round after an agreed fix, up to three rounds. When that fix is for a security or data-loss bug, one more round is allowed after the third. A pass requires Sol's explicit `pass` on the current snapshot and resolution of material findings. If Sol is unavailable, the budget expires on `revise`, or a material disagreement remains, return the open decision to the caller. Do not push unless the user also asked to push or open a pull request.

Report the rounds, model, decisions, reviewed base and head (or uncommitted diff), what you fixed, and what you left.
