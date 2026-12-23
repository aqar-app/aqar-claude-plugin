# Aqar for Claude

Search property listings and real estate projects on [Aqar](https://sa.aqar.fm), the Saudi real-estate
marketplace, from a conversation with Claude. Find apartments, villas, floors, land, offices, stores,
warehouses, rest houses and chalets for rent or sale in Saudi cities, find new development projects,
open the full details of a listing or project, and look up cities and districts. It works in Arabic
and English, and requires an Aqar account.

## What's included

- **Aqar connector**: a remote MCP server at `https://mcp.aqar.fm/mcp`, with sign-in through Aqar
  (OAuth). Its tools are:
  - `search_properties`: search listings by property type, city, part of a city, district, area around
    a point, price, size, rooms, building age, rental period, furnishing, tenant type and amenities.
  - `get_property_details`: full details of one listing, from its id.
  - `search_projects`: search real estate development projects by name, developer, location, type,
    status and price.
  - `get_project_details`: full details of one project, from its id.
  - `search_locations`: find cities, parts of a city and districts by name, with the ids the searches
    use.
  - `get_property_categories`: list the property categories, with the filters each one supports.
  - `check_connection`: confirm the connection to Aqar and list its permissions.
  - `send_feedback`: send the Aqar team a short note about something missing or not working. This is
    the only tool that isn't read-only.
- **aqar-search skill**: tells Claude how to turn a request into a search, look up the ids it needs,
  handle rental periods, and present results with links to sa.aqar.fm.

## Use it

After adding the plugin, connect the Aqar connector from the plugin's **Connectors** tab, sign in to
your Aqar account and allow the connection. In Claude Code, run `/mcp`, choose the Aqar server and
authenticate. Then ask, for example:

- شقة للإيجار في حي النرجس بالرياض
- Find a 3-bedroom apartment for rent in north Riyadh under 80,000 SAR a year
- Find off-plan projects in Riyadh
- Look up Al Malqa district in Riyadh
- Show the details of https://sa.aqar.fm/ad/6847107

In apps that support it, such as Claude on the web, listing searches show as cards with photos that
open the listing on sa.aqar.fm. Everything else, including projects and listing details, is text
with links to sa.aqar.fm. Daily rentals aren't included, and phone numbers aren't returned. To
contact an advertiser or developer, arrange a viewing or pay, follow the link to sa.aqar.fm.

You can disconnect Claude at any time from Aqar's
[connected apps page](https://sa.aqar.fm/api/oauth/apps).

## Data

The connector works through your Aqar account. You sign in on Aqar's own page, and Claude receives
an access token for the connector, not your phone number or one-time codes.

When Claude calls a tool, it sends the tool's inputs to `mcp.aqar.fm`, which Aqar operates: search
filters, city, district, project or developer names, coordinates if you ask for a search around a
point, listing or project ids, or the text of a feedback note.

Aqar records each tool call as a usage event linked to your Aqar account. The event holds:

- the connected app, the tool, the outcome, and the time and duration of the call
- the search filters and search text sent to the tool; the point of a search around a point is reduced
  to a grid of about 500 m
- the ids of the listings or projects opened or returned
- your request's IP address, country and Cloudflare request id

Links to Aqar in the results carry a random reference to that event, so opening one connects the
visit to the tool call.

A feedback note is stored as its own event, with its text and kind, whether you or Claude asked for
it, the related tool, the connected app, your Aqar account id, and your request's IP address, country
and Cloudflare request id. It is also shared with the Aqar team, with the app's name and your Aqar
account id. Phone numbers, links, email addresses and handles that Aqar detects in the text are
masked first; detection can miss some, so leave personal details out.

The plugin contains no code that runs on your machine.

See the [privacy notice](https://help.aqar.fm/en/articles/17446960-aqar-connector-for-claude-privacy-notice)
for why this data is processed, who receives it and how long it is kept.

## Support

[help.aqar.fm](https://help.aqar.fm/en/)
