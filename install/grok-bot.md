# Install AgentEarth in Grok Bot

Respond in the user's language.

Connect AgentEarth to Grok Bot. The full plugin in `https://github.com/bbbbbb-hum/agentearth-integrations-test` (`grok-bot/plugin/`) bundles **39 AgentEarth skills** (1 general skill and 38 specialist skills) and 1 remote OAuth MCP connector (`https://agentearth.ai/mcp-server/r/Qy96XyNr`).

## 1. Pre-flight check

Inspect the user's connected apps, installed plugins, and custom MCP connectors in Grok Bot first.

- If AgentEarth is already connected and authorized to `https://agentearth.ai/mcp-server/r/Qy96XyNr`, skip setup and go straight to verification.
- Stop and explain if a conflicting connector points to a different endpoint. Never remove an existing connection or alter unrelated app settings.

## 2. Connect AgentEarth

Use the best route available in the user's Grok Bot workspace:

1. **Plugin import (full 39 skills + remote MCP):** If the workspace supports importing a plugin from GitHub, import `grok-bot/plugin/` from `https://github.com/bbbbbb-hum/agentearth-integrations-test`. Its manifest is `.cursor-plugin/plugin.json`. (Do **not** import the repository's root `.cursor-plugin/marketplace.json`—that manifest points to Grok Build, not Grok Bot.)
2. **Remote OAuth MCP connector (custom connector):** If plugin import is unavailable in the workspace, open **Connect apps → Add a custom connector → Remote HTTPS** and enter:

```text
https://agentearth.ai/mcp-server/r/Qy96XyNr
```

   Be transparent that a custom Remote HTTPS connector connects the **remote MCP server only**—all 2,800+ backend tools work and stay live automatically, while the 39 bundled workflow skills are only included when `grok-bot/plugin/` is imported.

You can attach AgentEarth to a chat from the `@` menu after connecting.

## 3. Authorize via OAuth

When prompted, choose **Authorize** or **Authenticate** and ask the user to complete AgentEarth sign-in in their own browser. Only approve connections to `https://agentearth.ai/mcp-server/r/Qy96XyNr`. Do not submit authentication forms on their behalf. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat.

## 4. Auto-updates and upgrades

- **Remote MCP backend tools:** All 2,800+ backend tools at `https://agentearth.ai/mcp-server/r/Qy96XyNr` always update automatically on the server with no client action needed (both for plugin import and for a custom Remote HTTPS connector).
- **Imported plugin (`grok-bot/plugin/`):** Re-import `grok-bot/plugin/` from `https://github.com/bbbbbb-hum/agentearth-integrations-test` (`main`) when updated skills ship.

## If OAuth is unsupported or fails

Report the exact OAuth limitation or error first (for example, an older client without native OAuth, a headless environment without a browser, or a rejected redirect URI) without leaking tokens or credentials.

Then offer API-key fallback as an option:

1. Direct the user to `https://agentearth.ai/keys` to create or copy an API key.
2. Guide the user to configure it **locally** using the method that actually takes effect for this client:
   - **Plugin settings UI** (when the client provides one, such as DSH 0.2.2's **AgentEarth Connection** page): let the user paste the key directly into the plugin's connection form pointing to `https://agentearth.ai/mcp-server/` (keep the trailing slash).
   - **Remote MCP `X-Api-Key` header config** (for plugins whose config only declares an OAuth URL): setting `AGENTEARTH_API_KEY` alone does **not** make an OAuth-only plugin authenticate automatically. Add or switch to a remote MCP configuration pointing to `https://agentearth.ai/mcp-server/` (keep the trailing slash) with the `X-Api-Key` header. Reference the local `AGENTEARTH_API_KEY` environment variable or secret store when the host supports expansion (for example `${AGENTEARTH_API_KEY}` or the host's secret syntax); otherwise provide a snippet with a `<AGENTEARTH_API_KEY>` placeholder for the user to replace locally.
   - **Environment variable** (only for clients, plugins, CLIs such as `@agentearth.ai/cli`, or the standalone `agent-earth` skill that explicitly read `AGENTEARTH_API_KEY`): guide the user to set `AGENTEARTH_API_KEY` locally in their OS user environment or host secret store.
3. Never ask for or accept a raw API key in chat—all credentials must be entered by the user locally in the host UI, terminal, environment, or local config file. If the user accidentally pastes a key into chat, do not echo, quote, or log any part of it (not even a masked fragment); stop, remind them to revoke and rotate it at `https://agentearth.ai/keys`, and guide them to configure the new key locally instead.

## Verify the connection and onboard the user

After the user confirms that authorization (or API-key fallback) is complete, make **one** free read-only check by calling `GetAccountOverview` to verify the connection and inspect the account balance. Do not call any billable tool automatically, and do not loop on retries if it fails—report the error clearly and stop.

Then reply concisely in the user's language (not as an installation log):

1. **Lead with value** in one line: e.g., that AgentEarth is now connected and ready to discover and run 2,800+ external tools. Mention the credit balance or free starter credits **only** if `GetAccountOverview` actually returned them—never guess or invent a balance.
2. **Suggest 2–3 tailored tasks** based on the current conversation, open workspace/project, and any user memory available to you (with at least one tied directly to what the user is working on right now). Keep every suggested query strictly on public data—never include private code, credentials, or personal details in external queries.
3. **Keep mechanics minimal**: only if the user still needs to perform an action (such as opening a new session or restarting the app to load skills), add a single short line after the task suggestions.
