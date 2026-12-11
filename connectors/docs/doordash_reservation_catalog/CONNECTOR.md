# DoorDash Reservations

- `/opt/hatch/bin/doordash-reservation-catalog` lists DoorDash restaurants that take reservations. It needs no DoorDash account and shows no availability. Run its commands directly: offer a connect link only when a command's result asks for consent, and do not send the user to Settings.

- [Restaurant Reservations](/opt/muse/skills/restaurant-reservations/SKILL.md) compares DoorDash with the restaurant's own route and other platforms.

## Consent

- On a confidential VM, a command first asks for the user's consent instead of returning data. Follow that result's own instructions, then run the command again once the user consents.

## Find a restaurant

```text
/opt/hatch/bin/doordash-reservation-catalog lookup --query "<name>" --address "<city or street>"
```

- `lookup` takes `--query` (part of the restaurant's name), `--address` (part of its address) or a box from `--min-latitude`, `--max-latitude`, `--min-longitude` and `--max-longitude`, and needs at least one of them. Name and address matching ignores case. `--limit` sets how many stores come back, from 1 to 100, and defaults to 100.

- `--address` matches the address as DoorDash writes it, so a neighbourhood or metro-area name finds only the stores whose address uses that name. If a search with `--address` or a box finds nothing, search again by name alone or with the city or borough the address would use.

- On a confidential VM, give each box edge at most two decimal places and put no coordinates in `--query` or `--address`. For an area, prefer such a box to a neighbourhood name in `--address`.

- It prints `ok`, the HTTP `status` and `body`. `body` has `total_results`, the number of matching stores, and `stores`, each with `store_id`, `name`, `address`, `latitude`, `longitude` and `platform_url`, its DoorDash page or null. Name only restaurants it returned.

## Check availability and book

- Availability and booking go through [DoorDash](/opt/hatch/connectors/doordash_mcp/CONNECTOR.md), which needs the user's DoorDash account connected. Pass the store's `store_id` as `reservation_store_id` to `doordash_get_reservation_availabilities_for_store`.

## Related skills

- [Restaurant Reservations](/opt/muse/skills/restaurant-reservations/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
