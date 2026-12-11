# DoorDash restaurant reservations

- The reservation tools are `doordash_search_reservation_availabilities`, `doordash_get_reservation_availabilities_for_store`, `doordash_get_reservation_filters`, `doordash_preview_reservation`, `doordash_create_reservation`, `doordash_update_reservation`, `doordash_cancel_reservation`, `doordash_get_reservation` and `doordash_list_upcoming_reservations`. Read a tool's `--help`, such as `/opt/hatch/bin/doordash-mcp doordash_search_reservation_availabilities --help`, before its first call.

## Find a table

- Before the user connects DoorDash, [DoorDash Reservations](/opt/hatch/connectors/doordash_reservation_catalog/CONNECTOR.md) finds DoorDash restaurants by name, address or area. Their availability and booking need the connection.

- Offer only restaurants whose `agent_booking_mode` is `direct`. Bring up a `handoff` restaurant only when the user names it.

## Book it

- Get the guest details `doordash_create_reservation` needs before holding a time with `doordash_preview_reservation`, so the hold doesn't lapse while you ask.

## Change or cancel

- To move a booking to another restaurant, book the new table first and cancel the old one only once the new booking is confirmed, because a cancellation can't be undone.
