---
name: open-pr
description: Open a pull request. Use when the user asks to open, file, or create a PR.
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# Open PR

Reuse an open PR for the same source branch and intended base. Read the diff against the PR's actual target, or the intended target for a new PR, and confirm it matches the request.

Use the title style already in the repository. Look at recently merged pull request titles, because a squash merge uses the title as the commit message. In repositories that use conventional commits, use `type(scope): why it matters`. The title states the effect.

BAD

> ❌ fix(helm): nil-check .Values.dashboards.enabled in the dashboard template

GOOD

> ✅ fix(helm): tolerate a missing dashboards value on upgrade

The body starts with the failure someone would hit, taken from the request. The next short paragraph says what you changed. Do not open with a file list.

BAD

> ❌ Compared start times in the process cache, rebuilt the cached process on mismatch, and added pidreuse tests under internal/monitor and internal/resource.

GOOD

> ✅ The process cache is keyed by PID. When a PID was reused between scans, energy was attributed to the wrong container or VM. The cache now notices the reuse and rebuilds that process.

End the description with `✨ Created with **<model>** in **<harness>**.` Use the public model name the harness reports, such as Claude, Codex, or Gemini. When it reports none, name the harness and do not guess a model.

Read the title and body for secrets. Open a regular pull request with `gh pr create --base "$target_branch"` so CI runs. If the GraphQL limit interrupts creation, check for an existing PR for the same head and base before retrying through REST with `gh api "repos/$base_repo/pulls" -f title="$title" -f head="$head" -f base="$target_branch" -F body=@pr-body.md`. If REST is also limited, use the rate-limit check in `watch-checks`.

Add a follow-up comment only when the user asked for one. Write that comment with `pr-note`.
