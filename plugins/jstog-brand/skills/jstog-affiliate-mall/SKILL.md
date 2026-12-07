---
name: jstog-affiliate-mall
description: Run the JstOG rotating affiliate mall — a catalog of affiliate offers and sponsor slots that rotate through the most visible placements on YouTube and social. Use when the user asks to find top or viral videos for a niche, compare what the top 10 do, pick where to place offers or ads, rotate offers, build a sponsor rate card, attract advertisers, or plan a video that sells. Pairs with jstog-growth (CTAs, posts, emails) and jstog-brand (look, money rules).
---

# JstOG Affiliate Mall

The mall = **stores** (affiliate offers in `references/offers.csv`) + **storefront windows** (placements in `references/placements.md`) + **rotation** (which offer sits in which window this week) + **ad space** you sell to advertisers (`references/rate-card.md`).

Money comes from three lanes; every plan names which lane each action feeds:
1. **Affiliate commissions** — offers rotating through placements.
2. **Ad / sponsor slots** — sold to advertisers once the channel shows proven views.
3. **Lead capture** — email list from lead magnets, re-sold the rotating offers by email.

## Workflow (run in order)

### 1. Find — top 10 videos for the keyword
- Tools, in order of preference: vidIQ (`vidiq_keyword_research`, `vidiq_youtube_search`, `vidiq_outliers`, `vidiq_trending_videos`, `vidiq_video_stats`), else web search of YouTube results. Say which source was used.
- Pull 10 videos: title, channel, views, age, views/day, length, format (long/Short).
- Prefer **outliers** (views far above the channel's normal) over raw totals — they show the topic, not the channel, drove views.

### 2. Compare — what the winners share
Make one table, 10 rows: title pattern, hook (first 15 s), thumbnail idea, length, where they put links/offers (description line 1, pinned comment, on-screen, end screen, sponsor read), sponsor or affiliate used, keywords/hashtags.
Then list: the 3 patterns most of the top 10 share, and 1 gap none of them covers (the angle to own).

### 3. Create — original video + placement map
- Video plan modeled on the **patterns**, never copying titles, scripts, thumbnails or footage. Title, hook, outline, Short cut-downs.
- Placement map: for each window in `placements.md`, which offer from `offers.csv` goes there and why (match offer category to video topic).
- Posts + emails for the video (jstog-growth rules: keywords, hashtags, CTAs, No Purchase Necessary on giveaways).

### 4. Rotate
- Each offer row has a `rotation_slot` (A/B/C/D). Week 1 = slot A in prime windows, B in secondary; shift one step each week. Evergreen top earners stay in description line 1.
- After each rotation, log clicks/conversions in `offers.csv` (`last_result`) — "Not reported" if unknown, never 0. Drop an offer after 3 rotations with no reported sales.

### 5. Sell ad space
- When a video or Short beats the channel's median views, add its slots to `rate-card.md` and draft a pitch to matching advertisers (vidIQ `vidiq_youtube_sponsorship_search` if available, to see who sponsors similar channels).
- Never quote view or click numbers that aren't reported.

## Platform rules (keep the mall compliant)
- Tick YouTube's **"includes paid promotion"** box on any sponsored video; say "affiliate link" / "#ad" plainly near every link (FTC).
- Links in **Shorts descriptions and comments aren't clickable** — use the Shorts **related video** link to a long-form video, the channel links, or a pinned comment on the long-form video.
- No misleading titles, thumbnails or tags; no keyword stuffing; tags must match the content.
- No posting links in comments on other people's videos (spam policy).
- No copying others' content — learn patterns, make original.
- Giveaways: "No Purchase Necessary" + free-entry link + official rules link; follow YouTube contest policies.

## Deliverable checklist
- [ ] Top-10 table with source named
- [ ] 3 shared patterns + 1 gap
- [ ] Original video plan + Shorts cut-downs
- [ ] Placement map (window → offer → reason)
- [ ] This week's rotation + what changed from last week
- [ ] Posts + emails with keywords, hashtags, CTAs
- [ ] Rate-card updates / advertiser pitch where earned
- [ ] Saved editable (`offers.csv` → Google Sheet if available), location given
