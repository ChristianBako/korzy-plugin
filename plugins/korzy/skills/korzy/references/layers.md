# Korzy layers

Generated from Korzy's layer catalogue, the same one `list_layers()` returns for free with every field's description. Each layer answers under the relations it lists: `at` (what holds the point, or with the parcel found, what lies on the parcel) and `near` (the nearest items within a radius). Credits are per layer and per relation it is asked under.

Contents: Parcel, Addresses, Jurisdictions and zoning, Hazards and protected land, Contamination, Energy, Water and telecom, Access and logistics, Market.

## Parcel

### `parcel`: Parcel

`at`; partial: an empty list means no parcel was found at the point; free with the lookup.

Tax parcels whose boundary covers the point, with the requested field groups (parcel.fields) and includes (parcel.include: shape, terrain). When the lookup returns parcels, every other at layer but the jurisdictions, statistical areas and freight regions is answered for the parcels' shape: a feature is listed when it holds the point, or reaches more than 2 m inside the parcels and covers at least 10 square metres of them over all its pieces (on a parcel too narrow to reach 2 m inside, at least 20% of it), with at_point (whether it holds the point) and overlap (acres, and share of the parcels' combined area when several cover the point; null for lines and points), the point's first, then the largest overlap. Parcels of more than 10,000 vertices, and a layer with more than 1,000 features meeting the parcels' bounding box, are answered at the point. On a parcel lookup, at_basis gives each at layer's basis: parcel, with count (every feature found; a list holds at most 20) and overlap_acres (the acres of the parcels those features cover together, overlaps counted once, so never more than the parcels), or point with a reason (partition, parcel_late, parcel_vertices, dense_area, parcel_id_unconfirmed). A batch korzy_id item is answered for that parcel alone.

Field groups (default `identity`, `address`, `location`, `land`, `building`, `value`, `sale`; `owner` only on request): `identity`: `korzy_id`, `parcelid`, `alternate_parcel_number`, `statefp`, `geoid`, `countyname`, `updated`; `address`: `parceladdr`, `parcelcity`, `situs_state`, `situs_zip`, `municipality`, `subdivision`, `legal_description`; `location`: `longitude`, `latitude`; `land`: `taxacres`, `land_use_code`, `usedesc`, `zoning_code`, `zoning_description`; `building`: `yearbuilt`, `bldgsqft`, `living_area_sqft`, `building_count`; `value`: `totalvalue`, `land_value_usd`, `improvement_value_usd`, `assessed_value_usd`, `market_value_usd`, `taxable_value_usd`, `tax_year`, `tax_amount_usd`; `sale`: `saledate`, `saleamt`, `last_sale_document`; `owner`: `owner_name`, `owner_name_additional`, `owner_mailing_address`, `owner_type`.

## Addresses

### `addresses`: Addresses

`near`; published where available: nothing found is `unknown`; `near` radius 0.5 km (max 5), limit 3 (max 10); 1 credit.

Nearest street addresses (reverse geocode), nearest first.

Fields: `formatted_address`, `address`, `city`, `state`, `postcode`, `county`, `parcel_id`.

## Jurisdictions and zoning

### `state`: State

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The state or territory holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `county`: County

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The county or county-equivalent holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `county_subdivision`: County subdivision

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The county subdivision (township, town, census county division) holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `place`: City or place

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The incorporated place or census-designated place holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `metro_area`: Metro area

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The metropolitan or micropolitan statistical area (CBSA) holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `tribal_area`: Tribal area

`at`; `at` answered for the parcel's shape on a parcel lookup; national: an empty answer means checked, nothing there; 1 credit.

American Indian, Alaska Native and Native Hawaiian areas holding the point, or on a parcel lookup the areas on the parcel.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `congressional_district`: Congressional district

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The congressional district holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `state_legislative_upper`: State senate district

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The state legislative upper-chamber district holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `state_legislative_lower`: State house district

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The state legislative lower-chamber district holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `school_district`: School district

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

