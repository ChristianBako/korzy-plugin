# Connect to Korzy

The plugin connects the assistant to Korzy's MCP server at `https://api.korzy.co/mcp`. It runs no local code.

1. Install the plugin, or add the server URL as a connector, in the client's plugin or connector settings. Installation steps for each client are at https://korzy.co/docs/mcp/#connect.
2. The first time a Korzy tool runs, the client opens Korzy's sign-in in the browser. Sign in with your Korzy account, or create one there, and approve access; the client keeps its own token. No API key is needed.
3. If Korzy answers `402` with `subscription_required`, the account's free credits are used up or the request needs a plan the account doesn't have: tell the user so and give https://korzy.co/docs/authentication/#active-plan.
4. To verify, ask the assistant to call `list_layers`. It is free, and a working connection returns every layer with its relations, defaults and credits.

If the tools are missing or sign-in fails, reconnect Korzy in the client's plugin or connector settings. Signing in to the Korzy website doesn't connect the assistant; the client needs its own sign-in. The first request after a quiet period can take a little longer.

## API keys

For automation, or a client without browser sign-in, create a key with the `mcp:read` scope (and `api:read` for the REST API at `https://api.korzy.co/v1`) on your Korzy account page, as https://korzy.co/docs/authentication/#api-keys describes, and send it as a bearer token (https://korzy.co/docs/mcp/#connect). Keep keys in a secret manager, never in a prompt or a committed file, and don't combine a key with sign-in.
