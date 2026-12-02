# Summerhill Co. — design system

Direction: **Letterhead** (chosen 2026-12-01). This file is the source of truth for every later build step. If code and this file disagree, this file wins.

---

## 1. Brand & thesis

- **Business:** Summerhill Co., cybersecurity consulting for small and growing businesses: risk assessments, compliance, email and cloud security, security awareness training.
- **Thesis line:** Enterprise-grade security, sized for small business.
- **Core message:** Enterprise-level cybersecurity expertise, without the enterprise-level complexity or cost.
- **Personality:** calm, plain-spoken, trustworthy, quietly expert. A consultant across the table, not a vendor with a dashboard. Clean and professional, never "futuristic" or alarmist.
- **Source of the look:** the client's logo (high-contrast serif S with a double ribbon stroke, widely spaced serif capitals) and the client's own palette.

## 2. Audience & the one job

- **Audience:** owners and office managers of small businesses (roughly 5–100 people) with no in-house security team. They're busy, not technical, and often a little anxious about compliance.
- **Where the work happens:** at the client's office, on Zoom, or over coffee, walking through their security posture and what to fix to stay compliant.
- **The one job:** get them to **contact Summerhill**, either to request a quote or to describe what they need in their own words.
- **Primary CTA label:** "Contact me". The same words appear on every button that opens the contact form.

## 3. Palette (OKLCH, named roles)

Every neutral is tinted toward the forest/sand hue. There is no pure black or white anywhere.

| Role | Name | OKLCH | Approx. hex | Use |
|---|---|---|---|---|
| `bg` | Warm Ivory | `oklch(0.953 0.008 60)` | #F4EFEB | Page background |
| `ink` | Deep Forest | `oklch(0.33 0.02 155)` | #303B35 | Logo, headings, body text |
| `surface` | Soft Sand | `oklch(0.85 0.02 75)` | #D8CFC2 | Cards, dividers, form fields' borders |
| `panel` | Muted Taupe | `oklch(0.71 0.03 95)` | #ADA691 | Secondary background bands (sparingly) |
| `quiet` | Sage Grey | `oklch(0.55 0.02 135)` | #737B70 | Secondary text, captions, credentials |
| `accent` | Moss | `oklch(0.47 0.10 152)` | ~#2F6B4A | **Only** the primary CTA, focus rings and link underlines |
| `on-accent` | Ivory Light | `oklch(0.97 0.006 60)` | — | Text on the Moss button |

Rules:
- Moss is the single saturated colour. If something that isn't a call to action wants to be Moss, it isn't allowed.
- No orange, terracotta, rust or amber anywhere (client request).
- Text on `bg` uses `ink` or `quiet` only; `quiet` is for text 14px+ and is never the only carrier of meaning.
- No gradients, no gradient text, no glassmorphism, no glow.

```css
:root {
  --bg: oklch(0.953 0.008 60);
  --ink: oklch(0.33 0.02 155);
  --surface: oklch(0.85 0.02 75);
  --panel: oklch(0.71 0.03 95);
  --quiet: oklch(0.55 0.02 135);
  --accent: oklch(0.47 0.10 152);
  --on-accent: oklch(0.97 0.006 60);
}
```

## 4. Type

| Role | Family | Weights | Use |
|---|---|---|---|
| Display | **Cormorant Garamond** | 500, 600, italic 500 | Brand name, thesis, section headings |
| Body | **Instrument Sans** | 400, 500, 600 | Paragraphs, buttons, form labels, nav |
| Utility | **Cormorant SC** | 500, 600 | Credentials and the wordmark-style line only (e.g. "Seneca Polytechnic, Cybersecurity"), tracked +0.14em, as in the logo |

All loaded from Google Fonts with `display=swap`.

**Scale** (ratio ≈ 1.25, root 17px desktop / 16px mobile):

| Token | Size | Family | Line-height |
|---|---|---|---|
| `display-xl` | clamp(2.6rem, 6vw, 4.75rem) | Cormorant 500 | 1.04 |
| `display-l` | clamp(2rem, 4vw, 3rem) | Cormorant 500 | 1.1 |
| `display-m` | 1.75rem | Cormorant 600 | 1.15 |
| `body-l` (lede) | 1.2rem | Instrument 400 | 1.6 |
| `body` | 1rem | Instrument 400 | 1.6 |
| `small` | 0.875rem | Instrument 500 | 1.45 |
| `utility` | 1rem | Cormorant SC 600, +0.14em | 1.3 |

