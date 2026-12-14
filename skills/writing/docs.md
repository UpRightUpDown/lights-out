# Docs and interface text

For docs, guides, READMEs and any words inside an app, on top of the `writing` skill. The rules come from the Google and Microsoft developer style guides, Diátaxis and Stripe's docs. Here they win over the skill's Format and Sentences rules: bold every label in docs, and `>` in a path and "Optional:" are fine.

- When the reader does something, the reader is the subject: "you", or an imperative with "you" implied. A screen, setting or path never does the reader's action. "You can install one in **Settings > Packages**", not "Settings > Packages installs one". When the app does something, the app is the subject: "The app saves the file."
- Goal first, then place, then action: "To turn a package off, open **Settings > Packages** and turn off its switch."
- Present tense: "The app saves the file", not "will save".
- Each page under `docs/` is one kind (Diátaxis): a tutorial that teaches by doing, a how-to guide for one task, reference to look things up, or an explanation of why. Link to another kind instead of mixing it in.
- No "please", "successfully", "simply", "just" or "easy". Buttons and errors follow the `design` skill.

## UI names and paths

- Write a label exactly as the screen shows it, in bold in docs: **Install**. In the app itself, write it as shown, without bold.
- Write a path through menus, tabs and sections one way: the whole path in one bold, `>` with a space each side, ending on a place: **Settings > Packages**.
- A path is a place, not a sentence's subject. Open it, or say "in". Name the control you act on in its own words: "In **Settings > Packages**, click **Edit**."
- Use the verb for the control: click a button or link, select an item in a list, menu or tab, turn a switch on or off, type in a box, press a key.
- Code font for what the reader types, file names, file paths, ids and commands. Write keys as they are printed, joined with `+`: Ctrl+Shift+P. When a key differs by platform, give both: Ctrl+K (Cmd+K on macOS).

## Steps

- Three or more actions are a numbered list, one action per step. Introduce the list with its goal: "To install a package, do the following:".
- One or two actions are a sentence, not a list, as in the goal-first example above.
- In a step or a sentence, say where before what: "In **Keys**, click the command."
- Say the result after the action when the reader can't see it: "The app restarts."
- Put what the reader needs first in a "Before you begin" section above the steps, never in a note mid-steps.
- Start an optional step with "Optional:".

## Headings

- A task heading starts with the base verb: "Install a package", not "Installing packages" or "Package installation".
- Any other heading is a noun phrase: "Packages and places". No heading starts with an -ing word.

## Notes

- A note is for something the reader can skip and still succeed. A step, a prerequisite, a result or a link goes in the text.
- A warning is for something the reader must not miss: data loss, a security risk, or a step that can't be undone.
- On GitHub, write a note as `> [!NOTE]` and a warning as `> [!CAUTION]`. Use no other kinds, and at most one per section.
