# ui/

The presentation layer — how the agent shows things to the user. There is no
separate "UI folder" of source files in this repo, because the UI is not a
codebase: it is expressed through the widget rules, the skills' presentation
instructions, and the artifact/space docs. This section captures that layer in
three files.

## What is here

- `WIDGET-AUTHORING.md` — the in-chat widget authoring rules, transcribed
  from the `widget` tool descriptions: fragment shape, fallback text, the
  `window.hatchWidget` state bridge, theming variables, `html_file` paths,
  and the list, map, agenda, letter, and image-picker creators, plus
  `muse.create_options` and the specialized cards from the shopping, idea,
  avatar, and ui namespaces.
- `SKILL-UI-MAP.md` — skill → UI: every skill whose own text names a widget,
  card, or presentation format, with the exact mechanism it directs. Verified
  by reading the skills; nothing guessed.

## The other half of the presentation layer

In-chat widgets are only one surface. The other surface is the artifact/space
layer — pages and apps the user keeps and revisits — documented in `docs/`:

- `docs/artifacts.md` — building web pages and apps, documents, PDFs, decks,
  and spreadsheets.
- `docs/spaces.md` — spaces: pages and apps in the user's Library or sidebar.
- `docs/client-surfaces.md` — the client surfaces a page can appear on.

And the decision template, which is itself a presentation format (an
interactive HTML page with context boxes, descriptors, and a paste-back
summary), lives at `infrastructure/patterns/decisions-template.html`.

## The rule that ties the two surfaces together

From the widget descriptions: use file or web-artifact tools for documents,
dashboards, and apps the user keeps or revisits. A widget is for something
shown once in chat. If it persists, it is an artifact; if it is a moment, it
is a widget.
