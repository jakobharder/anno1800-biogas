# Contributing

## Content

- No rebalancing of the vanilla game. Content must feel like an addition to vanilla gameplay.
- Keep video memory usage low. Reuse existing game or shared textures where possible; avoid adding new textures unnecessarily.
- Preserve savegame compatibility: do not remove GUIDs. Provide upgrade paths for rebalanced mod content.

## Release format

- Tag and release title: `v<Version>`, matching `modinfo.json` (e.g. `v1.7.4`).
- Description: short, factual change notes. Use one sentence for a single change or bullets for multiple changes.
- State player-visible changes and any required player action.

Example:

```text
- Fixed production cycles of the biogas plant and small gas power plant.
- Fixed the New World biogas plant's income category.
```
