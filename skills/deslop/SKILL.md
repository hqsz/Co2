---
name: deslop
description: Remove AI-generated code slop and clean up code style
---

# Remove AI code slop

Check the diff against the base branch and remove AI-generated slop introduced in the branch.

## Focus Areas

- Extra comments that are unnecessary or inconsistent with local style
- Defensive checks or try/catch blocks that are abnormal for trusted code paths
- Other patterns inconsistent with the file and surrounding codebase, unless the user's instructions say otherwise
- Declarations, arguments, return values or fields nothing use or needs, including leftovers of the old folw
- Layers with a singler caller, and generalization nothing needs yet
- Redudant fetches or calls
- Test values equal to fixture defaults, or expected values hidden in setup

## Guardrails

- Keep behavior unchanged unless fixing a clear bug.
- Prefer minimal, focused edits over broad rewrites.
- Keep the final summary concise (1-3 sentences).
