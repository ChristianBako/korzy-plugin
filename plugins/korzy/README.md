# Korzy

Parcel research for the United States. Find a land parcel by street address, coordinates or Korzy parcel ID, read its published record (parcel ID, land use, acreage, building, assessed value and last sale), look up to 25 places at once, and check what lies on the parcel, with the acres each covers (zoning, flood zones, wetlands, water and sewer service), the jurisdictions that hold it and the nearest items around it (substations, power plants, grid capacity, transmission lines, pipelines, roads, rail, ports and data center projects). Owner names are added only when you ask who owns a specific parcel. You can also report a data problem or request a feature as a support ticket.

## What it includes

- `skills/korzy`: the parcel research workflow for Korzy's five MCP tools (`lookup`, `batch`, `get_record`, `list_layers`, `support_request`), with [connection setup](skills/korzy/references/connection.md).
- `skills/get-started`: connecting an account and a first lookup.
- The Korzy MCP server connection.

## What it sends, and where

The plugin runs no local code and contains no scripts or hooks. The assistant calls only Korzy's connected MCP server over an encrypted connection with the addresses, coordinates and record IDs you ask about, and with the text of a support ticket you approve before it is sent.

Results can include the published owner name and mailing address of a parcel when you ask who owns it.

## Sign-in

The first time a Korzy tool runs, your client opens Korzy's sign-in in the browser; sign in with your Korzy account, or create one there, and approve access. No API key is needed.

Try: “Look up the parcel at 714 Mordecai Towne Place, Raleigh, North Carolina and tell me what's nearby.”

Package version 0.6.7, plugin ID `korzy-research`, released under the MIT License.
