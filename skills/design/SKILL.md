---
name: design
description: 'Design for anything someone sees: pick the look before code, build to a floor, check the render. Also when the user says "polish" or "this looks generic".'
---

<!-- Changed from Impeccable (Copyright 2025 Paul Bakaus) and Anthropic's frontend-design (Copyright (c) 2025 Anthropic), both Apache License 2.0: rewritten and combined for lights-out. License in ./LICENSE. -->

# Design

Make the look a choice: decide it before code, build to the floor, then look at the render and fix what it shows. This runs inside `building` and `options`. The project's design system and the user's words outrank everything here.

## 1. Read what is already true

Read the project's look: tokens, theme, shared components, `DESIGN.md` or `docs/design.md` if there is one, and a screenshot of a page near the change. Then name which case this is.

- **Extend.** A new screen, section, component or state inside an existing look inherits that look. Build it from the project's own components and tokens, the way the code around them does. On Operate, add the change's rows to the project's What shows list.
- **Redesign.** The idea asks for a new look. Keep the content, behaviour and constraints, and build the new look from step 2 up.
- **New.** No visual system exists yet. Choosing one is the user's call, so the idea is significant: follow `options`. The picked option's design section goes in the plan.

Then name the surface's mode, from the surface itself (a dev tool's landing page is Persuade):

| Mode | Surfaces | Ambition shows as |
|---|---|---|
| Operate | App UI, dashboards, settings, editors, admin, tools | Precision. Familiar patterns, density, the same parts everywhere. |
| Read | Docs, guides, articles, changelogs | A comfortable measure and clear wayfinding. |
| Persuade | Landing pages, pricing, marketing | A point of view, committed. A visitor knows what this is and what to do within seconds. |

Done when you have written the case and the mode in the plan, or in the thread when there is no plan.

## 2. Decide the look

For redesign and new, add a design section to the plan, or to the thread when there is no plan, before any code. Extend skips to step 3.

- **Scene.** One sentence: who uses it, where, under what light. Light or dark follows from the scene.
- **Colour.** A strategy, then four to six named hex values. Operate and Read are restrained: tinted neutrals plus one accent, kept for primary actions, selection and state. Persuade may let one colour own whole regions.
- **Type.** Faces, roles and scale. Operate takes one workhorse sans on a fixed rem scale, steps of 1.125 to 1.2. Persuade takes a face with character, chosen for this subject.
- **Layout.** One sentence and an ASCII wireframe of the first screen.
- **Signature.** The one memorable thing. Everything around it stays quiet.
- **What shows.** For Operate, a two-column list: what shows by default, and what waits one key, menu or setting away. Write it into the project's `DESIGN.md` (or `docs/design.md`), with its tokens, so later changes follow it.

Then read [tells.md](tells.md) and check the section against its looks. If someone could guess the look from the category alone, change that part and note what changed.

Done when the design section has every line its mode takes and the tells check.

## 3. Build to the floor

The floor is what everything the change adds or changes ships with, whatever the look. Gaps outside the change go in the decision log.

- **Contrast.** Body and placeholder text at least 4.5:1, large text 3:1. Secondary text on a coloured surface takes a tint of that colour.
- **Spacing.** One scale. Tight inside groups, generous between them, more space above a heading than below it.
- **Type.** Body text 65 to 75 characters wide. Large headings tracked slightly tighter, about -0.02em. Changing or aligned numbers use `tabular-nums`.
- **States.** Each interactive part the change adds or changes has default, hover, focus, active and disabled. Each view it adds or changes has the loading (a skeleton in place), error and empty (what goes here and how to add it) states it can reach. Leave out states the real code path can't reach, and never simulate one to show it.
- **One vocabulary.** One button shape, one form-control style, one icon set at one stroke weight, from a real icon library or authored SVG.
- **Elevation.** Each layer gets one cue: a border, or a shadow with an offset and a soft blur.
- **Overlays.** Use `<dialog>`, the popover API, `position: fixed` or a portal, so a clipping parent leaves them whole. Reach for inline or progressive disclosure first, and a modal when the task needs protected focus.
- **Browser parts.** Focus rings, text selection, caret, scrollbars and link underlines, themed from the palette.
- **Motion.** Motion shows a change of state, gives feedback, or explains. Keep actions repeated many times a day, and anything started from the keyboard, instant. Otherwise 150 to 250 ms, ease-out, on `transform` and `opacity` named one by one. Popovers grow from their trigger. Honour `prefers-reduced-motion`.
- **Responsive.** Works from 1440 down to 390 wide, with the page fitting the viewport's width at every size.
- **Disclosure.** Show by default only what the person acts on now. Where there are internals (ids, internal statuses, timings, logs, file paths, debug commands), they wait behind one developer setting, off by default. Status colour appears only when something needs the person; success takes no colour.
- **Assume, don't ask.** When a choice in the interface can be undone in one step, or nearly everyone would pick the same, the interface picks it, with no prompt and no notice. It asks its user only before a step that can't be undone.
- **Copy.** The user's words for things ("notifications", where the system says "webhook config"). A button names its action ("Save changes") and the result echoes it ("Publish" leads to "Published"). Errors say what happened and how to fix it. Sentence case, real content.

Done when every floor line holds for what the change adds or changes.

## 4. Look at the render

1. Open the change in T3's Browser panel (`preview_status`, `preview_open`, `preview_navigate`, `preview_resize`, `preview_snapshot`), or the harness's browser elsewhere. Capture 1440 and 390 wide, plus the user's viewport if the harness reports it.
2. Drive each state the change touches: hover, keyboard focus, error, empty, loading, overlong text. Let entrance motion finish before each capture.
3. Check the screenshots line by line against the plan, the floor and [tells.md](tells.md). If an element the change added does no work, remove it.
4. Fix everything that look found, then look once more. After the second look, record what remains in the decision log.

Done when both widths and every touched state are captured from the final commit, and each floor line and tell is checked against them. `verification` uses these screenshots as evidence.
