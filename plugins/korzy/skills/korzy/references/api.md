# Korzy REST API

Contents: [Routes](#routes), [Lookup](#lookup), [Batch](#batch), [Owners](#owners), [Records](#records), [Support](#support), [Credits](#credits), [Errors](#errors).

The REST API at `https://api.korzy.co/v1` answers the same parcel workflow as the MCP tools. Use it only when the user asks for direct HTTP requests with their own key. Send an API key with the `api:read` scope in the `Authorization: Bearer <key>` header; keys are created on the Korzy account page (https://korzy.co/docs/authentication/#api-keys). Never put a key in a URL. Send JSON bodies (up to 64 KB) with `Content-Type: application/json`. The full reference is at https://korzy.co/docs/reference/.

## Routes

| Request | Does | Credits |
| --- | --- | --- |
| `GET /v1/layers` | Every layer: relations (`at`, `near`), geometry, default and maximum radius and limit, fields, credits, coverage and `as_of`; parcel field groups and includes | Free |
| `POST /v1/lookup` | One point or address: the layers `at` it (with the parcel found, on the parcel) and the nearest items of the layers `near` it | 1, plus 1 per layer and relation, `terrain` 2; the `owner` group doubles the base |
| `POST /v1/batch` | The same lookup for up to 25 addresses, points or parcel IDs | The sum of its items |
| `GET /v1/records/{id}` | One item by the `id` a lookup or batch returned (URL-encode it), with full `props` and `geometry` | 1 |
| `POST /v1/support` | Files a feature, data or bug ticket with Korzy | Free |

Every successful JSON response includes `request_id` and `credits` (`charged`, `refunded`). Errors return `{"detail": ..., "code": ...}`.

## Lookup

```json
{"address": "3518 Bixby Rd, Groveport, OH",
 "at": ["parcel", "county", "flood_zone"],
 "parcel": {"fields": ["identity", "land"]}}
```

Give exactly one location: `point` (`{"longitude": -82.9105, "latitude": 39.87}`, WGS84) or `address` (US address text; typos and partial addresses resolve to the best candidate). `at` is a list of layer IDs or `"*"` (every layer that supports `at`); it defaults to `["parcel"]`. `near` maps layer IDs to `{"radius_km", "limit"}`, either optional (`{}` uses the layer's defaults); it defaults to `{}`. `parcel` sets the parcel's field groups (`identity`, `address`, `location`, `land`, `building`, `value`, `sale` and `owner`; all but `owner` by default) and `include` (`shape`, `terrain`), and needs `parcel` in `at`. An unknown layer, a layer under a relation it doesn't support, a radius or limit above its maximum, or `parcel` options without the parcel layer return `422 invalid_layer`.

Its answer on 2026-11-19, abridged (`...` marks what is left out):

```json
{"point": {"longitude": -82.9105, "latitude": 39.87},
 "address": {"input": "3518 Bixby Rd, Groveport, OH", "matched": "3518 BIXBY RD, OH 43125", "match": "approximate", "candidates": ["..."]},
 "at": {"parcel": [{"id": "parcel:39049-2005c561e85ae1fe8a26", "name": "3518 BIXBY RD", "props": {"korzy_id": "39049-2005c561e85ae1fe8a26", "taxacres": 34.739}, "as_of": "2026-11-16"}],
        "county": [{"id": "county:39049", "name": "Franklin", "props": {"...": "..."}, "as_of": "2026-01-01"}],
        "flood_zone": [{"id": "flood_zone:...", "name": "X", "props": {"flood_zone": "X", "sfha": false}, "as_of": "2026-10-18", "at_point": true, "overlap": {"acres": 26.84, "share": 0.7726}},
                       {"id": "flood_zone:...", "name": "AE", "props": {"flood_zone": "AE", "sfha": true}, "as_of": "2026-10-18", "at_point": false, "overlap": {"acres": 5.139, "share": 0.1479}},
                       "..."]},
 "at_basis": {"county": {"basis": "point", "reason": "partition"},
              "flood_zone": {"basis": "parcel", "count": 4, "overlap_acres": 34.74}},
 "near": {}, "coverage": {},
 "credits": {"charged": 3, "refunded": 0}, "request_id": "..."}
```

`near` and `coverage` from another answer (9490 Innovation Campus Way, New Albany, OH, with `"near": {"substations": {"radius_km": 5, "limit": 5}}` and `sewer_service` under `at`):

```json
{"near": {"substations": {"radius_km": 5.0, "limit": 5, "truncated": true,
                          "items": [{"id": "substations:...", "name": null, "props": {"name": null, "operator": null, "maximum_voltage_kv": 138.0, "substation_function": "industrial"}, "as_of": "2025-09-09", "distance_km": 0.533}, "..."]}},
 "coverage": {"sewer_service": {"status": "unknown", "note": "Korzy's sewer service area data is published where available and maps none on the parcel; that is unknown, not an absence.", "relations": ["at"]}}}
```

- Every item has `id` (`<layer>:<record id>`, fetchable through `/v1/records/{id}`), `name`, `props`, `as_of` and, in `near`, `distance_km` (exact, from the lookup point, nearest first). Parcel items can add `shape` (GeoJSON Polygon or MultiPolygon in WGS84, simplified to about 1 m, at most 2,000 vertices; not a survey), `shape_info` and `terrain` (elevation and slope across the parcel).
- `at.parcel` holds every parcel covering the point (condo units together, up to 20). When it finds one, every other `at` layer but the jurisdictions, statistical areas and freight regions lists the features on the parcel's shape: each item adds `at_point` (whether it holds the point) and `overlap` (`acres` and `share` of the parcel, or of the parcels' combined area when several cover the point; null for lines and points), the point's first, then by overlap.
- `at_basis` (on parcel lookups) gives each `at` layer's basis: `{"basis": "parcel", "count", "overlap_acres"}`, where `count` is every feature found and `overlap_acres` the parcel acres they cover together (overlaps counted once; null when none of the items is an area), though a list holds at most 20 items; or `{"basis": "point", "reason"}` with `partition` (jurisdictions, statistical areas and freight regions), `parcel_vertices` (a parcel too intricate to test), `dense_area` (too many features near the parcel), `parcel_late` (the parcel shape came too late) or `parcel_id_unconfirmed`. Items of a layer answered at the point have `at_point` and `overlap` null or absent.
- An empty `at` list, or empty `near` items, means checked and nothing there; only `parcel` and layers with national coverage answer that way.
- `address` appears only for address input: `match` is `exact`, `approximate` or `ambiguous`; an ambiguous address is answered for the best candidate, and `candidates` lists every candidate, best first (`address`, `point`, `score`). An address-only lookup with the default `at` is a geocode. An address with no match returns `404 address_not_found`, refunded.
- Reverse geocode with `near: {"addresses": {"radius_km": 0.5, "limit": 3}}`.
- `near.<layer>` has `radius_km`, `limit`, `truncated` (more items lie within the radius than `limit`) and `items`.
- A layer that can't be answered is listed only in `coverage`, with `status` `not_covered` (no data for this place; refunded), `unavailable` (error or timeout; refunded) or `unknown` (a layer published where available maps nothing here, as with unmapped wetlands, flood areas or sewer service; charged), a `note` and the `relations` it was asked under. None of these is an absence.

Layer IDs, relations, defaults and fields are in the [layer reference](layers.md) and `GET /v1/layers`.

Zoning is answered only where a local zoning map is published and is not a legal zoning determination. A mapped water or sewer service area does not confirm service, and nearby grid capacity or lines don't establish available capacity.

## Batch

```json
{"items": [{"address": "714 Mordecai Towne Pl, Raleigh, NC"}, {"point": {"longitude": -78.6270, "latitude": 35.7999}}, {"korzy_id": "37183-676db8ae68362b7a3685"}],
 "at": ["parcel", "county"], "parcel": {"fields": ["identity", "land", "value"]}}
```

Up to 25 items, each an `address`, a `point` or a parcel `korzy_id` (normally answered for that parcel alone: it alone in `at.parcel`, the area layers for its shape; check `at_basis`, and if it says `parcel_late`, look the parcel up by its address with `parcel` in `at` and check the same `korzy_id` comes back rather than retrying the ID); `at`, `near` and `parcel` apply to every item. Returns `results` in the same order, each a lookup response or `{"error": {...}}`, and the batch's `credits`; failed items are refunded.

## Owners

Owner names and mailing addresses come only from the `owner` field group (`"parcel": {"fields": ["identity", "address", "owner"]}` on lookup or batch), which doubles the lookup's base credit, per item in a batch. Request it only when the user asks who owns a specific parcel; it is the published record, not proof of title. Records never include owner fields.

## Records

`GET /v1/records/parcel%3A37183-676db8ae68362b7a3685` returns the item with full `props` and `geometry`. Any item `id` from any layer works, exactly as returned.

## Support

```json
{"type": "data", "message": "Please add parcel coverage for Loving County, TX.", "context": {"request_id": "..."}}
```

`type` is `feature`, `data` or `bug`; `message` is up to 4000 characters; optional `context` takes `request_id`, `korzy_id`, `longitude`, `latitude` and `endpoint`. It creates a ticket and returns `201` with `ticket_id` and `status`. Send it only when the user asks.

## Credits

API and MCP requests share the account's credits. Requests spend the plan's monthly credits first, then any extra credits on the account. Monthly credits reset at the start of each calendar month (UTC), and unused monthly credits carry over once. Any failed request is refunded. When credits run out, requests return `429` with `resets_at`; nothing is charged automatically.

## Errors

| Status | Action |
| --- | --- |
| `401` | Check the key; it may be revoked or expired |
| `402` | `subscription_required`: the account's free credits are used up, or the request needs a plan the account doesn't have (Ask); see https://korzy.co/docs/authentication/#active-plan |
| `403` | The key lacks `api:read`, or owner data isn't available to the organization (`owner_data_unavailable`) |
| `404` | `address_not_found` or `record_not_found`: check the address or ID; don't guess a replacement. `no_data`: the point is outside the regions Korzy serves. `not_found`: a batch parcel ID with no point |
| `422` | `invalid_request`, `invalid_layer` or `invalid_id`: correct the field the body names |
| `429` | Wait for `Retry-After`; monthly exhaustion also returns `resets_at`; `support_rate_limited` is a per-organization limit |
| `503`, `504` | Temporarily unavailable (`unavailable`; 504 is a lookup that timed out); retry after `Retry-After` with backoff |
