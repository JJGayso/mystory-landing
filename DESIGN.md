# My.Story landing design

Written before the rebuild so the page follows product decisions, not model defaults.

Sources checked:
- [Anti-Slop Field Guide](https://cschuman.github.io/design-antislop/)
- [Kesai: 30 tells of AI-generated UI](https://kesai.dev/design/tells)
- [Copywriting AI tells](https://github.com/coreyhaines31/marketingskills/blob/main/skills/copywriting/references/ai-tells.md)
- [How to spot an AI-built website](https://falia.co/en/insights/web-design/spot-ai-built-website/)
- App Store listing and `docs/onboarding-spec.md`

## Who this page is for

Someone on an iPhone whose camera roll is full of days they never look at again. They want those days kept, privately.

## What they should see first

The real Home screen, with Remember this? on it. Then one App Store download button.

## Look

The product already has a look: dusk navy from the App Store screenshots, cream type, Lora for story text, the book icon. The site uses that, not a second brand.

| Token | Value | Why |
|-------|--------|-----|
| Ground | `#1b1a28` | Sampled from the App Store screenshot navy |
| Ink | `#f4efe6` | Cream, same family as the app |
| Muted | `#c8c0b4` | Secondary copy, still above 4.5:1 on the ground |
| Line | `#3a3848` | Hairline only where a boundary is real |
| Button | `#f4efe6` on `#1b1a28` | One action color |

No terracotta accent. No purple. No radial blobs. No glass. No glow.

## Type

- Headlines: Lora, because the journal uses Lora
- UI and body: Source Sans 3, so the page is not Inter-by-default
- Sentence case headings
- No all-caps eyebrows, no highlighted word in the H1

## Layout

- Left-aligned hero, screenshot on the right
- One primary button
- Product moments as alternating rows: screenshot + a short claim
- No feature-card grid, no three equal loop cards, no icon tiles
- Spacing: 8px base, tighter inside a row, looser between rows
- Radius: 4px on buttons, 0 on the page. Phone screenshots keep their own device corners

## Copy rules

- Use App Store and onboarding language: Remember this?, keep, caption, talk, On This Day
- If a sentence would still work on another journal app, rewrite it
- Ban: negation lists, "not X, just Y", colon reveals, em dashes, crumb/loop marketing, feed contrasts
- Say each fact once
- No invented stats, ratings, or download counts
- Privacy claims must match `privacy.html`

## Never

Inter as the only face. Pill badge above the headline. Three identical cards. Frosted nav. Gradient text. Hover-lift on every control. Section subtitles that restate the heading.
