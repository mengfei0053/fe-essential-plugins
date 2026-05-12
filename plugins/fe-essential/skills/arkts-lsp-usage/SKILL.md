---
name: arkts-lsp-usage
description: Use ArkTS LSP features in Claude Code for .ets / HarmonyOS projects.
---

# ArkTS LSP Usage

Use this skill when working on `.ets`, ArkTS, ArkUI, or HarmonyOS projects.

## Workflow

1. Prefer LSP-backed diagnostics before editing.
2. Check definitions, references, and symbols when changing component APIs.
3. Keep edits scoped and testable.
4. For package install or `npx`, use the official npm registry to avoid mirror lag:

```bash
npx --yes --registry https://registry.npmjs.org/ @fe-essential/arkts-lsp
```

## Validation

- Open representative `.ets` files.
- Verify diagnostics do not regress.
- Run project type/build checks when available.
