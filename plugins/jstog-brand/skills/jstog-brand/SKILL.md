---
name: jstog-brand
description: Apply the JstOG brand to anything visual or written for JstOG — HTML pages, dashboards, reports, one-pagers, emails, slide outlines, thumbnails briefs. Use whenever the user mentions JstOG, "my brand", "on-brand", "make it look like JstOG", or asks for a report, page or doc for the JstOG business. Also enforces the JstOG money-reporting rules (missing data is never zero; pending is not cash).
---

# JstOG Brand

Starter system, v0.1. Colors and fonts are **starter picks**, not taken from a logo or existing site. If the user supplies real brand values, update `references/tokens.json` and `references/tokens.css` and say so.

## When building any visual output

1. Load `references/tokens.css` (copy it into the page's `<style>`; never retype hex values by hand).
2. Load fonts from Google Fonts: Archivo Black (display/headline) and Inter (everything else).
3. Follow the rules below; check `references/tokens.json` `usage` notes for each token.

## Color rules

- Ground is `--paper`; cards and panels are `--surface` with a 1px `--line` border. Borders, not shadows.
- Text is `--ink`; secondary text is `--ink-muted`. Never put body text on `--brand-gold` or `--accent`.
- `--brand-gold` is the signature: one hero element per screen (a headline bar, a key number, the primary button).
- `--brand-green` is the deep anchor: headers, footers, large blocks; white text on it.
- `--accent` (orange) is for calls to action and highlights only — sparingly.
- `--positive` / `--negative` mean money moving in / out. Never use them decoratively.

## Type rules

- `display` (Archivo Black, 56/0.95) — one per page, the title.
- `headline` (Archivo Black, 32/1.05) — section heads.
- `title` (Inter 600, 20/1.3), `body` (Inter 400, 16/1.55), `small` (Inter 400, 13/1.45), `label` (Inter 600, 12, uppercase, +0.06em).
- `figure` (Inter 700, tabular numbers) — every money amount and metric.

## Spacing & shape

- Spacing steps only: 4, 8, 16, 32px (`--space-1` … `--space-4`).
- Radius: `--radius-sm` 4px (inputs, chips), `--radius-md` 8px (cards), `--radius-pill` for buttons and tags.

## Voice

- Short, direct, action-first. Bullets over paragraphs. Lead with the number or the next step.
- Confident, street-smart, no hype words ("revolutionary", "game-changing"), no fake urgency.

## Money-reporting rules (non-negotiable)

- Keep three figures separate: **Earned revenue**, **Pending commissions**, **Collected cash**.
- Missing data is shown as **Not reported** — never as `$0`, never summed as zero.
- Pending commissions are never counted as cash received.
- Never invent a figure. Profit and margin are shown only when every input is reported; otherwise show **Not calculable** and name the missing input.
- Label every figure with its source and period.

## Checklist before handing over

- [ ] Uses `tokens.css` variables, no stray hex codes
- [ ] One gold hero, accent only on CTAs
- [ ] Money rules above followed; no zero-filled gaps
- [ ] Reads well printed (paper ground, ink text)
