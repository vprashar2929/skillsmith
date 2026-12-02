---
name: ship-away
description: Trigger this if the user says "ship away".
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# Ship away

The user is leaving. Take the request through a merged pull request.

For an existing task PR, check GitHub's `isInMergeQueue` and `autoMergeRequest` before changing its branch. While verification is pending, dequeue any existing entry with `dequeuePullRequest` using the PR node ID, then disable active auto-merge. Read both fields again. If the PR already landed, report what happened. If you cannot keep it open through verification, report the blocker before pushing.

1. Identify the existing PR's base or the intended target of a new PR. Use a task branch. For code changes, apply [SOLID principles](../solid-principles/SKILL.md) to the design as you implement the request. Commit the smallest scoped change and rebase onto the freshly fetched target before testing and review.
2. Run the checks this repository already uses for that area. When the repository has tests for this area, add one test that fails without the fix. When the change is visible in the app, run the app, look at that behavior, and keep a screenshot when the screen is the proof.
3. For anything beyond a docs or chore typo, run `ask-sol` against the same target. Proceed only with a `pass` on the exact commit going to the PR and checks covering that commit. If the loop ends without a pass, report the blocker. Save the verified head SHA as `verified_sha` along with the target. For the typo exception, record why it applies and the SHA you checked.
4. Open or update the pull request with `open-pr` against that target.
5. Run `watch-checks`. After any fix, rebase, conflict resolution, or external push, inspect the change and repeat steps 2 and 3 on the new head. If the PR is retargeted, repeat those steps against its new base. Read the live PR again. Require green required checks, completed expected automated reviews for the verified head, and resolution of every blocking finding, including inline threads.
6. Immediately before merging, match the live base and head to the target and SHA recorded in step 3. Confirm the PR is open, up to date, mergeable, has the required approvals, and has no active request for changes or blocking thread. Use `gh pr merge "$pr_url" --match-head-commit "$verified_sha"` with the repository's allowed merge method or queue. If the head or target changes, return to verification. Keep branch protection in force and follow the PR through any queue until GitHub reports it merged. Do not pass `--admin`.

Ask with the harness's question tool when it has one, and otherwise leave the pull request open and begin the final message with the question, in these cases: you cannot show the change works, the pull request cannot merge, the next step deletes data or touches production, or another open pull request already replaces this one.

The final message has the pull request link, the merge commit, the checks you ran, and the choices you made.
