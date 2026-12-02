---
name: watch-checks
description: Trigger this if the user says "watch checks".
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# Watch checks

Find the task PR and record its URL, base, and head SHA. Identify which automated reviews the repository requires or the user expects. Read current checks, review decisions, and outstanding comments before waiting.

Use `gh pr view "$pr_url" --comments` for the conversation and review summaries. Read inline threads on the PR's GitHub host, across all pages:

```sh
pr_id=$(gh pr view "$pr_url" --json id --jq .id)
gh api graphql --paginate -f id="$pr_id" -f query='
  query($id: ID!, $endCursor: String) {
    node(id: $id) { ... on PullRequest {
      headRefOid
      reviewThreads(first: 100, after: $endCursor) {
        nodes { id isResolved isOutdated comments(first: 1) { nodes { url } } }
        pageInfo { hasNextPage endCursor }
      }
    } }
  }'
```

Open each unresolved thread and read its replies. Check the finding against the current code, including when its original line is outdated. Follow the repository's instructions for the reviewer or bot. Fix verified defects in scope. Explain dismissals, use `pr-note` for authorized replies, and resolve a thread only after its reply is visible and resolution is authorized.

When a fix changes a code boundary or caller contract, apply the relevant [SOLID principles](../solid-principles/SKILL.md). Test each fix before pushing. If the base moved and the PR needs a rebase, fetch the actual target and preserve other contributors' changes. Use a lease against the previously observed remote head when rewriting the task branch. After each update, repeat checks and thread reads on the new head and tell the calling skill which SHA changed. If another PR supersedes this one, ask before closing it.

Use the environment's PR watcher when available. `gh pr checks "$pr_url" --watch` waits for CI. If CI finishes first, keep watching for outstanding expected automated reviews. Check each review's commit or the bot's completion check against the current head. After the last expected review finishes, reread decisions and inline threads. If the head changes while reading, repeat on the new SHA. If the environment cannot wait or review state is unreadable, report the pending gate. On a rate limit, check `gh api rate_limit` and honor the reset.

Finish on a fresh read of the same head. Report the PR URL, head SHA, required check results, completed or pending reviews, and how outstanding threads were handled. A required check that also fails on the base remains a blocker. Report a required human approval separately so `leave-ready` can hand off when that is the only remaining gate.
