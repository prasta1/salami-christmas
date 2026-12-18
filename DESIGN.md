---
name: Salami Christmas
description: A salumi advent calendar that looks like a keepsake paper calendar, printed on warm cream with one oxblood stamp.
colors:
  oxblood: "#9E2B25"
  oxblood-deep: "#7A1F1B"
  parchment: "#F2EBDD"
  butcher-paper: "#E7DCC6"
  door-closed: "#E9DCC0"
  door-open: "#F6F0E2"
  seal-text: "#F6EFDF"
  espresso-ink: "#2B2118"
  muted-bark: "#665C4D"
  hairline: "rgba(46, 42, 37, 0.12)"
typography:
  display:
    fontFamily: "Fraunces, 'Times New Roman', serif"
    fontSize: "clamp(2.6rem, 6vw, 5.5rem)"
    fontWeight: 300
    lineHeight: 1.02
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Fraunces, 'Times New Roman', serif"
    fontSize: "38px"
    fontWeight: 300
    lineHeight: 1.1
  title:
    fontFamily: "Fraunces, 'Times New Roman', serif"
    fontSize: "30px"
    fontWeight: 500
    lineHeight: 1.1
  body:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    letterSpacing: "0.18em"
  title-medium:
    fontFamily: "Fraunces, 'Times New Roman', serif"
    fontSize: "24px"
    fontWeight: 500
  title-small:
    fontFamily: "Fraunces, 'Times New Roman', serif"
    fontSize: "22px"
    fontWeight: 500
  lede:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "17px"
    lineHeight: 1.6
  body-small:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "15px"
    lineHeight: 1.6
  caption:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "14px"
  label-medium:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    letterSpacing: "0.14em"
  label-small:
    fontFamily: "Figtree, 'Helvetica Neue', Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    letterSpacing: "0.18em"
rounded:
  hairline: "2px"
  image: "12px"
  tile: "20px"
  seal: "50%"
spacing:
  door-gap: "14px"
  panel: "32px"
  gutter: "clamp(24px, 5vw, 72px)"
components:
  door-closed:
    backgroundColor: "{colors.door-closed}"
    textColor: "{colors.espresso-ink}"
    rounded: "{rounded.tile}"
  door-open:
    backgroundColor: "{colors.door-open}"
    textColor: "{colors.oxblood-deep}"
    rounded: "{rounded.tile}"
  detail-panel:
    backgroundColor: "{colors.door-open}"
    textColor: "{colors.espresso-ink}"
    rounded: "{rounded.tile}"
    padding: "32px"
  seal:
    backgroundColor: "{colors.oxblood}"
    textColor: "{colors.seal-text}"
    rounded: "{rounded.seal}"
    size: "46px"
  header-tag:
    textColor: "{colors.muted-bark}"
    rounded: "{rounded.hairline}"
    padding: "8px 14px"
---

# Design System: Salami Christmas

## Overview

**Creative North Star: "The Pocket Advent"**

A paper advent calendar you keep on the kitchen wall: cream stock, rounded doors, one red stamp. Every door is a small reveal, and the page is the card the doors are printed on. The straight-faced sincerity of the copy is carried by restrained, editorial type; the playfulness lives in the doors flipping open, not in decoration.

Density is calm and generous. Warmth comes from paper tones and a faint printed grain, not from effects. Depth is almost entirely tonal, with a single soft shadow reserved for the illustrations themselves.

**Key Characteristics:**
- Cream paper ground with a subtle multiply grain overlay
- One accent (oxblood) used as a stamp, not a flood
- Fraunces serif for voice, Figtree for utility labels
- Hairline rules instead of boxes to divide sections
- Rounded tactile doors that flip open (rotateY) to reveal illustrations

Anti-reference: no techy SaaS / landing-page look (gradients, glassmorphism, glowing CTAs).

## Colors

A warm, low-saturation paper palette with a single deep red accent.

