# Korzy plugin

Parcel research for Claude Code, Codex and Hermes. Give it a US street address or coordinates and ask what is there and what is nearby: the parcel and its record, jurisdictions and zoning, flood zones and other environmental layers, water and sewer service, power plants, transmission, grid capacity, rail and other logistics, and data center projects. Look up to 25 places at once and add owner names only when you ask who owns a parcel. The plugin runs no local code: it connects your agent to Korzy's MCP server at `https://api.korzy.co/mcp`, and you sign in with your Korzy account the first time it connects.

Signing in creates a Korzy account if you don't have one; see [korzy.co/docs/authentication](https://korzy.co/docs/authentication/#active-plan).

## Install

Claude Code:

```sh
claude plugin marketplace add ChristianBako/korzy-plugin
claude plugin install korzy-research@korzy
```

Codex: install Korzy from the Plugins Directory in the ChatGPT desktop app, or clone this repository and run:

```sh
codex plugin marketplace add ./korzy-plugin
codex plugin add korzy-research@korzy
```

Hermes and other clients: see the [installation steps for each client](https://korzy.co/docs/mcp/#connect). The plugin itself is in [`plugins/korzy`](plugins/korzy).

Documentation: [korzy.co/docs/mcp](https://korzy.co/docs/mcp/). Support: [korzy.co/contact](https://korzy.co/contact/?topic=Plugin+support). [Privacy](https://korzy.co/privacy/) and [terms](https://korzy.co/terms/).

Released under the MIT License. Korzy data and the API are provided under the [Korzy Terms of Service](https://korzy.co/terms/).
