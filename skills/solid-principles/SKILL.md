---
name: solid-principles
description: Use SOLID principles when making a code change or reviewing a diff.
metadata:
  maintainer: "Vibhu Prashar"
  source: "https://github.com/vprashar2929/skillsmith"
---

# SOLID principles

Start with the behavior the user asked for. Follow a caller through the code you are changing or reviewing. Check the principles that apply to that path, whether the code uses functions, modules, or classes.

- **Single responsibility (SRP).** Look for work that changes for different reasons. If changing an export format also means editing the measurement calculation, keep the formatting separate.
- **Open/closed (OCP).** Use the extension point the project already has. If exporters are registered in one place, add the new exporter there and leave the existing implementations alone.
- **Liskov substitution (LSP).** Check what the caller expects when it swaps implementations. Run the same case against both when the change affects accepted inputs, results, errors, or side effects.
- **Interface segregation (ISP).** Check which methods the caller uses. If a test double for a reader has to implement unused writes and deletes, narrow the interface the reader accepts.
- **Dependency inversion (DIP).** If a rule only needs a lookup, pass it that operation. Let the code that sets up the caller choose the storage adapter.

When making a change, keep the edit small and preserve the behavior callers rely on. Reuse what the project has. Add an abstraction only when you can name the problem it solves here.

For a review, leave the code alone. Point to the line, name the caller or extension it affects, and suggest the smallest fix. Explain what happens in practice.

> The file exporter returns success after a failed write. The collector clears its buffer on success, so it drops those samples. Return the write error and test that the collector keeps the batch for retry.

Use the severity and verdict format of the review you are doing. Block only on an issue whose impact you can show. If the user asked for a SOLID review and you find no material issue, say what you checked and what evidence supports that call.
