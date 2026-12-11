# Widget authoring

Rules for the in-chat presentation layer, transcribed from the `widget` tool
descriptions and the `muse.create_options` description. Nothing here is
invented; where a tool description gives no detail, that is stated.

## The two layers

- **In-chat widgets are transient.** They live in the current chat reply.
  Create one by passing its fields directly as tool arguments, then put the
  returned `embed_token`, unchanged, in the reply, where the widget belongs.
- **Documents, dashboards, and apps the user keeps or revisits are not
  widgets.** Use the file or web-artifact tools for those. A widget is for
  something shown once in chat, not something kept.

## HTML widgets (`widget.create_html_widget`, `widget.create_html_file_widget`)

The rules below govern both. Follow every one whenever writing or editing
widget HTML.

### Fragment shape

- For `html`, pass only the compact fragment rendered inside the existing
  iframe shell. Do not paste complete document HTML into `html`; omit
  `<!DOCTYPE>`, `<html>`, `<head>`, and `<body>` wrappers.
- Set `box-sizing: border-box` and wrap or constrain content so the widget
  never overflows the chat at any width.
- Use text labels or inline `currentColor` SVG/CSS marks for icons; do not use
  emoji as UI icons or decoration.
- Do not reference `sandbox://...` URLs or guessed internal raw-file routes
  such as `/fs/raw/...` or `/media/raw/...` from widget HTML. In-page anchors
  such as `#details` are fine.
- A remote image in widget HTML must be a stable public URL: never a signed or
  expiring CDN link (Instagram/`cdninstagram`, presigned S3, tokened URLs),
  which dies when the widget replays from history. With no stable URL, drop
  the image rather than hotlink an expiring one.
- Widget HTML is stored whole and replayed with the chat history, so it must
  stay small: 1 MB is the hard limit, and the tool rejects anything larger,
  both inline `html` and `html_file`. Never inline audio, video, or other
  media as base64 data URLs; only a tiny image or icon may ride inline as a
  data URL. For voice notes, recordings, or any real media file, do not use a
  widget at all: return the media file as an own-line sandbox link instead.

### Fallback text

- Include `fallback_text` whenever the widget has meaningful visual or
  interactive content. `fallback_text` is a concise plain-text fallback for
  the widget (at most 120 characters), such as `Solar System`, `Vendor
  Comparison`, or `Mortgage Calculator`.
- Do not render `fallback_text` inside the HTML as a heading, caption, title,
  or visible label just because the field exists. It is used outside the
  widget when the HTML cannot render and in compact surfaces such as quoted
  reply previews.

### Widget state

- Keep interactive widget state in the backend bridge, not browser storage.
  Call `window.hatchWidget.getState(defaults)` with the complete initial
  state; when no durable state exists, the bridge seeds and persists those
  defaults. Treat the returned object as the complete application state,
  replace it after every user mutation with
  `window.hatchWidget.setState(nextState)`, and re-render when the
  `hatch-widget-state` event supplies newer `event.detail.state`. Treat that
  object as the single source of truth for dynamic content such as checklist
  rows; do not keep the only copy in a JavaScript closure.
- Do not use `<form>` elements or form submission for widget interactions.
  Use buttons, inputs, and explicit event handlers that update the complete
  state through `window.hatchWidget.setState(nextState)`; the bridge, not
  browser form behavior, owns persistence.
- Never use `localStorage`, `sessionStorage`, or IndexedDB for widget state.
  Those stores are iframe/WebView-local and are not the durable Muse widget
  state bridge.

### Theming

The `html` fragment MUST be theme-aware: it renders on both light and dark
app backgrounds, so a light-only palette looks broken in dark mode. The shell
sets `html[data-theme="light"]` or `html[data-theme="dark"]` and exposes
inherited neutral-UI variables. Use each variable only for its semantic role:

- `--hatch-widget-bg` is the outer background and may be transparent.
- `--hatch-widget-surface` is a standard card or control background.
- `--hatch-widget-surface-muted` is a lower-emphasis background.
- `--hatch-widget-text` is primary foreground text or icons.
- `--hatch-widget-muted` is secondary foreground text or icons.
- `--hatch-widget-border` is for borders and dividers.
- `--hatch-widget-accent` is for accent text, icons, borders, and indicators.
- `--hatch-widget-on-accent` is the foreground for a filled accent surface.
- `--hatch-widget-focus` is for focus rings.
- `--hatch-widget-shadow` is for box shadows.

Never use `--hatch-widget-bg`, `--hatch-widget-surface`, or
`--hatch-widget-surface-muted` as a `color`; pair neutral backgrounds with
`--hatch-widget-text` or `--hatch-widget-muted`. For example, a neutral
button can pair `background: var(--hatch-widget-surface)` with
`color: var(--hatch-widget-text)` and a `--hatch-widget-border` border.
Use `--hatch-widget-accent` as a foreground or border by default. If an
intentional filled accent surface is necessary, pair it with
`--hatch-widget-on-accent`, which is supplied for that purpose and has at
least 4.5:1 contrast in both themes. Drive all neutral UI from these
variables (or from your own variables redefined under
`html[data-theme="dark"]`); do not hard-code white/near-white backgrounds or
black/gray text for neutral UI.

