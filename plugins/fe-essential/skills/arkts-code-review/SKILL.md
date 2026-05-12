---
name: arkts-code-review
description: Review ArkTS / HarmonyOS code for lifecycle, state, ArkUI structure, and common defects.
---

# ArkTS Code Review

Use this skill when reviewing ArkTS, HarmonyOS, ArkUI, or `.ets` code.

## Checklist

1. Component lifecycle usage.
2. Decorator correctness: `@State`, `@Prop`, `@Link`, `@Observed`, `@ObjectLink`, `@Builder`, `@Entry`.
3. `build()` method structure and excessive recomputation.
4. Event handler binding and closure state.
5. Resource references and platform APIs.
6. Type safety, null handling, and ArkTS restrictions.
7. Performance issues in frequently rebuilt UI sections.

## Output format

- Bugs
- Risky patterns
- Suggested fixes
- Test suggestions
