---
description: Run codex + agy (Antigravity) in parallel and reconcile via advisor() on a plan/finding/design/text-or-file. Manual override for the triangulate skill.
argument-hint: [file-path | inline text | (omit to use most recent proposal)]
---

You are being invoked manually via `/triangulate`. Apply the `triangulate` skill end-to-end.

**Argument provided (may be empty):** $ARGUMENTS

Resolve the argument per this resolution order:
1. If `$ARGUMENTS` is an existing file path → read the file and use as the artifact.
2. If `$ARGUMENTS` is non-empty text but not a path → use as inline artifact.
3. If `$ARGUMENTS` is empty → use the most recent plan/finding/design from conversation context.
4. If `$ARGUMENTS` is empty AND no plausible recent artifact exists → ask the user *"What should I send to codex + agy? Paste text or supply a file path."* and stop. Do not auto-fire.

Then proceed through the skill's Steps 1–5. After Step 5, do not transitively re-invoke `/triangulate`.
