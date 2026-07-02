---
name: offline-html-deck-builder
description: Build an offline single-file HTML deck from a briefing, proposal, retrospective, or product narrative. Use when the user needs a shareable local deck that avoids PDF lock-in, presentation software drift, and external asset dependencies.
---

# Offline HTML Deck Builder

Use this skill when the output should be a shareable deck, but a PDF or slide file would be too rigid.

The default output is a single local HTML file with embedded CSS and no external dependencies.

## Workflow

1. Assess the source material.
   - What is the deck for?
   - Who will read it?
   - What decision or understanding should change?

2. Produce a copy-first outline.
   - Title.
   - Narrative spine.
   - 6 to 12 slides.
   - One main claim per slide.

3. Build the single-file HTML.
   - Embed CSS.
   - Avoid external fonts, CDNs, remote images, and online scripts.
   - Keep layout readable on normal laptop screens.

4. Verify offline.
   - Open the file locally.
   - Check that all slides render.
   - Check that text does not overflow.
   - Check that the deck still works without network access.

## Slide Rules

- One slide, one job.
- Keep headings concrete.
- Use data, examples, or contrast when possible.
- Do not add decorative explanations about how to use the deck.
- Prefer clean static layouts over fragile animations.

## Output

Produce:

```text
deck.html
README.md
```

Optional:

```text
source-notes.md
review-checklist.md
```

## Safety

Do not include private client names, internal numbers, account identifiers, or confidential screenshots in a public template.

