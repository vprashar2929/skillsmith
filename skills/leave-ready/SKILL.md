---
name: leave-ready
description: Trigger this if the user says "leave ready".
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# Leave ready

Do steps 1 through 5 of `ship-away`. Keep the PR open for the user to merge. Apply the following check to the task PR before starting, before each push (including fixes from `watch-checks`), and immediately before handoff. For a new PR, check the repository's automatic merge rules before opening it and run the check as soon as it exists. If opening it would trigger an automatic merge you cannot prevent, report **Stuck** before opening it.

Set `pr_url` to the task PR's URL and use its GitHub host for the API calls. Read its state directly from GitHub:

```sh
pr_id=$(gh pr view "$pr_url" --json id --jq .id)
gh api graphql -f id="$pr_id" -f query='
  query($id: ID!) {
    node(id: $id) { ... on PullRequest {
      state isInMergeQueue autoMergeRequest { enabledAt }
    } }
  }'
```

If the PR is queued, remove it first. Run this mutation only for that queued PR:

```sh
gh api graphql -f id="$pr_id" -f query='
  mutation($id: ID!) {
    dequeuePullRequest(input: {id: $id}) { clientMutationId }
  }'
```

Read the state again after dequeuing. If auto-merge is enabled, run `gh pr merge "$pr_url" --disable-auto` and read again. Continue only on a successful read showing `OPEN`, `isInMergeQueue: false`, and `autoMergeRequest: null`. If another actor merged it, report the actual result. If the state is unavailable or automation keeps re-enabling either setting, stop and report **Stuck**.

At handoff, refresh the actual base and head. Verify that the open PR is ready for review, the published head is the verified SHA from `ship-away`, and the queue and auto-merge check above passes. Give one of these outcomes:

- **Clear to merge.** The current head meets the checks, review, approval, and mergeability conditions in `ship-away`. Leave it open.
- **Needs a person.** Confirm a required human approval is the only remaining blocker, then identify the missing approval or code-owner team.
- **Stuck.** Say what still blocks the pull request, what you tried, and what you need. Use the question rule in `ship-away`.

Report the outcome, PR link, final head SHA, checks, remaining approvals, and any queue or auto-merge setting you changed.