School districts holding the point: unified, elementary or secondary (props.level).

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2), `level`.

### `zcta`: ZIP code area

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The ZIP Code Tabulation Area holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `tract`: Census tract

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The census tract holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `block_group`: Block group

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The census block group holding the point.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

### `zoning`: Zoning district

`at`; `at` answered for the parcel's shape on a parcel lookup; published where available: nothing found is `unknown`; 1 credit.

Local zoning districts holding the point, or on a parcel lookup the districts on the parcel, where a local zoning map is published; elsewhere coverage is unknown, not no zoning. Not a legal zoning determination.

Fields: `name`, `code`, `description`, `state`, `geoid`, `source_release`, `source_date`, `area_m2` (m2).

## Hazards and protected land

### `flood_zone`: Flood hazard zone

`at`; `at` answered for the parcel's shape on a parcel lookup; published state by state: nothing found is `unknown`; 1 credit.

Effective flood hazard zones holding the point, or on a parcel lookup every zone on the parcel. Screening information, not a property-level flood determination; an unmapped point or parcel is unknown, not outside a flood zone.

Fields: `flood_zone`, `zone_subtype`, `sfha`, `base_flood_elevation`, `elevation_unit`, `vertical_datum`, `state`, `source_date`.

### `wetlands`: Wetlands

`at` and `near`; `at` answered for the parcel's shape on a parcel lookup; published state by state: nothing found is `unknown`; `near` radius 1 km (max 5), limit 5 (max 50); 1 credit.

Mapped wetland and deepwater habitats (at: holding the point, or on a parcel lookup on the parcel). Not a jurisdictional delineation; an unmapped point or parcel is unknown, not dry land.

Fields: `wetland_code`, `wetland_type`, `area_acres` (acre), `state`, `source_date`.

### `protected_areas`: Protected areas

`at` and `near`; `at` answered for the parcel's shape on a parcel lookup; national: an empty answer means checked, nothing there; `near` radius 10 km (max 50), limit 5 (max 50); 1 credit.

Parks, conservation land and other protected areas (at: holding the point, or on a parcel lookup on the parcel).

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `boundary_basis`, `area_acres` (acre), `source_date`.

### `critical_habitat`: Critical habitat

`at` and `near`; `at` answered for the parcel's shape on a parcel lookup; national: an empty answer means checked, nothing there; `near` radius 10 km (max 50), limit 5 (max 50); 1 credit.

Designated critical habitat for listed species (areas and stream lines; props.kind; at: holding the point, or on a parcel lookup on the parcel).

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `boundary_basis`, `area_acres` (acre), `source_date`, `kind`.

### `air_quality_areas`: Air quality designation areas

`at`; `at` answered for the parcel's shape on a parcel lookup; national: an empty answer means checked, nothing there; 1 credit.

Nonattainment and maintenance areas for national air quality standards (holding the point, or on a parcel lookup on the parcel).

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `boundary_basis`, `area_acres` (acre), `source_date`.

## Contamination

### `superfund_sites`: Superfund sites

`at` and `near`; `at` answered for the parcel's shape on a parcel lookup; national: an empty answer means checked, nothing there; `near` radius 10 km (max 50), limit 5 (max 50); 1 credit.

Superfund site boundaries and National Priorities List site points (props.kind; at: holding the point, or on a parcel lookup on the parcel).

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `boundary_basis`, `area_acres` (acre), `source_date`, `kind`.

### `brownfields`: Brownfields

`near`; national: an empty answer means checked, nothing there; `near` radius 10 km (max 50), limit 5 (max 50); 1 credit.

Brownfield properties with reported locations.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `boundary_basis`, `area_acres` (acre), `source_date`.

## Energy

### `grid_capacity`: Grid capacity

`near`; published where available: nothing found is `unknown`; `near` radius 10 km (max 50), limit 5 (max 50); 1 credit.

