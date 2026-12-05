# JstOG

Claude Code plugins for the JstOG brand.

## Plugins

| Plugin | What it does |
|---|---|
| `jstog-brand` | Skill + `/jstog-brand:brand-page` command that apply JstOG colors, type, spacing, voice and money-reporting rules to anything Claude builds. |

## Install

In Claude Code:

```
/plugin marketplace add jstog56-bot/JstOG
/plugin install jstog-brand@jstog
```

Or test locally from a clone:

```
claude --plugin-dir ./plugins/jstog-brand
```

## Edit the brand

Brand values live in `plugins/jstog-brand/skills/jstog-brand/references/`:
- `tokens.json` — source of truth (colors, type, spacing, radius, usage notes)
- `tokens.css` — CSS variables pages copy in; keep in sync with `tokens.json`

Colors and fonts are starter picks (v0.1). Swap in real brand values when ready and bump `version` in `plugin.json` and `marketplace.json`.
