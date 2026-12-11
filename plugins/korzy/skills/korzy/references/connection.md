# Connect to Korzy

The plugin connects the assistant to Korzy's MCP server. It runs no local code.

1. Connect Korzy in your client's plugin or connector settings.
2. The first time a Korzy tool runs, the client opens Korzy's sign-in in the browser. Sign in with your Korzy account, or create one there, and approve access. No API key is needed.
3. If Korzy answers `402` with `subscription_required`, the account's free credits are used up or the request needs a plan the account doesn't have: tell the user so and share the documentation link returned in the error.
4. To verify, ask the assistant to call `list_layers`. It is free, and a working connection returns every layer with its relations, defaults and credits.

If the tools are missing or sign-in fails, reconnect Korzy in the client's plugin or connector settings. Signing in to Korzy in a browser separately doesn't connect the assistant; the client needs its own sign-in. The first request after a quiet period can take a little longer.
