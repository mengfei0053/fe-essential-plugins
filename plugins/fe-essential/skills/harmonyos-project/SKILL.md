---
name: harmonyos-project
description: Recognize and work safely in HarmonyOS / ArkTS projects.
---

# HarmonyOS Project

Use this skill when the project contains HarmonyOS markers such as:

- `AppScope/app.json5`
- `hvigorfile.ts`
- `build-profile.json5`
- `oh-package.json5`
- `.ets` files

## Guidelines

1. Treat `.ets` files as ArkTS / ArkUI source files.
2. Preserve component lifecycle semantics.
3. Be careful with decorators such as `@State`, `@Prop`, `@Link`, `@Observed`, `@ObjectLink`, `@Builder`, and `@Entry`.
4. Avoid broad TypeScript assumptions that conflict with ArkTS restrictions.
5. Keep UI state changes explicit and easy to review.
