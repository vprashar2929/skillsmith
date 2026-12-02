---
name: council
description: Trigger this if the user says "council".
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# Council

Ask three read-only models to review the same change, in parallel, through the harness's subagent tool. Use a high reasoning setting when the harness has one. Use the models the user names. If they name none, use Claude, Codex, and Gemini. If one of them cannot be started, say which and continue with the others. Do not swap in a different provider.

Before the first round, answer review comments you already know are valid. When the user is replacing the current approach, leave the code that is about to be removed alone.

Send the same diff and goal you would send for `ask-sol`. For code reviews, give every member the same relevant [SOLID questions](../solid-principles/SKILL.md) and ask for evidence from the changed code and its callers. Ask each reviewer for a score out of 10 and whether any finding still prevents approval. While a reviewer is still running, follow the waiting rule in `ask-sol`.

Change the code only where two or more reviews describe the same verified defect. Give the updated diff to the council after a fix. Stop after three rounds, when the council agrees, or when no shared defect is left to fix. Report the outcome for the final diff:

- **Incomplete** if any requested reviewer was unavailable, gave no verdict or score, or did not review the final diff.
- **Satisfied** if all requested reviewers scored that diff at least 8/10, approved it, and have no material objection outstanding.
- **Unresolved** otherwise. Name the objections and who raised them, including a material finding raised by only one reviewer.

Run the repository check that covers a fix. Do not push unless the user also asked to push or open a pull request.

Give the user this record at the end. When a pull request is open, put the same record in the pull request body after the problem paragraph.

```markdown
## Scores

| Round | Claude | Codex | Gemini |
| --- | --- | --- | --- |
| 1 | 6/10 | 8/10 | 7/10 |
```

Use the actual reviewers as column headings. Write `unscored` for a missing score and `unavailable` for a missing reviewer. Under the table, give the outcome, the shared fixes, and the solo notes you left alone.
