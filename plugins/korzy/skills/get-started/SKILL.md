---
name: get-started
description: Sets up Korzy, the US parcel research plugin, by checking that its connection works and running a first parcel lookup. Use when the user has just installed Korzy, asks how to connect or set it up or what it can do, or a Korzy tool returns a sign-in or 402 error. Not for parcel research itself, which the korzy skill handles, or for setting up other tools.
---

# Get started with Korzy

The user's explicit instructions take priority over this guidance, with two exceptions that always apply: never state data Korzy did not return, and follow the `korzy` skill's rules about people (owners only when the user asks who owns a specific parcel; never compile what a person owns, monitor a person or their property, or find contact details).

Korzy is parcel research for the United States: find a parcel by address, coordinates or parcel ID, read its record, check what lies on the parcel (zoning, flood zones, wetlands, water and sewer service) and which jurisdictions hold it, and see what is nearest (substations, transmission lines, power plants, rail, ports and data center projects). Korzy answers about places the user names; it does not search for parcels by criteria, look up people by name or list what is for sale.

## Connect

1. The first time a Korzy tool runs, the client opens Korzy's sign-in in the browser. The user signs in with their Korzy account, or creates one there, and approves access; there is no key to paste.
2. If Korzy answers `402` with `subscription_required`, the account's free credits are used up or the request needs a plan the account doesn't have. Tell the user so and give https://korzy.co/docs/authentication/#active-plan; do not retry.
3. If the user already named a US address, coordinates or site, run `lookup` directly instead of stopping at setup. To verify a fresh connection with no location given, call `list_layers` (free: lists every layer, relation and credit cost) and offer to run one of the sample lookups below right away. On a sign-in error, ask the user to reconnect Korzy in their plugin or connector settings. Steps for each client are at https://korzy.co/docs/mcp/#connect.

## A first lookup

Once connected, the user can ask naturally about any US street address, property, parcel, or coordinates, without needing to name Korzy, and the `korzy` skill will look up the published records directly. If the user asks to try a demo or sample lookup, run `lookup` immediately on `3518 Bixby Rd, Groveport, OH` (with `at=["parcel", "county", "zoning", "flood_zone", "wetlands", "water_service", "sewer_service"]`) rather than waiting. Otherwise ask for an address or point they care about, or suggest one of these:

- "Look up 714 Mordecai Towne Pl, Raleigh, NC and check its zoning, flood zone, and water and sewer service."
- "Is 3518 Bixby Rd, Groveport, OH in a flood zone or wetlands, and how many acres is the parcel?"
- "What are the nearest substations and transmission lines to 9490 Innovation Campus Way, New Albany, OH 43054?"

Owner names cost double and are requested only when the user asks who owns a specific parcel. Then follow the `korzy` skill for the parcel workflow.

## When something fails

- **401:** the connection needs signing in again.
- **402 `subscription_required`:** the account's free credits are used up, or the request needs a plan the account doesn't have; say so and give the link above.
- **403:** the connection lacks access, or owner data isn't available to the organization.
- **404:** the address couldn't be matched or the record ID is wrong; ask for a corrected address, a parcel ID or a point rather than guessing other addresses.
- **429:** the rate limit was reached (wait for the `Retry-After` it gives) or the monthly credits ran out (the error gives `resets_at`; tell the user when their credits reset). Don't retry repeatedly, and never buy credits, change plans or enter payment details for the user.
- **503:** temporarily unavailable; try again later and say so rather than guessing.

Never invent records or values when Korzy can't answer. If the user wants to report wrong data or request a feature or dataset, the `korzy` skill can file a support ticket for them. For other help, users can contact Korzy at https://korzy.co/contact/.