**Do**
- Set headlines in Cormorant at large sizes, where its contrast shines; slight negative tracking (−0.005em) above 2.5rem.
- Keep body lines under ~68 characters (`max-width: 34em` on body text).
- Use sentence case for headings and buttons.

**Don't**
- No Cormorant below 1.25rem for running text: it gets spindly.
- Don't italicise or recolour a single word in a headline for emphasis.
- No all-caps labels or eyebrows above headings. The only spaced capitals are Cormorant SC credential lines.
- No monospace anywhere. No Inter.

## 5. Layout & spacing

- **Spacing scale (rem):** 0.25 · 0.5 · 0.75 · 1 · 1.5 · 2 · 3 · 4 · 6 · 8.
- **Container:** max 72rem, side padding `clamp(1.25rem, 5vw, 3rem)`.
- **Alignment:** left-aligned throughout, like a letter. The only centred element is the footer logo mark.
- **Rhythm:** generous vertical space (6–8rem between sections on desktop, 4rem on mobile). The page should feel unhurried.
- **Grid:** a simple 12-column grid; text blocks sit in columns 1–7, with supporting detail (credentials, contact info) in 9–12 on wide screens, stacking on mobile.
- **Radius:** 2px on buttons and inputs, 6px on cards. Nothing pill-shaped.
- **Borders:** 1px `surface` lines only where they separate real groups. No hairline-rule newspaper grid.

```
┌──────────────────────────────────────────────────────┐
│ Summerhill Co.                          Contact me   │
│                                                      │
│ Enterprise-grade security,                           │
│ sized for small business.                            │
│                                                      │
│ Lede, two sentences ............      SENECA POLY... │
│ [ Contact me ]                        12 YEARS ...   │
├──────────────────────────────────────────────────────┤
│ What I help with (services)                          │
│ How a review works (real sequence → numbered)        │
│ About / proof                                        │
│ Contact form                                         │
└──────────────────────────────────────────────────────┘
```

## 6. Signature element

**The ribbon S.** The logo's double-stroke S is drawn as a single large SVG line motif: one slow, thin Deep Forest ribbon (two parallel strokes, like the logo) that runs down the right edge of the hero on the hero. Beside the contact details, the logo's own S mark (`assets/summerhill-s.png`, cut from the logo, Deep Forest on transparent, no wordmark) is used instead of a second ribbon. It's the one memorable thing on the page. Everything else stays quiet.

- Built as inline SVG strokes from the logo's curve, not a raster image.
- Stroke colour `ink` at full opacity, 1.25px.
- Never more than two appearances per page. Never in Moss.

## 7. Motion

**Chosen style (Step 2, 2026-12-01): Smooth & premium.**

- Inertia scrolling (Lenis, lerp 0.09), with native scroll as the fallback if it fails to load.
- Hero text settles in on load (fade + 18px rise, 900ms, staggered 120ms).
- Soft parallax on the hero only (portrait +0.08, ribbon −0.06 of scroll).
- One reveal per section (fade + 24px rise, 800ms, once).
- These replace the "no scroll fade-ins / no parallax" lines in the restraint rule below, but only to the extent listed here. Nothing else moves.

**Structural (allowed):**
- On first load, the ribbon S draws itself once (`stroke-dashoffset`, ~1.6s, ease-out). That is the single orchestrated moment.
- The contact form's submit state transitions to its confirmation message (fade 200ms).
- Expanding FAQ answers (height + opacity, 220ms).

**Polish (allowed, small):**
- Button: background darkens slightly on hover, 120ms.
- Link underline thickens on hover, 120ms.

**Restraint rule:** no scroll-triggered fade-ins on sections, no parallax, no hover lift on cards, no animated counters. If a motion doesn't answer something the visitor did, or isn't the ribbon draw, cut it. Under `prefers-reduced-motion: reduce`, the ribbon renders fully drawn and all transitions are instant.

## 8. Components

