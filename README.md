# JstOG

Claude Code plugins for the JstOG brand.

## Plugins

| Plugin | What it does |
|---|---|
| `jstog-brand` | `jstog-brand` skill (colors, type, voice, money-reporting rules), `jstog-growth` skill (money-first plans, rotating offers, CTAs, posts + emails, hashtags, YouTube lead ideas) `jstog-affiliate-mall` skill (rotating affiliate offers, top-10 video research, placement map, sponsor rate card) and the `/jstog-brand:brand-page` and `/jstog-brand:top10` commands. |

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

## Set your CTA links

Edit `plugins/jstog-brand/skills/jstog-growth/references/links.md` and replace each `TODO` with your own verified LegalShield, Savings Highway and free-entry links. Claude only uses links listed there.

## Run the affiliate mall

- Add offers to `plugins/jstog-brand/skills/jstog-affiliate-mall/references/offers.csv` (one row per offer; set `rotation_slot` A–D).
- Run `/jstog-brand:top10 <keyword>` to study the top 10 videos and get a video plan plus where each offer goes.
- Placements: `placements.md`. Sponsor pricing: `rate-card.md`.
