# Korzy

Parcel research for the United States. Find a land parcel by street address, coordinates or Korzy parcel ID, read its published record (parcel ID, land use, acreage, building, assessed value and last sale), look up to 25 places at once, and check what lies on the parcel, with the acres each covers (zoning, flood zones, wetlands, water and sewer service), the jurisdictions that hold it and the nearest items around it (substations, power plants, grid capacity, transmission lines, pipelines, roads, rail, ports and data center projects). Owner names are added only when you ask who owns a specific parcel. You can also report a data problem or request a feature as a support ticket.

## What it includes

- `skills/korzy`: the parcel research workflow for Korzy's five MCP tools (`lookup`, `batch`, `get_record`, `list_layers`, `support_request`), with [connection setup](skills/korzy/references/connection.md), a [REST API reference](skills/korzy/references/api.md) and a [layer reference](skills/korzy/references/layers.md) generated from Korzy's layer catalogue.
- `skills/get-started`: connecting an account and a first lookup.
- The MCP server configuration: Korzy's server at `https://api.korzy.co/mcp`.

## What it sends, and where

The plugin runs no local code and contains no scripts or hooks. It sends data to two Korzy addresses and nowhere else:

- Normally, the assistant calls Korzy's MCP server at `https://api.korzy.co/mcp` over HTTPS with the addresses, coordinates and record IDs you ask about, and with the text of a support ticket you approve before it is sent.
- Only if you ask for direct HTTP requests, the assistant sends the same kinds of requests, with your own Korzy API key, to Korzy's REST API at `https://api.korzy.co/v1`, as the bundled API reference describes.

Results can include the published owner name and mailing address of a parcel when you ask who owns it.

## Sign-in

The first time a Korzy tool runs, your client opens Korzy's sign-in in the browser; sign in with your Korzy account, or create one there, and approve access. The client stores its own token, and no API key is needed. Installation steps for each client: [korzy.co/docs/mcp](https://korzy.co/docs/mcp/#connect).

Try: “Look up the parcel at 714 Mordecai Towne Pl, Raleigh, NC and tell me what's nearby.”

Documentation: [korzy.co/docs/mcp](https://korzy.co/docs/mcp/). Support: [korzy.co/contact](https://korzy.co/contact/?topic=Plugin+support). [Privacy policy](https://korzy.co/privacy/) and [terms of service](https://korzy.co/terms/).

Package version 0.6.3, plugin ID `korzy-research`, released under the MIT License.
