<!-- Changed from Impeccable (Copyright 2025 Paul Bakaus) and Anthropic's frontend-design (Copyright (c) 2025 Anthropic), both Apache License 2.0: rewritten and combined for lights-out. License in ./LICENSE. -->

# Tells

A tell is a default an agent reaches for when nothing decided otherwise. Read this when checking a plan or a render. Each tell is fine when the brief or the project's design system asks for it, or when extending a look that already uses it; anywhere else, swap it for the fix.

## Looks

Generated interfaces cluster around a few whole looks. Landing in one by default means the look was never chosen.

- Cream ground, high-contrast serif display, terracotta accent.
- Near-black ground with one neon accent and glowing edges.
- Newspaper hairlines, zero radius, small tracked mono labels.
- Content cut into identical rounded cards, one radius everywhere, the same soft grey shadow under each, gradient washes.

## Parts

| Tell | Fix |
|---|---|
| Same-size cards of icon, heading and text as the page's structure; cards inside cards | A layout drawn from the content: a list, a table, a split, prose |
| Big number, small label, supporting stats, gradient accent | Show the product doing its job |
| Small all-caps label above a heading | Let the heading stand alone |
| 01 / 02 / 03 on content that isn't a sequence | Numbers only for real steps or order |
| One headline word in italic, bold or another colour; gradient text | Emphasis from size and weight |
| Glass and blur as decoration | Solid surfaces, blur only for a real layer over content |
| Thick coloured `border-left` on cards, callouts or alerts | A tinted background or an icon |
| Border and wide soft shadow on one card | One cue: border or shadow |
| Fade-and-slide-up on every section; hover lift on every card | One orchestrated moment, and motion that answers the user |
| Monospace for a "technical" feel | Monospace for code, data and measurements |
| Meta joined with middle dots; an arrow on every link and button | Plain separators and labels that name the action |
| Sparklines, progress rings or blobs filling space | Real content, or less space |
| Emoji or unicode glyphs as icons | One icon library at one stroke weight |
| Inter, DM Sans, Space Grotesk, Plus Jakarta Sans, Fraunces or Playfair Display as the display or headline face (a workhorse sans for Operate body text is fine) | A face picked for this subject, with a reason |
