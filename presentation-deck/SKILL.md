---
name: presentation-deck
description: Create a full presentation deck as a self-contained HTML webpage with slide-by-slide navigation. Use when the user wants to build a deck, pitch, or multi-slide presentation. Not PowerPoint — a webpage that looks and behaves like a deck.
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task
argument-hint: [topic or content source]
---

# Presentation Deck Generator

Build a self-contained HTML presentation deck. Each slide is a full-viewport section. Navigation via scroll-snap, arrow keys, and dot indicators.

## Core Principles

### One idea per slide
Each slide should communicate a single concept. If you're tempted to add more, make another slide. A viewer should understand the slide's point within 3 seconds of looking at it.

### No scrolling within slides
Every slide must fit within 100vh x 100vw. If content doesn't fit, you have too much content. Cut words, not font size.

### Information density guidelines
- **Title slides**: Logo + one headline. Nothing else.
- **Framework/concept slides**: Heading + 3-5 items max. Each item gets a label (bold) and one line of description.
- **Data/stats slides**: 3-4 numbers max. Each with a large value and a small label.
- **Comparison slides**: 2 columns. Keep both sides balanced in visual weight.
- **List slides**: 5 items max. Each gets a short title and 1-2 sentences.
- **About/team slides**: Bullets, not paragraphs. Group under labeled sections.

### Text hierarchy
Every slide needs exactly one of these patterns:
1. **Big statement** — a single large headline that IS the slide
2. **Headline + support** — heading on left, supporting content on right (grid-2)
3. **Headline + grid** — heading above, content in equal columns below

Never put the same information in both the heading and the body content. The heading frames; the body delivers.

### Kill redundancy
If an image or graphic repeats information already present as text on the same slide, remove the image. Content should appear exactly once per slide.

## Technical Implementation

### HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Deck Title</title>
<!-- Styles + Google Fonts inline -->
</head>
<body>
<!-- Dot nav (fixed) -->
<nav class="dot-nav" id="dotNav"></nav>

<!-- Keyboard hint (fixed, fades on first interaction) -->
<div class="key-hint" id="keyHint">
  Use <kbd>&uarr;</kbd> <kbd>&darr;</kbd> arrow keys or scroll
</div>

<!-- Slides -->
<section class="slide" id="s1">
  <div class="slide-inner">
    <!-- content -->
  </div>
  <div class="slide-num">01 / N</div>
</section>

<!-- ... more slides ... -->

<!-- JS: dot nav, keyboard nav, scroll sync -->
</body>
</html>
```

### Critical CSS

```css
html {
  scroll-snap-type: y mandatory;
  overflow-y: scroll;
  scroll-behavior: smooth;
}

.slide {
  width: 100vw;
  height: 100vh;
  scroll-snap-align: start;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.slide-inner {
  width: 100%;
  max-width: 1200px;
  padding: 60px 80px;
}
```

### Navigation (JS)

Always include:
1. **Dot navigation** — fixed right side, one dot per slide, highlights active
2. **Arrow key navigation** — Up/Down/Left/Right + Space to advance
3. **Scroll sync** — IntersectionObserver keeps currentSlide in sync with scroll position
4. **Keyboard hint** — shows on load, fades after first interaction
5. **Dark slide awareness** — dot nav inverts color on dark backgrounds

### Layout Patterns

**grid-2**: Two equal columns, 60px gap. Use for headline+support or side-by-side comparison.
**grid-3/4/5**: Equal columns for lists of items. Use grid-4 for 4 items, grid-5 only if items are very short.

### Slide Variants

- **Default** (.slide): Light off-white background (#FAFAF9)
- **White** (.slide--white): Pure white (#FFFFFF), use for contrast between consecutive light slides
- **Dark** (.slide--dark): Dark background (#1C1C1C), white text. Use sparingly (1-2 per deck) for emphasis or section breaks.

Alternate light/dark thoughtfully. Never put two dark slides back-to-back unless they form a clear pair (intro + detail).

### Recurring Elements

- **Accent bar**: 3px vertical bar on left edge, subtle, anchors the slide
- **Slide number**: Bottom-right, small, muted (e.g., "03 / 09")
- **Divider**: 60px horizontal line, separates heading from body
- **Label**: Uppercase, small, tracked-out text above headings (section name)
- **Cards**: Bordered boxes for grouping related items within a slide
- **Stat blocks**: Large serif number + small uppercase label below

### Typography

Use two fonts:
- **Serif** (Playfair Display, or similar) for headings (h1, h2, h3) and stat values
- **Sans-serif** (Inter, DM Sans, or similar) for body text, labels, and UI

Scale:
- h1: clamp(3rem, 6vw, 5rem) — title slides only
- h2: clamp(2rem, 4vw, 3.2rem) — slide headings
- h3: clamp(1.2rem, 2vw, 1.5rem) — item titles within a slide
- Body: 14-15px
- Labels: 11-12px uppercase with letter-spacing

### Color

Stay grayscale. Use opacity variations of a single dark color (#1C1C1C) for all text, borders, fills:
- Full: headings, key text
- 50%: body text, descriptions
- 40%: labels, secondary text
- 15%: borders
- 5-8%: background fills, card backgrounds

For dark slides, invert: white text with opacity variations.

### Responsive

At <900px: collapse grids to single column, reduce padding, hide dot nav. The deck should still be readable on mobile even if the layout is simpler.

## Process

1. **Gather content** — Read source materials. Identify the 7-12 key points.
2. **Outline slides** — Plan each slide's single idea and layout pattern before writing HTML.
3. **Write HTML** — Single self-contained file. All CSS inline in `<style>`. All JS inline in `<script>`.
4. **Copy assets** — If images are needed, copy them into an `images/` directory next to the HTML file. Only include images that add information not present in text.
5. **Open for review** — `open path/to/deck/index.html`

## What to Avoid

- Paragraphs of text on slides (use bullets or short phrases)
- More than one level of nesting in any list
- Decorative images that don't convey information
- Gradient backgrounds or color accents (stay grayscale)
- Animations or transitions within slides (scroll-snap between slides is enough)
- Font sizes below 12px
- More than 12 slides for an intro deck, 15 for a detailed one

## Eigenomic Branding

When creating a deck for Eigenomic (proposals, pitches, internal presentations), include the Eigenomic logo on the title slide. The logo SVGs are at:
- **Light mode** (for dark backgrounds): `docs/brand/logo-dark.svg` — white text + teal accent on transparent background
- **Dark mode** (for light backgrounds): `docs/brand/logo.svg` — navy text + teal accent on transparent background

Embed the appropriate SVG inline in the title slide HTML (not as an `<img>` tag — inline the SVG directly so it renders without external file dependencies). Place it centered above the main headline, scaled to roughly 180-220px wide. Remove the background `<rect>` from the dark-mode SVG when inlining so only the logo mark and wordmark render on the slide background.

$ARGUMENTS