Utility-published load and hosting capacity records (feeders, substations, banks, projects), nearest first. Covers participating utilities only; absence is not a finding.

Fields: `utility`, `data_kind`, `scope`, `season`, `phase`, `scenario`, `coverage`, `feeder_id`, `substation`, `substation_id`, `transformer_id`, `bank_id`, `state`, `voltage_kv` (kV), `local_headroom_mw` (MW), `local_headroom_mva` (MVA), `feeder_headroom_mw` (MW), `feeder_headroom_mva` (MVA), `substation_headroom_mw` (MW), `substation_headroom_mva` (MVA), `bank_headroom_mw` (MW), `bank_headroom_mva` (MVA), `observations`, `qualifications`, `asset_status`, `asset_type`, `address`, `project_name`, `project_type`, `project_status`, `expected_in_service`, `project_description`, `transmission_node_id`, `backfeed_protection`, `source_date`.

### `transmission_lines`: Transmission lines

`near`; national: an empty answer means checked, nothing there; `near` radius 5 km (max 50), limit 5 (max 50); 1 credit.

Mapped electric transmission lines, nearest first. Distance to a line is not an interconnection point or capacity.

Fields: `owner`, `status`, `voltage_kv` (kV), `voltage_class`, `line_type`, `substation_1`, `substation_2`, `source_date`.

### `power_plants`: Power plants

`near`; national: an empty answer means checked, nothing there; `near` radius 50 km (max 100), limit 5 (max 50); 1 credit.

Power plants with operating and proposed nameplate capacity, nearest first. Generation inventory, not available power or interconnection capacity.

Fields: `plant_name`, `state`, `site_status`, `primary_fuel`, `nameplate_mw` (MW), `proposed_nameplate_mw` (MW), `generator_count`, `longitude` (degrees), `latitude` (degrees), `report_year`.

### `substations`: Substations

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Electric substations with their voltages, operator and function, nearest first; distance is to the mapped outline where there is one, else to the point. Taps, dead ends, risers and overhead-to-underground transitions on lines are not substations and are not returned. Mainly transmission substations at 69 kV and above; lower-voltage coverage is incomplete, so absence is not a finding. A nearby substation is not an interconnection point or available capacity. Unknown values are null.

Fields: `name`, `operator`, `facility_type`, `substation_function`, `maximum_voltage_kv` (kV), `minimum_voltage_kv` (kV), `voltages_kv` (kV), `voltage_inferred`, `status`, `state`, `city`, `longitude` (degrees), `latitude` (degrees), `source_date`.

### `gas_pipelines`: Natural gas pipelines

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Major interstate and intrastate natural gas pipelines, nearest first; not local distribution mains. A nearby pipeline does not establish service.

Fields: `name`, `operator`, `category`, `status`, `source_date`.

### `petroleum_pipelines`: Oil and petroleum product pipelines

`near`; national: an empty answer means checked, nothing there; `near` radius 50 km (max 250), limit 5 (max 50); 1 credit.

Crude oil, refined petroleum product and hydrocarbon gas liquid pipelines, nearest first, each with its commodity. Major interstate routes are drawn generalized (generalized true: vertices tens of kilometres apart, so the drawn line can lie a few kilometres from the pipe); other lines are mapped pipeline segments, gathering lines among them, and one pipeline can appear as several segments. Lines tagged abandoned or disused are not returned. Coverage of smaller and gathering lines is incomplete, so absence is not a finding, and a nearby pipeline does not establish access or capacity. Unknown values are null.

Fields: `commodity`, `name`, `operator`, `generalized`, `source_date`.

### `petroleum_facilities`: Refineries and petroleum terminals

`near`; national: an empty answer means checked, nothing there; `near` radius 100 km (max 500), limit 5 (max 50); `near` `kinds` filter: refinery, terminal; 1 credit.

