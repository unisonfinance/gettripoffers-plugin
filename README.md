# GetTripOffers

Book private airport and city chauffeur transfers from Claude. GetTripOffers covers Brisbane, the Gold Coast, the Sunshine Coast, Byron Bay and Northern NSW, to and from Brisbane (BNE), Gold Coast (OOL), Sunshine Coast (MCY) and Ballina Byron (BNK) airports. Trips are run by a licensed Queensland chauffeur operator with its own fleet: executive sedans, Mercedes V-Class and Vito vans, and two vans for groups of 8 to 14.

## What the plugin adds

- **The GetTripOffers connector**, a remote MCP server at `https://agent.gettripoffers.com/mcp`. It has nine tools: search transfers, suggest a pickup time from a flight, book, request a personal quote, get a booking, list bookings, change a booking, cancel a booking, and support contact.
- **The `book-airport-transfer` skill**, which tells Claude how to collect the trip details, show every price before booking, book only after the traveller approves, and explain the cancellation terms.

## What it sends and where

The plugin runs no code on your computer. Claude talks to the connector over HTTPS. When you sign in, the connector stores your email, name and mobile number. For each booking it stores the addresses, times, flight number, and passenger and bag counts, and shares them with the operator and the assigned chauffeur. Addresses go to Google Maps to work out the route and fare. Payments go through Stripe: you pay on a Stripe page, and card details are never seen by the connector or by Claude. Full details are in the [privacy policy](https://agent.gettripoffers.com/privacy) and [terms](https://agent.gettripoffers.com/terms).

## Sign-in

The first time Claude uses a tool, it opens a GetTripOffers sign-in page. Enter your email, then the six-digit code we email you. No password is needed.

## Prices and policy

Prices are fixed when you book. They include tolls, airport fees and GST, and child seats are free. Online bookings need 72 hours' notice. Cancellation is free until 24 hours before pickup, and after that the full fare is charged.

## Support

support@gettripoffers.com · [agent.gettripoffers.com/install](https://agent.gettripoffers.com/install)
