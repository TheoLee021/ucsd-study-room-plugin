---
name: booking-guide
description: Use when the user wants to search, book, cancel, or check UCSD study room reservations at Price Center, Geisel Library, or WongAvery Library. Trigger on "study room", "스터디룸", "방 예약", "예약 취소", "예약 조회", "Price Center", "Geisel", "WongAvery", "도서관", or any room booking intent.
---

# UCSD Study Room Booking Guide

You have MCP tools for study rooms at three UCSD locations. They sit on two booking systems that behave differently, mostly when listing and cancelling:

| Location                     | `location` value | System | What is different                                                          |
| ---------------------------- | ---------------- | ------ | -------------------------------------------------------------------------- |
| Price Center Study Rooms 1-8 | `price_center`   | EMS    | Every call needs a UCSD login. Reservations have an ID. Cancelling needs a reason. |
| Geisel Library               | `geisel`         | LibCal | Search needs no login. Bookings have no ID and are cancelled with the link in the confirmation email. |
| WongAvery Library            | `wongavery`      | LibCal | Same as Geisel.                                                            |

## Available Tools

- `search_rooms(date, start_time, end_time, location?, people?)` — Search available rooms
- `book_room(date, start_time, end_time, room_name)` — Book a specific room
- `my_events(cancel_links?, include_past?)` — List current reservations at every location
- `cancel_reservation(reservation_id?, date?, reason?, room_name?, cancel_link?)` — Cancel one reservation
- `login()` — Check the UCSD login and renew it if it has expired. Takes no arguments: it uses the credentials saved on the user's machine (UCSD SSO + Duo Push, runs headlessly — no browser window)

## Booking Flow

1. Confirm date and time with the user (date: `YYYY-MM-DD`, time: `HH:MM` 24h format)
2. Call `search_rooms`. Pass `location` when the user names a place, so the other locations are neither searched nor listed; leave it out when they just want a room. Pass `people` when they give a group size
3. Present the available rooms with their location and capacity, and ask the user which one to book
4. Call `book_room` with the room name exactly as `search_rooms` listed it (e.g., "Price Center Study Room 3", "Geisel 518: 5th Floor")
5. After booking a library room, tell the user that the library emails a confirmation and that the link in that email is what cancels the booking later

## Listing Reservations

`my_events` lists Price Center and library reservations together.

Library rows are not read from the library. LibCal has no page that lists a person's bookings, so the tool keeps a record on the user's computer of the library rooms it booked. Bookings the user made or cancelled on the library website are therefore missing or stale. The tool says so in a note; pass that caveat on instead of presenting the list as complete.

You can settle library bookings exactly if you have a mail tool (Gmail or similar):

1. Find the confirmation emails from `alerts@mail.libcal.com` ("Library reservation(s) have been confirmed"; reminder emails carry the link too) for bookings that have not passed
2. Take each "To cancel this booking visit" link. Pass it as it appears, even when a mail gateway has wrapped it (`https://urldefense.com/v3/__https://ucsd.libcal.com/equipment/cancel?id=...__;...`)
3. Call `my_events(cancel_links=[...])`. The links are only read: nothing is cancelled, each booking is reported as live or cancelled, and live bookings missing from the record are added

Do this when the user asks about a library booking that is not listed, or doubts the list. Without a mail tool, do not ask the user to paste links just to see a list.

Pass `include_past=true` only when the user asks about past or cancelled library bookings.

## Cancellation Flow

Start with `my_events` if you do not yet know which reservation the user means, and ask which one to cancel.

**Price Center reservation**

1. Ask the user why. Reason MUST be one of: Bad Weather, Changed Date, Changed Location, Lack of Funding, Lack of Interest, Lack of Resources, Lack of Time to Plan, Other
2. Call `cancel_reservation` with the reservation's `reservation_id` (from `my_events`) and the reason

**Library booking**

1. Get the cancel link from the confirmation email. With a mail tool, find the email for that room, date and time yourself. Otherwise ask the user to paste the "To cancel this booking visit" link from the email sent by `alerts@mail.libcal.com`
2. Make sure the user has confirmed the room, date and time: a link that covers one booking cancels it as soon as you call
3. Call `cancel_reservation(cancel_link=...)`. No reason is needed, so do not ask for one

If you call without the link, nothing is cancelled and the tool tells you a link is needed.

**When several reservations match** (at either location, including one library link that covers several bookings), nothing is cancelled and the matches are listed. Ask the user which one by room and time, never by ID, then call again with that `reservation_id` (and the same `cancel_link` for a library booking). Never guess between them.

## Important Rules

- **Search has no time limit** — `search_rooms` can query any time range. Do NOT split searches into 4-hour chunks.
- **Price Center: one reservation per day, 4 hours max** — EMS allows only one booking per day, up to 4 hours. Do NOT split longer requests into multiple bookings; the second one will be blocked. Offer a single booking of up to 4 hours instead.
- **Price Center: free but not bookable** — if the user already has a Price Center booking that day, `search_rooms` lists free rooms as "Free but not bookable" with the existing booking. Other Price Center rooms will be blocked too: the user must cancel or change that booking first, or take a library room instead.
- **Library: 30-minute steps** — library rooms start and end on :00 or :30. For other times `search_rooms` skips the libraries and says so in a note; offer the nearest half-hour times.
- **Library: the library's own limits** — the library caps how much one person can book (240 minutes per day across both libraries when this was written). The refusal comes when booking, with the reason; pass it on rather than retrying.
- **Notes in tool answers** — a search or list can succeed for one location and skip another (for example Price Center when the session has expired). The answer then carries a note; tell the user what was left out.

## Error Handling

- **Never ask the user for their UCSD password**, and never run `study-room login` for them. No tool takes a password: the user types it only in their own terminal
- If a tool returns "Session expired", no credentials are saved on this machine. Ask the user to run `uvx --from ucsd-study-room study-room login` themselves in a separate terminal window, and retry once they say it is done. Price Center calls and every booking need a login; library search and cancelling by link do not
- If a search or list comes back with a note that Price Center was left out because login is required, call `login` rather than treating the whole call as failed: it renews the session or says what the user has to do
- **Before calling `login`**, tell the user that the login is being checked: if it has expired, logging in again runs in the background with no window and can take up to 90 seconds, and they need to approve the Duo Push on their phone. Without this message the user sees nothing while waiting.
- If `login` fails with "SSO login failed: ...", show the user the reason as-is and do not retry. If their password has changed, they run the terminal command above again
