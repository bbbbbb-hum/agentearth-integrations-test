# Install AgentEarth in Grok Build

Respond in the user's language.

Install the native AgentEarth plugin for Grok Build (formerly Cursor) from the official GitHub repository `https://github.com/bbbbbb-hum/agentearth-integrations-test`. It bundles **39 AgentEarth skills** (1 general skill and 38 specialist skills) and 1 remote OAuth MCP connector (`https://agentearth.ai/mcp-server/r/D9RefJpG`).

## 1. Pre-flight check

Inspect existing plugins and AgentEarth MCP entries in **Customize** (and `~/.cursor/plugins/local/agentearth` if present).

- If AgentEarth is already installed and enabled from the official marketplace or GitHub marketplace with all 39 skills and matching MCP config, skip installation and go straight to **Connect and sign in**.
- Stop and explain if an existing directory has local modifications or conflicts with another AgentEarth server from a different source.
- Never overwrite unrelated files or remove existing authorizations. Follow normal approval prompts throughout.

## 2. Install from the official remote marketplace (recommended)

Choose the highest available remote path so updates are tracked automatically:

1. **Official Marketplace (when listed):** Search for **AgentEarth** in **Customize / Marketplace** and install it directly.
2. **GitHub Remote Marketplace (recommended before listing approval):** Guide the user to open **Settings → Customize / Plugins → Browse Marketplace → Add Marketplace → Import from GitHub** and enter:

```text
https://github.com/bbbbbb-hum/agentearth-integrations-test
```

   The repository's root `.cursor-plugin/marketplace.json` points to `grokbuild/plugin`. Then install **AgentEarth** from the added marketplace.

   *(If the user's environment provides a compatible `grok` or `cursor-agent` CLI with marketplace support, you may register `bbbbbb-hum/agentearth-integrations-test` tracking `main` instead of a manual UI import.)*

3. **Fallback only if remote marketplace import is unavailable:** Clone `https://github.com/bbbbbb-hum/agentearth-integrations-test` (`git clone --depth 1 --branch main https://github.com/bbbbbb-hum/agentearth-integrations-test ~/.agentearth/integrations`) and copy `grokbuild/plugin/` (including the hidden `.cursor-plugin/` directory) into `~/.cursor/plugins/local/agentearth` (Windows: `%USERPROFILE%\.cursor\plugins\local\agentearth`). Reload Grok Build (`Developer: Reload Window`).

## 3. Connect and sign in

Open **Customize** in Grok Build and confirm the AgentEarth plugin (`agentearth`), its MCP server (`agentearth-plugin`), and all 39 skills appear. If authorization is pending, select the AgentEarth MCP server and complete OAuth sign-in in the user's browser.

Only approve connections to `https://agentearth.ai/mcp-server/r/D9RefJpG`. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat.

## 4. Auto-updates and upgrades

Always guide the user to enable automatic updates whenever the remote marketplace path is used:

- **GitHub Remote Marketplace (GUI):** Open **Settings → Customize / Plugins → Marketplaces → agentearth** and turn on **Enable Auto Refresh** if shown so Grok Build checks for new releases automatically. If that toggle is not available in the current version or personal import, refresh manually from **Marketplaces → agentearth** when updating.
  - Note: Avoid relying solely on `/add-plugin <url>` in chat without enabling Auto Refresh, as direct URL imports can pin to the commit SHA at install time.
- **If configured via `grok` CLI (`~/.grok/config.toml`):** If you have permission and user approval, set `autoUpdate = true` for the `agentearth` marketplace entry; otherwise tell the user to add/toggle it manually. To refresh immediately, run `grok plugin marketplace update agentearth`.
- **If installed via local directory fallback (`~/.cursor/plugins/local/agentearth`):** Local copies do **not** auto-update. Run `git pull --ff-only` in the checkout, re-copy `grokbuild/plugin/`, and run `Developer: Reload Window` to update skills.
- Server-side tools at `https://agentearth.ai/mcp-server/r/D9RefJpG` always stay up to date automatically.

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