### Primary
- **Oxblood Stamp** (#9E2B25): the seal, kicker text, italic emphasis in headings, the active door ring, the wax-seal door numerals and the Oggi tag.
- **Deep Oxblood** (#7A1F1B): text on open-door captions and links in the footer, where the lighter oxblood would be too bright.

### Neutral
- **Parchment** (#F2EBDD): page background.
- **Butcher Paper** (#E7DCC6): footer surface.
- **Closed Door Tan** (#E9DCC0): unopened door face.
- **Open Door Cream** (#F6F0E2): opened door and detail panel, a step lighter than the page so opened things feel lit.
- **Seal Cream** (#F6EFDF): text on the red seal.
- **Espresso Ink** (#2B2118): body and headings.
- **Muted Bark** (#665C4D): secondary labels, captions, counts.
- Hairlines are Espresso at 12% opacity.

### Named Rules
**The One Stamp Rule.** Oxblood is the only chromatic color. It marks things (seal, one emphasized word, the active state) and never fills large surfaces.

## Typography

**Display Font:** Fraunces (with Times New Roman, serif)
**Body Font:** Figtree (with Helvetica Neue, Arial, sans-serif)

**Character:** Fraunces brings old-print gravity with a wink; Figtree stays out of the way and handles small caps-style labels.

### Hierarchy
- **Display** (300, clamp(2.6rem, 6vw, 5.5rem), 1.02): hero headline; one key word in italic 500 oxblood.
- **Headline** (300, 38px, 1.1): section titles; italic 500 emphasis.
- **Title** (500, 30px, 1.1): salume name in the detail panel; FAQ questions and the wordmark at 22px.
- **Body** (400, 16px, 1.6): copy at 15-17px (lede 17px, panel text 15px, captions 14px); max line length 52-62ch.
- **Label** (600, 11-13px, +0.12 to +0.18em, uppercase): regions, counts, pairing headings, the wordmark sub-label.

### Named Rules
**The Italic Wink Rule.** Italic Fraunces at weight 500 is the only emphasis in headings, one word per heading.

## Layout

Single column container max 1240px with fluid side padding (24px to 72px). Sections alternate between asymmetric two-column grids (7/5, 5/7, 3/2 for calendar and detail) divided by hairline rules. The doors form a 5-column grid with 14px gaps (10px under 900px). Vertical rhythm uses large clamp()-based padding (56-112px) between sections. Under 900px everything stacks to one column and the detail panel becomes a modal bottom sheet; under 520px doors become 4 columns and Christmas spans all four as a wide door. On desktop the sticky panel caps at the viewport height and scrolls internally so the pairing and share action stay reachable on short laptops.

## Elevation & Depth

Flat and tonal. Surfaces separate by background step (parchment, door tan, open cream, butcher paper) and hairline rules or inset 1px outlines, not shadows. The only drop shadows sit under the illustrations to lift them off the paper.

### Shadow Vocabulary
- **Illustration lift** (`box-shadow: 0 6px 24px rgba(43,33,24,.28)`): detail-panel image.
- **Mini lift** (`box-shadow: 0 2px 10px rgba(43,33,24,.25)`): illustration on an opened door.
- **Inset outline** (`box-shadow: inset 0 0 0 1px rgba(46,42,37,.22)`): closed door edge; becomes a 2px oxblood inset ring when active.

### Named Rules
**The Paper-Not-Glass Rule.** No blur, no gradient surfaces, no glow. Only the grain overlay (4.5% multiply) adds texture.

## Shapes

Soft, tactile corners on the interactive objects (20px doors and panel, 12px images) against deliberately sharp 2px tags and hairline rules. The seal is a perfect circle. Illustrations are cropped square with object-fit: cover.

## Components

### Doors
- **Closed:** Closed Door Tan stock, 20px radius, 1px inset outline, with the day number set in oxblood inside a small wax-seal impression (outline ring + inner hairline). Hover and focus press the seal solid oxblood with cream type.
- **Open:** Open Door Cream with the illustration (84%, 12px radius); flips in via rotateY over 320ms ease-out. The name lives in the button's accessible label and the detail panel, not on the door.
- **Active:** 2px oxblood inset ring plus `aria-current="true"`. Focus-visible adds a 2px oxblood outline with 3px offset.
- **Today:** Visible oxblood "Oggi" tag at the top of the door during Dec 1–25; carries `aria-current="date"` when not active. Outside Advent no today tag renders.
- **Christmas door:** filled oxblood wax seal; spans all four columns as a 3.2:1 door under 520px.

### Detail Panel
Open Door Cream, 20px radius, 32px padding, sticky on desktop with a viewport-capped height and internal scroll. Empty state shows italic Fraunces prompt; selected state rises in (8px, 320ms). Ends with a hairline-separated pairing block, an outlined share action, and (for unopened previews reached by Next, Previous or a shared link) an outlined "Open door" action. Under 900px it becomes a modal bottom sheet with the page behind it made inert.

### Buttons
- **Hero CTA:** the single filled button — oxblood fill, seal-cream type, deep oxblood on hover.
- **Share / panel actions:** outlined — transparent ground, oxblood border and type, fills on hover. Share falls back to a persistent selectable link field when neither the native sheet nor clipboard is available.

### Finale
A native modal dialog fired only when the visitor actually opens the 25th door: a 7×4 wall of all 25 portrait prints (5×6 under 640px), with La Grande Tagliere as the 2×2 (mobile 2×3) hero. Paper ground wraps the wall; below it sit the italic deadpan line and the outlined "Send the calendar" action. Close returns focus to the door that completed the board.

### Seal / Wordmark
46px oxblood circle with an italic serif initial and a faint inset cream ring, next to a serif name and a tiny uppercase sub-label.

### Header Tag
Uppercase 12px label in a 2px-radius hairline border.

### Footer Links
Inline links with a hairline underline that turns oxblood on hover.

## Do's and Don'ts

### Do:
- **Do** keep oxblood to one accent per view (seal, emphasized word, active state, wax-seal numerals).
- **Do** divide sections with 1px hairlines at 12% ink.
- **Do** keep motion short (320ms ease-out) and honor `prefers-reduced-motion`.
- **Do** keep copy blocks to 52-62ch.

### Don't:
- **Don't** introduce gradients, glassmorphism, glows, or any techy SaaS/landing-page styling.
- **Don't** add Christmas-card clichés (snowflakes, green/red candy palette) or a second chromatic color.
- **Don't** add a second filled button; the hero CTA owns the filled style.
- **Don't** use shadows on surfaces; only illustrations get a lift.
- **Don't** bold headings; use Fraunces 300 with an italic 500 wink.
