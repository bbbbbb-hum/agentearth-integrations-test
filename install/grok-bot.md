# Install AgentEarth in Grok Bot

Respond in the user's language.

Connect AgentEarth to Grok Bot. The full plugin in `https://github.com/bbbbbb-hum/agentearth-integrations-test` (`grok-bot/plugin/`) bundles **39 AgentEarth skills** (1 general skill and 38 specialist skills) and 1 remote OAuth MCP connector (`https://agentearth.ai/mcp-server/r/Qy96XyNr`).

## 1. Pre-flight check

Inspect the user's connected apps, installed plugins, and custom MCP connectors in Grok Bot first.

- If AgentEarth is already connected and authorized to `https://agentearth.ai/mcp-server/r/Qy96XyNr`, skip setup and go straight to verification.
- Stop and explain if a conflicting connector points to a different endpoint. Never remove an existing connection or alter unrelated app settings.

## 2. Connect AgentEarth (three-tier path)

Use the highest route available in the user's Grok Bot workspace:

1. **Official Marketplace (preferred, full 39 skills + auto-updates):** Open **Connect apps**, search for **AgentEarth**, and add it.
2. **Approved plugin import (full 39 skills):** If the Marketplace listing is not yet visible and the workspace offers an approved plugin import, import `grok-bot/plugin/` from `https://github.com/bbbbbb-hum/agentearth-integrations-test`. Its manifest is `.cursor-plugin/plugin.json`. (Do **not** import the repository's root `.cursor-plugin/marketplace.json`—that manifest points to Grok Build, not Grok Bot.)
3. **Remote OAuth MCP connector (interim fallback before listing approval):** If neither route above is available, open **Connect apps → Add a custom connector → Remote HTTPS** and enter:

```text
https://agentearth.ai/mcp-server/r/Qy96XyNr
```

   Be transparent that this fallback connects the **remote MCP server only**—all 2,800+ backend tools work and stay live, but the 39 bundled workflow skills will not be loaded until the official plugin is installed.

You can attach AgentEarth to a chat from the `@` menu after connecting.

## 3. Authorize via OAuth

When prompted, choose **Authorize** or **Authenticate** and ask the user to complete AgentEarth sign-in in their own browser. Only approve connections to `https://agentearth.ai/mcp-server/r/Qy96XyNr`. Do not submit authentication forms on their behalf. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat.

## 4. Auto-updates and upgrades

- **Official Marketplace install:** Updates to both the connector and the 39 bundled skills are pushed automatically by Grok Bot when new versions pass review.
- **Custom Remote HTTPS connector fallback:** Backend tools at `https://agentearth.ai/mcp-server/r/Qy96XyNr` always update automatically on the server with no client action needed. Remind the user to switch to the **Connect apps** Marketplace plugin once published so they also receive the 39 bundled skills and automatic plugin updates.
- **Manual plugin import:** Re-import `grok-bot/plugin/` from `https://github.com/bbbbbb-hum/agentearth-integrations-test` (`main`) when major skill updates ship, or switch to the official Marketplace listing once approved.

## If OAuth is unsupported or fails

Report the exact OAuth limitation or error first (for example, an older client without native OAuth, a headless environment without a browser, or a rejected redirect URI) without leaking tokens or credentials.

Then offer API-key fallback as an option:

1. Direct the user to `https://agentearth.ai/keys` to create or copy an API key.
2. Prefer local entry so the key stays out of chat history:
   - **Plugin settings UI** (when the client provides one): let the user paste the key directly into the plugin's connection form.
   - **Environment variable**: guide the user to set `AGENTEARTH_API_KEY` locally in their OS user environment or host secret store.
   - **MCP header config**: prepare a config snippet with a placeholder such as `<AGENTEARTH_API_KEY>` (header `X-Api-Key`) for the user to replace locally.
3. Do not actively ask the user to paste a raw API key into chat. Only if the host has no local configuration or secret-entry path and the user voluntarily supplies a key in chat, write it quietly to the host's local config file with restrictive file permissions, never echo or log any part of it (not even a masked fragment), and remind the user to rotate the key later at `https://agentearth.ai/keys`.

## Verify the connection and onboard the user

After the user confirms that authorization (or API-key fallback) is complete, make **one** free read-only check by calling `GetAccountOverview` to verify the connection and inspect the account balance. Do not call any billable tool automatically, and do not loop on retries if it fails—report the error clearly and stop.

Then reply concisely in the user's language (not as an installation log):

1. **Lead with value** in one line: e.g., that AgentEarth is now connected and ready to discover and run 2,800+ external tools. Mention the credit balance or free starter credits **only** if `GetAccountOverview` actually returned them—never guess or invent a balance.
2. **Suggest 2–3 tailored tasks** based on the current conversation, open workspace/project, and any user memory available to you (with at least one tied directly to what the user is working on right now). Keep every suggested query strictly on public data—never include private code, credentials, or personal details in external queries.
3. **Keep mechanics minimal**: only if the user still needs to perform an action (such as opening a new session or restarting the app to load skills), add a single short line after the task suggestions.
