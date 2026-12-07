---
name: visualize
description: Answer as a simple picture - a flow, steps, comparison or structure - inline in chat or as an artifact page. Use when Barry types /visualize, asks to see something, or asks for a flow, diagram or visual version of an answer.
---

# /visualize

Barry thinks in pictures. Show the answer as one simple visual, with one or two lines of text at most. If text follows the command, visualize that. If not, visualize the last answer or the current topic.

## Pick the form

Pick the simplest form that fits the content:

| Content | Form |
|---|---|
| Steps or a process | Flow, left to right |
| A choice | Decision tree, one question per branch |
| Before and after, or options | Two or three columns side by side |
| Parts of a system | Boxes and arrows, grouped |
| Events over time | Timeline |
| Numbers | Use the `dataviz` skill instead |

## Pick the place

- **In chat** by default. Call `mcp__visualize__read_me` (modules `diagram`, platform `desktop`) silently, then `mcp__visualize__show_widget` with an SVG.
- **Artifact** when Barry asks for one, when it's for someone else, or when it needs more than about 12 boxes. Load the `artifact-diagramming` skill first. Inline `~/claude-kit/artifact-style.css` and use only its variables.
- **Neither works:** a Mermaid block in the reply.

## Keep it simple

- **7 boxes or fewer.** More than 12 means split it into two pictures.
- **One direction.** Left to right for flows, top to bottom for trees. No crossing lines.
- **Labels of 1 to 4 words.** Verbs for steps, nouns for things. Detail goes in a small second line, never a paragraph.
- **One accent color** for the box that matters most: the decision, the problem or "you are here". Everything else neutral.
- **Shapes mean one thing each.** Rounded box for a step, diamond for a decision, pill for start and end.
- **Label every arrow that isn't obvious**, such as "yes", "no" or "on fail".
- **Works in light and dark.** Use the theme variables, never hard-coded colors.
- **No decoration.** No icons, shadows, gradients or 3D unless they carry meaning.

## The reply

One line above the picture saying what it shows. Nothing after it, unless something needs Barry's call.
