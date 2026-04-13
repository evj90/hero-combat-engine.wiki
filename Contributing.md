# Contributing

Thanks for your interest in improving HERO Combat Engine. This page covers the essentials for a small project.

---

## Reporting Bugs

Use the [Bug Report template](https://github.com/evj90/hero-combat-engine/issues/new?template=bug_report.md). Please include:

- Foundry VTT version and module version
- Steps to reproduce
- What you expected vs. what happened
- Any browser console errors (F12 → Console)

---

## Suggesting Features

Use the [Feature Request template](https://github.com/evj90/hero-combat-engine/issues/new?template=feature_request.md). Describe the use case and how it fits HERO System combat.

---

## Submitting Code

1. **Fork** the repository on GitHub.
2. **Branch** off `develop`:
   ```
   git checkout -b feature/your-feature develop
   ```
3. Make your changes. Keep commits focused and descriptive.
4. **Test** in Foundry — single player and multiplayer if possible.
5. Open a **pull request** targeting the `develop` branch.

### Branch Convention

| Prefix | Use |
|--------|-----|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation only |

### Commit Style

```
feat: short description of what changed
fix: correct segment index off-by-one in releaseHold
docs: add wiki page for settings
```

---

## Development Setup

1. Clone your fork into Foundry's `Data/modules/hero-combat-engine/` (or symlink it).
2. There is no build step for the core module — edit and reload Foundry.
3. The `tools/build-macro-registry.mjs` script (requires Node.js) regenerates the macro registry from files in `scripts/macros/`:
   ```
   node tools/build-macro-registry.mjs
   ```

---

## Code of Conduct

See [CODE_OF_CONDUCT.md](https://github.com/evj90/hero-combat-engine/blob/main/CODE_OF_CONDUCT.md). Be constructive and welcoming.