### `html_file` paths

- Pass a path to a local `.html` or `.htm` file. Relative paths are resolved
  from the home directory; `workspace/...`, `/workspace/...`, `~/...`,
  `file://...`, and `sandbox://workspace/...` are supported.
- Files over 1 MB are rejected. If your file is over the limit, that almost
  always means media was inlined as base64; remove the media and share it as
  a sandbox file link instead of shrinking or splitting the encoding.
- Do not pass paths under `workspace/your_files/` or
  `workspace/visual_grounding/`; those are generated artifacts and must be
  returned as own-line preview links instead of rendered with `html_file`.

## List widget (`widget.create_list_widget`)

Create a native list card of skill-directed results, links, flights, calendar
entries, or email entries. Use 1–20 rows. Rows other than flight and hotel
rows require non-empty titles. Copy image URLs from source results when
available. Use `type: "link"` with an HTTP(S) `data.url` for a row that opens
a URL and `type: "send_message"` for a row the user taps to send `data.text`
as their reply; calendar and email rows select a glyph only. Omit `type` for
a generic row. File rows are unsupported. If the active client cannot render
list cards, present the results as Markdown instead.

Row types: `generic`, `link`, `send_message`, `calendar`, `email`, `flight`,
`car_rental`, `hotel`.

- Flight rows: one complete trip per row, including every slice and
  connection. Supply either `data.flight_details_file` (a saved search file)
  with an optional `data.json_pointer`, or inline `data.flight_data`, not
  both. A list-level `more_flights` names an array of offer pointers for the
  See all view, up to 20 rows in all. A flight list may add one list-level
  `flight_action` (a `cta_text` and a `response_message_prefix` describing the
  same action) for an action other than booking; without it, rows get the
  default `Book with Muse` action.
- Hotel rows take their title, price line and photo from the saved search
  file, so they carry only `type`, an optional `subtitle` and `data`.
- Car-rental rows supply `car_rates_file` and `json_pointer` naming one saved
  rate.
- Present each result set once, using the returned embed token. Do not
  present a second copy solely to correct cosmetic details.

## Map widget (`widget.create_map_widget`)

Create a map showing real-world places and location markers. Prefer rich
places when a verified Meta place ID is available; otherwise fallback to
generic markers. Keep labels concise and add a short motivation when it
explains the user's need. Up to 24 elements. A `rich_place` element requires
`place_id` and `name`; a `marker` accepts `title`, `subtitle` and
`background_image_url`. Both require a `coordinate`.

## Agenda widget (`widget.create_agenda_widget`)

Create an agenda card in the current chat reply, such as the week ahead, a
day plan or a trip's schedule. The card is styled for you and fits the chat
in light and dark; pass only the content. Give it a short `title` such as
`Week ahead`, the `period` it covers and a one- or two-sentence `summary`.
Add up to six items that matter most, in time order. Keep each item to a
glance: a `title` of a few words, a short `time` such as `Sun 2:15`, with the
date when the period runs past a week, a `detail` of two to five words that
the title and time do not already say, such as `15 min clash`, and the `icon`
that fits. Use the `warning` icon only for an item that needs attention
first, such as a clash or a close deadline. Fill the card with plans that are
booked or confirmed only. The card carries the plan, so keep the message
around it to what the card does not show.

## Letter widget (`widget.create_letter_widget`)

The tool description states only this: it always presents directly and
returns no token. No further detail is given in the tool descriptions.

## Image picker widget (`widget.create_image_picker_widget`)

Named in the widget namespace description as one of the creators covered by
the rules in this file. No further detail is given in the tool descriptions.

## Bounded reply choices (`muse.create_options`)

For a known, bounded choice, call `muse.create_options` with the reply texts
in `options`. Tapping an option sends its exact text as the user's next
message. Put the returned `embed_token`, unchanged, in the reply, with the
question or offer it answers. Write each option as a short reply that
naturally answers the question. Generally provide no more than two options;
include more when the question depends on a larger bounded set. Do not add
question titles, descriptions, weak fallback choices, or fake free-text
choices such as "Other" or "Type your own". Do not use this tool to present
specific Meta Ads ad accounts, campaigns, ad sets, or ads.

## Specialized cards from other namespaces

Each of these is stated in its namespace's tool description, nothing more:

- **Shopping** — resolve product results and citations, read verified carts,
  and create shopping-results and shopping-cart cards. Provider-specific
  shopping capabilities come from connector docs.
- **Ideas** — create a widget for an existing idea or a group of saved ideas.
- **Avatar** — create an avatar sharing card. (The avatar tools are for
  Muse's own self-image, not the user's profile picture.)
- **UI** — create navigation cards whose UI controls run when the user taps
  them. The UI namespace also drives the user's live app UI alongside a
  reply: open a view, apply a setting, or list the targets the active client
  declares right now. Availability varies by client, so the list function is
  the authority.

## Source

Transcribed from the `widget` namespace description and the descriptions of
`widget.create_html_widget`, `widget.create_html_file_widget`,
`widget.create_list_widget`, `widget.create_map_widget`,
`widget.create_agenda_widget`, and `muse.create_options`, plus the
namespace-level descriptions of the shopping, idea, avatar, and ui
namespaces. The system prompt itself is not copied here.
