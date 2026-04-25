# Biome override suppression reproduction

This reproduces a case where `biome lint --suppress` applies a suppression for
`noDebugger` inside a path where the rule is disabled by an override.

## Files

- `src/regular.js`: should trigger `noDebugger`
- `foo/overridden.js`: should be excluded because the override turns
  `noDebugger` off for `foo/**`

## Steps

Run these commands:

```bash
biome lint .
```

Expected: Biome reports `noDebugger` only for `src/regular.js`.

```bash
biome lint --suppress --reason "TODO: ignored in override" --only noDebugger .
```

Actual: Biome adds suppressions to both `src/regular.js` and
`foo/overridden.js`.

Expected: Biome should not add a suppression to `foo/overridden.js`
because `noDebugger` is disabled there by the override.