Petroleum refineries and petroleum product terminals in one list, nearest first, each item with its kind (refinery or terminal); ask near kinds (for example ["refinery"]) for the nearest of particular kinds only. Distance is to the mapped site outline where there is one, else to the listed location (for many terminals a town-level point shared by several). Only listed facilities: plant sections, biofuel plants, closed sites, crude stations and tank farms mapped without a listing are not returned, so absence is not a finding. Refinery capacities are as reported for 2026; a listed refinery with no 2026 figures (closed or converted since its listing) is not returned. Fields marked for one kind are present only on items of that kind. Unknown values are null.

Fields: `kind`, `name`, `operator`, `city`, `state`, `report_year`, `longitude` (degrees), `latitude` (degrees), `capacity_bpd` (barrels per stream day) [refinery], `operable_capacity_bpd` (barrels per calendar day) [refinery], `operating_capacity_bpd` (barrels per calendar day) [refinery].

### `natural_gas_facilities`: Natural gas facilities

`near`; national: an empty answer means checked, nothing there; `near` radius 150 km (max 1000), limit 5 (max 50); `near` `kinds` filter: processing_plant, storage_field, lng_terminal, market_hub; 1 credit.

Natural gas processing plants, underground storage fields (one item per reservoir), mapped LNG terminals with their expansion phases, and historical market hubs in one list, nearest first, each item with its kind (processing_plant, storage_field, lng_terminal or market_hub); ask near kinds (for example ["lng_terminal"]) for the nearest of particular kinds only. Pipelines are the gas_pipelines layer. Processing plants are as reported for 2017; storage capacities for 2024; LNG liquefaction and statuses for the second quarter of 2026 (only terminals with a known location: new export sites not yet mapped are not returned); market hubs are a historical record from 1996 to 2009 (historical true, status as of report_year), not evidence a hub operates today. Fields marked for one kind are present only on items of that kind. Unknown values are null.

Fields: `kind`, `name`, `operator`, `status`, `city`, `state`, `report_year`, `historical`, `longitude` (degrees), `latitude` (degrees), `processing_capacity_mmcf_per_day` (MMcf/d) [processing_plant], `processing_flow_mmcf_per_day` (MMcf/d) [processing_plant], `reservoir` [storage_field], `field_type` [storage_field], `storage_working_capacity_mmcf` (MMcf) [storage_field], `storage_base_gas_mmcf` (MMcf) [storage_field], `storage_total_capacity_mmcf` (MMcf) [storage_field], `maximum_deliverability_mmcf_per_day` (MMcf/d) [storage_field], `terminal_type` [lng_terminal], `lng_liquefaction_bcf_per_day` (Bcf/d) [lng_terminal], `lng_peak_operating_bcf_per_day` (Bcf/d) [lng_terminal], `lng_commissioning_bcf_per_day` (Bcf/d) [lng_terminal], `lng_construction_bcf_per_day` (Bcf/d) [lng_terminal], `lng_proposed_bcf_per_day` (Bcf/d) [lng_terminal], `lng_regasification_bcf_per_day` (Bcf/d) [lng_terminal], `lng_storage_bcf` (Bcf) [lng_terminal], `hub_type` [market_hub].

### `coal_mines`: Coal mines

`near`; national: an empty answer means checked, nothing there; `near` radius 250 km (max 500), limit 5 (max 50); 1 credit.

Coal mines that reported production in 2023, with their type and output, nearest first; distance is to the mapped site outline where there is one, else to the listed location. Several mines can share one location. Mines mapped without reported production (closed and historic workings, quarries, preparation plants) are not returned. Unknown values are null.

Fields: `mine_id`, `name`, `operator`, `mine_type`, `state`, `production_short_tons` (short tons), `production_year`, `longitude` (degrees), `latitude` (degrees).

## Water and telecom

### `water_service`: Water service area

`at`; `at` answered for the parcel's shape on a parcel lookup; published where available: nothing found is `unknown`; 1 credit.