- **Header:** brand name in Cormorant 600 (or the logo SVG) on the left, a single "Contact me" text-button on the right. No hamburger needed below four nav items.
- **Primary button:** Moss background, Ivory Light text, Instrument Sans 500, 0.85rem × 1.3rem padding, 2px radius. Focus: 3px `ink` outline, 3px offset.
- **Secondary link:** `ink` text with a 1px Moss underline, offset 0.2em.
- **Service item:** heading in Cormorant `display-m`, two to three sentences of body, a `surface` top border. Not identical shadowed cards.
- **Process steps:** numbered, because a review really is a sequence (e.g. Talk → Review → Plan → Fix).
- **Credential line:** Cormorant SC, `quiet` colour, tracked.
- **Contact form:** name, email, business name, "What are you looking for?" (textarea), optional "Request a quote" checkbox. Inputs on `bg` with a 1px `surface` border, 2px radius, focus border `accent`. Submit says "Send message"; confirmation says "Message sent. I'll reply within one business day."
- **Footer:** logo mark centred, email, location (Toronto area), privacy link.

## 9. Copy rules

- First person singular ("I"), because the client is the consultant. Speak to "you" and "your business."
- Plain language. Explain any term the first time (e.g. "MFA (a second step at sign-in)").
- Calm, not alarming: no "hackers are coming," no breach horror stats, no fear headlines.
- Name services by what the owner gets: "Find your weak spots" not "Vulnerability assessment services."
- Sentence case. No exclamation marks. No "→" appended to links or buttons. No "A · B · C" meta strings in UI copy.
- Banned words: cutting-edge, next-gen, robust, seamless, leverage, solutions (as a noun on its own), fortress, bulletproof, military-grade, cyber-ninja.
- CTA vocabulary is fixed: "Contact me" opens the form; "Send message" submits it.

## 10. Assets plan

| Asset | Look | Source |
|---|---|---|
| Logo | Deep Forest S + spaced SUMMERHILL wordmark | Client file `assets/summerhill-logo.webp`. Plan: redraw as SVG (ink colour, transparent) for crisp scaling. |
| Ribbon S motif | Two parallel thin strokes from the logo's S curve | Hand-built inline SVG |
| Portrait of the consultant | Natural light, at a café table or client office, laptop open, soft and warm-neutral, not staged stock | Client to supply, or a simple phone portrait shoot by a window |
| Meeting photo (optional) | Over-the-shoulder at a small-business desk or café, hands and notebook, no screens full of code | Client to supply; otherwise omit rather than use stock |
| Icons | None to start. If needed later: thin 1.25px line icons in `ink` | Hand-built SVG |
| Favicon | The S mark in Deep Forest on Warm Ivory | Derived from logo |

No stock photos of padlocks, hooded figures, glowing shields, binary or circuit boards.

## 11. Conversion essentials

- "Contact me" visible in the header and the hero, and the form reachable within one scroll of any section.
- Form asks for the minimum: name, email, business, what they need. Phone optional.
- Proof near the CTA: "12 years in threat intelligence and enterprise sales engineering" and "Seneca Polytechnic, Cybersecurity."
- State the reply time ("I reply within one business day").
- Say how meetings happen: "At your office, on Zoom, or over coffee."
- Plain email address shown as a fallback for people who'd rather not use a form.
- Fast: system font fallbacks, under 200 KB of assets for the first view.

## 12. Anti-patterns

- Dark "hacker" aesthetics: black backgrounds, neon green, matrix code, glitch effects.
- Padlock, shield or hooded-figure imagery.
- Orange, terracotta or any warm clay accent.
- Gradient text, glassmorphism, glows, blurred colour blobs.
- Identical rounded cards with soft grey shadows.
- All-caps eyebrow labels over every heading.
- Numbered markers on things that aren't a sequence.
- Fear-based copy or invented statistics.
- Section-by-section fade-up animations.
- Pure #000 or #fff.

## 13. References

- Client logo (`assets/summerhill-logo.webp`): source for type contrast, spacing of capitals, and the ribbon motif.
- Client's palette: Warm Ivory, Deep Forest, Muted Taupe, Soft Sand, Sage Grey.
- tucu.ca/services/cyber-security: structure reference for a plain-language small-business security services page (problem → process → services → FAQ → CTA).
- thegigswipe.com/apply: structure reference for a single-page landing page with a clear qualifying flow and repeated CTA.
- Neither reference is a visual model; the look comes from the logo.
