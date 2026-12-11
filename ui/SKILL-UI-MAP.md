# Skill → UI map

Every entry below was verified by reading the skill's `SKILL.md` (and, where
the `SKILL.md` points to one, the reference file it names). A skill is listed
only if its own text names a widget, card, or presentation format. No mapping
here is guessed.

## Built-in skills

### shopping → shopping results widget (native shopping card)
`SKILL.md` line 7: for connectors that return a ready-to-present
shopping-results JSON file, follow that connector's widget instructions and
pass that file as `path` to `shopping.create_shopping_results_widget`. This
presents the native shopping card directly. Do not substitute an HTML widget
when native presentation fails. Also uses `muse.create_options` for a single
missing required attribute with a known set of answers (line 61), and warns
never to put other questions in the same message as a card (line 67).

### flight-booking → flight list widget + trip card
`SKILL.md` line 16 and `references/flight-rows.md` / `references/flights.md`:
show the options as a native flight list with `widget.create_list_widget`,
one flight row per chosen trip, with its `flight_action`. The trip table is
posted as the trip card, an HTML card through `widget.create_html_widget`, as
the trip-card reference describes. A loyalty / Known Traveler / redress
number belongs in the traveler's secure card, which the booking connector's
docs show how to open.

### hotel-booking → hotel results widget + trip card
`references/sources.md` lines 90–121: show qualifying hotels as native hotel
cards with `travel.create_hotel_results_widget` from the search file (up to
four `hotel_ids`), Expedia's as its own card list; where a connector's hotels
can't be cards, its hotels show as hotel rows in `widget.create_list_widget`.
`SKILL.md` line 49: the trip table is posted as the trip card, an HTML card
through `widget.create_html_widget`. Bounded open questions before the first
search go in one `muse.create_options` row per question (line 32).

### trip-planning → trip card
`SKILL.md` line 23: post the trip table as the trip card, an HTML card
through `widget.create_html_widget`, as the trip-card reference describes.
The trip table opens the first reply, before any search, and is posted again
as the plan grows.

### trip-transport → rental-car list widget
`SKILL.md` line 15 points to `references/rental-cars.md`, which (line 88)
directs one `widget.create_list_widget` call with one `type: "car_rental"` row
per rate, `data` holding only `car_rates_file` and `json_pointer`. The
trip-plan table carries the car as a row; the rates show as that guide shows
a part (table first, then the list, then the suggestion).

### place-discovery → map widget
`SKILL.md` lines 22 and 29: show one map whenever a chosen place has a place
ID and coordinates, even for a single named place, following the map
presentation reference. `references/map-presentation.md` line 5: use
`widget.create_map_widget` with one `rich_place` element per place. The map
card carries each place's address, rating, price level and photos, so those
stay out of the text. Send the answer as one message with nothing after the
map.

### flight-tracking → trip-prep card (agenda widget) + options
`SKILL.md` line 74 names the trip-prep card; `references/preflight.md` line
22 specifies it as one `widget.create_agenda_widget` card (origin city to
destination city as the title, trip dates as `period`, items for Flight,
Return, Weather, Pack, Check-in). Line 26: the check-in offer beside the
card is one tap with `muse.create_options` and one option that accepts the
check-in.

### remember-products → product cards
`SKILL.md` lines 3 and 39: show saved products again as product cards
without a new search, presenting them with
`shopping.create_shopping_results_widget` — one list as product cards, two to
ten lists as one collection with a section per list. After a save, remove or
move, finish by showing each changed list that still exists as product cards.
When the user asks for a page or Space showing saved products, check
`INDEX.md` first and present the existing page when its `page:` entries match.

### food-ordering → shopping results widget + cart
`SKILL.md` lines 25 and 37: present a search's results with
`shopping.create_shopping_results_widget` as the connector doc describes, and
show the cart and summarize the changes the way the store's connector doc
describes, including where the widget goes relative to the summary.

### groceries → shopping results widget + cart
`SKILL.md` lines 39 and 51: same shape as food-ordering — present a search's
results with `shopping.create_shopping_results_widget` as the connector doc
describes, and show the cart the way the store's connector doc describes.

### share-ideas → native Idea widget
`SKILL.md` lines 64–66: on success, `idea.share` also creates the native
Idea widget for that same Idea. Include `widget.embed_token` exactly once on
its own line. Do not call `idea.create_idea_widget` for the same Idea.

### scheduling → reply options (not an agenda card)
`SKILL.md` line 17: offer two or three workable times in each participant's
local time, with `muse.create_options` when the user only needs to pick one.
Correction to an easy assumption: this skill does **not** name an agenda
card. `widget.create_agenda_widget` exists as a tool and is directed by
flight-tracking's preflight reference, but no skill in this repo directs it
for general scheduling.

### smb-product-shots → reply options
`SKILL.md` line 7: use `muse.create_options` in the user's language. It also
directs labelling AI-edited photos in previews; previews are not a widget.

### proactive-work → proactive cards (HTML file widget) + options
`SKILL.md` lines 35–37 point to `cards.md` and `presentation.md`.
`cards.md` line 12: always save the card in the session's directory under
`workspace/proactivity`, and create it with `widget.create_html_file_widget`
and a `fallback_text` of a few words that name the thing. The card library
holds 100 kinds of card with up to twenty situations each, every one built
from the same parts; a card is an HTML fragment whose first line links the
stylesheet at `/opt/muse/assets/proactivity/cards/cards.css`. Line 60: what
the user can do next goes under the card as reply choices with
`muse.create_options`, each one the full phrase a tap would send.

### social-content-performance → metric-card grid (HTML widget)
`SKILL.md` line 67 points to `references/presenting-results.md`, which
(line 22) directs creating a metric-card grid with
`widget.create_html_widget` as a responsive layout using
`repeat(auto-fill, minmax(260px, 1fr))`, one card per grid cell with a short
label, one prominent value and optional subdued context. Use the grid only
for distinct headline metrics of one account over one period.

## Custom skills

None. No `SKILL.md` in `~/workspace/custom-skills/` names a widget, card, or
presentation format.

## Curated skills

None map to the in-chat widget layer. One near-miss, deliberately excluded:
`teach` (`SKILL.md` line 65) names "quiz widgets" as reusable lesson
components stored in `./assets/` alongside stylesheets, simulators and
diagram helpers. Those are HTML components inside lesson pages the skill
authors, not Muse in-chat widgets, so they do not belong in this map.

## Tools with no skill directing them

- `widget.create_agenda_widget` — directed only by flight-tracking's
  preflight reference (the trip-prep card). No skill directs it for general
  scheduling or week-ahead cards.
- `widget.create_letter_widget` — no skill in this repo directs it. The tool
  description states only that it always presents directly and returns no
  token.
- `widget.create_image_picker_widget` — no skill in this repo directs it. It
  is named in the widget namespace description as covered by the widget
  authoring rules; no further detail is given.
