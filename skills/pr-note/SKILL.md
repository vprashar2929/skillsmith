---
name: pr-note
description: Use when posting a GitHub comment, review, or reply on the user's behalf.
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# PR note

Post comments, inline review comments, and replies in this shape:

```md
> [!NOTE]
> 🤖 **<model>** wrote this for **<user>**

The comment starts here.
```

The note contains only that attribution line. The comment sits outside the note. Use the public model name the harness reports, such as Claude, Codex, or Gemini. When it reports none, use the harness name. Keep the emoji and the bold names.

- Start the comment with the conclusion.
- Separate what you checked from the conclusion you draw.
- Name the file, check, or behavior you relied on.
- Leave out thanks and status filler.

Do not use this shape on a pull request body, a commit message, or text the user asked to post unchanged.

Preview the markdown before you post it. Read the comment, quoted text, and attachments for secrets. Keep the comment URL that GitHub returns. Resolve a review thread only after that reply has posted.
