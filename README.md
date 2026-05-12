# FE Essential Claude Code Plugins

A custom Claude Code marketplace for FE Essential workflows, ArkTS, and HarmonyOS development.

## Install

In Claude Code:

```text
/plugin marketplace add mengfei0053/fe-essential-plugins
/plugin install fe-essential@fe-essential-plugins
/reload-plugins
```

## Included plugin

### `fe-essential`

Includes:

- ArkTS LSP integration via `@fe-essential/arkts-lsp`
- ArkTS / HarmonyOS development skills
- Frontend engineering workflow skills
- User workflow skills imported from `mengfei0053/M_Skills/skills/user`

## Local development

```bash
claude --plugin-dir ./plugins/fe-essential --debug
```

After editing plugin files in an active Claude Code session:

```text
/reload-plugins
```
