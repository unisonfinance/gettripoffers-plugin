---
name: book-airport-transfer
description: Quote, book, change or cancel a private chauffeur transfer in South East Queensland or Northern NSW (Brisbane, Gold Coast, Sunshine Coast, Byron Bay, Ballina) with the GetTripOffers tools. Use when someone asks for an airport transfer, a car or van to or from BNE, OOL, MCY or BNK, a hotel-to-airport ride, or wants to check, change or cancel a transfer they booked.
---

# Book an airport or city transfer

The GetTripOffers connector prices trips live, books them straight into the operator's dispatch, and takes payment through a link the traveller opens. Follow these steps so the traveller always knows the price and terms before anything is booked or charged.

## 1. Collect the trip

Ask only for what is missing:

- Pickup and drop-off: an address, hotel name, suburb or airport code (BNE, OOL, MCY, BNK).
- Date and time, with the timezone. Queensland is UTC+10 all year (no daylight saving). Northern NSW is UTC+11 from October to early April.
- Number of adults, children under 7 (they need a child seat, fitted free), infants, and bags.
- The flight number for any airport trip.

If the traveller gives a flight instead of a pickup time, call `suggest_pickup_time` first.

## 2. Quote

Call `search_transfers`. Show every option with its vehicle, total price in AUD, passenger and bag capacity, and the free cancellation deadline. Do not round prices or leave any option out.

If `search_transfers` returns an error instead of quotes, tell the traveller what it says:

- `licence`: trips that both start and finish in NSW cannot be done. A NSW pickup is fine when the trip ends in Queensland.
- Notice: online bookings need at least 72 hours. For anything sooner, offer `request_quote` or the support phone from `get_support_info`.

Offer `request_quote` instead of instant booking for more than 14 passengers, several stops, hourly hire, return trips in one request, fully booked dates, or anything the search cannot price. Nothing is charged for a quote request.

## 3. Book only after a clear yes

Call `create_booking` only after the traveller has approved one specific option and its exact price. Use one `idempotency_key` per booking and reuse it if you retry, so the traveller is never booked twice. Then give the traveller the `payment_url`: the booking is held for 30 minutes and is confirmed once paid.

## 4. Afterwards

- `get_booking` and `list_my_bookings` show status, the driver's name and phone once assigned, and the meeting point.
- `modify_booking` changes the time, flight, addresses or contact details. A lower fare is refunded. A higher fare on a paid booking is refused: explain that the traveller would need to cancel and rebook.
- `cancel_booking` is free until 24 hours before pickup, with a full refund. Inside 24 hours the full fare is kept: tell the traveller this and get their agreement before cancelling with `accept_charges`.
- `get_support_info` gives the support email and phone and the live policy.
