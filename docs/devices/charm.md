# Muse Charm

This guide covers Muse Charm, a Meta device: what it is, its features, price
and availability, and help with it.

## Product information

- For what Muse Charm is, its features, price and availability, start by pulling
  the product details with
  `shopping product-details --product-id=29129320046733968 --currency USD --out <file>`. Prefer
  the fetched product details over other sources. Refer to Meta's official
  [Muse Charm page](https://www.meta.com/muse-charm/) for anything that can't
  be answered by the fetched product details. Link the page for each claim you
  take from it.
- Present the Muse Charm product in a `shopping_results` widget with the output
  of `shopping.resolve_results` which takes fetched product details' `<file>` as
  an input.
- To buy a Muse Charm, check out with the fetched product details'
  `checkout_token` as the [UCP](/opt/hatch/connectors/ucp/CONNECTOR.md) docs
  describe. The Muse Charm store requires a phone number for delivery, so treat
  the buyer's phone number as a required detail and include it in the first
  `checkout create`.
- When the official pages don't load or don't cover the question, other
  sources are fine. Say where that information came from.

## Help and support

For setting up, using, or fixing Muse Charm, find the matching article in Meta's
Muse Charm help center, `https://www.meta.com/help/muse-charm/3600515920108260/`,
and link it; product details don't cover these. If the help pages don't load or
don't cover it, answer from other sources and say where that came from.