Mapped public water system service areas holding the point, or on a parcel lookup the areas on the parcel, where published; elsewhere coverage is unknown.

Fields: `name`, `operator`, `status`, `boundary_basis`, `state`, `city`, `category`, `population`, `connections`, `source_date`.

### `sewer_service`: Sewer service area

`at`; `at` answered for the parcel's shape on a parcel lookup; published where available: nothing found is `unknown`; 1 credit.

Mapped wastewater service areas holding the point, or on a parcel lookup the areas on the parcel, where published; elsewhere coverage is unknown.

Fields: `name`, `operator`, `status`, `boundary_basis`, `state`, `city`, `category`, `population`, `source_date`.

### `treatment_plants`: Wastewater treatment plants

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 3 (max 50); 1 credit.

Wastewater treatment plants, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `treatment_level`, `design_flow_mgd` (MGD), `permit_id`, `source_date`.

### `fiber_routes`: Fiber routes

`near`; published state by state: nothing found is `unknown`; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

California's state middle-mile fiber network, nearest first; other networks are not mapped.

Fields: `name`, `operator`, `category`, `status`, `source_date`.

## Access and logistics

### `roads`: Roads

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Major roads, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `functional_class`, `access_control`, `lanes`, `aadt`, `aadt_year`, `truck_percent` (percent), `speed_limit_mph` (mph), `length_miles` (miles).

### `freight_corridors`: Freight corridors

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

National highway freight network corridors, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `length_miles` (miles), `aadt`, `truck_percent` (percent).

### `bridges`: Bridges

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Bridges, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `bridge_condition`, `year_built`, `bridge_length_m` (m), `bridge_width_m` (m), `vertical_clearance_m` (m), `aadt`.

### `rail_lines`: Rail lines

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Rail lines, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `owner`, `railroad_parties`, `tracks`, `record_status`, `day_trains`, `night_trains`, `maximum_train_speed_mph` (mph), `length_miles` (miles).

### `rail_crossings`: Rail crossings

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Highway-rail grade crossings, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `railroad_parties`, `crossing_position`, `record_status`, `day_trains`, `night_trains`.

### `freight_terminals`: Freight terminals

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Intermodal freight terminals, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `railroad_parties`, `address`.

### `ports`: Ports

`at` and `near`; `at` answered for the parcel's shape on a parcel lookup; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Ports (at: areas holding the point, or on a parcel lookup on the parcel; near: nearest first).

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `annual_tonnage` (short tons), `tonnage_year`, `area_acres` (acre).

### `waterways`: Navigable waterways

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Navigable waterway segments, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `annual_tonnage` (short tons), `tonnage_year`, `length_miles` (miles).

### `navigation_facilities`: Navigation facilities

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Docks, locks and other navigation facilities, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `owner`, `address`.

### `freight_regions`: Freight analysis region

`at`; `at` answered at the point; national: an empty answer means checked, nothing there; 1 credit.

The freight analysis region holding the point.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `region_code`, `area_acres` (acre).

### `warehouses`: Warehouses

`near`; national: an empty answer means checked, nothing there; `near` radius 25 km (max 100), limit 5 (max 50); 1 credit.

Mapped warehouses and distribution buildings, nearest first.

Fields: `name`, `operator`, `status`, `state`, `city`, `category`, `source_date`, `owner`, `address`, `country`, `source_count`.

## Market

### `datacenters`: Data centers

`near`; national: an empty answer means checked, nothing there; `near` radius 10 km (max 100), limit 5 (max 50); 1 credit.

Data-center projects with status and reported capacity, nearest first. approximate_location is true when the source gives only an approximate location.

Fields: `name`, `operator`, `status`, `state`, `city`, `address`, `longitude` (degrees), `latitude` (degrees), `location_precision`, `approximate_location`, `operational_mw` (MW), `planned_mw` (MW), `it_mw` (MW), `source_count`, `source_date`.
