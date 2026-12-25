# Install AgentEarth in Antigravity

Respond in the user's language.

Install the native AgentEarth plugin for Antigravity (`agentearth`) bundling 50 AgentEarth skills (1 general skill and 49 specialist skills) and 1 remote OAuth MCP server (`https://agentearth.ai/mcp-server/r/PGK9X7i2`).

## 1. Pre-flight check

First check whether AgentEarth is already available in the official **Antigravity Agent Marketplace** (the Marketplace listing receives automatic platform updates). If available there, prefer installing it directly from the Marketplace card.

Otherwise, confirm the Antigravity CLI (`agy`) is installed and inspect existing plugins with `agy plugin list`:

- If `agentearth` is already enabled with 50 skills and 1 MCP server (`https://agentearth.ai/mcp-server/r/PGK9X7i2`), skip installation and go straight to **Connect and sign in**.
- For an upgrade from an earlier version, first confirm the user approves upgrading and that the installed plugin is unmodified.
- Never downgrade a newer version, overwrite customized files, or install a duplicate if a conflicting plugin or server exists. Follow normal approval prompts throughout.

## 2. Install from the official GitHub repository (pre-Marketplace path)

Clone the official repository into a new permanent directory owned by the user (for example, `~/.agentearth/integrations` or `%USERPROFILE%\.agentearth\integrations`). Keep this checkout so future updates only require `git pull`.

```sh
git clone --depth 1 --branch main https://github.com/bbbbbb-hum/agentearth-integrations-test ~/.agentearth/integrations
cd ~/.agentearth/integrations
agy plugin validate --strict ./antigravity/plugin
agy plugin install ./antigravity/plugin
agy plugin list
```

On Windows PowerShell, use `"$env:USERPROFILE\.agentearth\integrations"` instead of `~/.agentearth/integrations`. Review `antigravity/plugin/plugin.json`, the bundled skills, and `antigravity/plugin/mcp_config.json` (`serverUrl` must be `https://agentearth.ai/mcp-server/r/PGK9X7i2`) before installing.

Stop on validation or install failure. On Windows, if replacing an older version reports access denied, ask the user to close Antigravity and retry. Confirm `agentearth` is enabled with 50 skills and 1 MCP server.

## 3. Connect and sign in

If the expected AgentEarth server is already authorized, skip ahead to verification.

- In Antigravity CLI, ask the user to enter `/plugin`, expand `agentearth` under **Installed**, and select **Sign in**.
- In the Antigravity app, open **Plugins → Installed** and select **Authenticate** on the AgentEarth server.

Ask the user to finish OAuth sign-in in their own browser. Do not submit authentication forms on their behalf. Only approve connections to `https://agentearth.ai/mcp-server/r/PGK9X7i2`. If the provider rejects the redirect URI, stop and report the error without sensitive details before offering fallback.

## 4. Auto-updates and upgrades

Be transparent with the user about update behavior:

- While **server-side tools** at `https://agentearth.ai/mcp-server/r/PGK9X7i2` always stay up to date automatically, **local directory installs in Antigravity (`agy plugin install ./dir`) do not currently support automatic updates** (there is no third-party `marketplace add` or `plugin update` command in `agy`).
- **To update bundled skills manually later**, run inside the kept checkout:

```sh
git pull --ff-only
agy plugin install ./antigravity/plugin
```

- Once AgentEarth is published to the official Antigravity Agent Marketplace, switching to the Marketplace listing enables automatic platform updates.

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
