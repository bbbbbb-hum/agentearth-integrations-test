# Install AgentEarth in Codex

Respond in the user's language.

Install the native AgentEarth plugin for Codex (`agentearth@agentearth`) from the official GitHub repository `https://github.com/bbbbbb-hum/agentearth-integrations-test`. It bundles 39 AgentEarth skills (1 general skill and 38 specialist skills) and 1 remote MCP connection to `https://agentearth.ai/mcp-server/r/Vfx8YH83` (configured in `codex/plugin/mcp.json`) using Codex's own OAuth flow.

## 1. Pre-flight check

Inspect the configured marketplace, plugin, and MCP servers first with `codex plugin marketplace list --json` and `codex plugin list --json`.

- If `agentearth@agentearth` is already installed and enabled from the GitHub remote marketplace (`https://github.com/bbbbbb-hum/agentearth-integrations-test`, ref `main`) with all 39 skills, skip installation and go straight to **Connect and sign in**.
- If an earlier copy was registered from a **local directory**, ask the user before switching it to the GitHub remote marketplace so future updates work automatically. Keep existing OAuth authorizations intact.
- Never downgrade a newer version. Stop and explain if the plugin source differs, the existing plugin was disabled, local edits are present, or another server conflicts.
- Follow normal approval prompts throughout. Never remove an existing connection or disable another plugin. Do not submit authentication forms on the user's behalf.

## 2. Install from the remote GitHub marketplace

Check `codex plugin add --help`. If the command is missing, use a compatible CLI bundled with Codex Desktop and keep using that same executable throughout. Stop if no compatible CLI is available.

Add the remote GitHub marketplace tracking the `main` branch (use `--sparse` so Codex only fetches the Codex plugin files and avoids clone timeouts), then install the plugin:

```sh
codex plugin marketplace add https://github.com/bbbbbb-hum/agentearth-integrations-test --ref main --sparse .agents/plugins --sparse codex/plugin
codex plugin add agentearth@agentearth
codex plugin list --marketplace agentearth --json
```

Confirm that `agentearth@agentearth` is installed and enabled, that `codex/plugin/mcp.json` points to `https://agentearth.ai/mcp-server/r/Vfx8YH83`, and that 39 `skills/*/SKILL.md` files exist under the installed plugin path.

## 3. Connect and sign in

If the expected AgentEarth server is already authorized, skip ahead to verification.

Check `codex mcp list` and use the server name Codex reports for AgentEarth. For the default name, run:

```sh
codex mcp login agentearth
```

Ask the user to finish OAuth sign-in in their own browser. Only approve connections to `https://agentearth.ai/mcp-server/r/Vfx8YH83`. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat.

## 4. Auto-updates and upgrades

Because the marketplace tracks the `main` branch of `https://github.com/bbbbbb-hum/agentearth-integrations-test` (not a pinned tag or local folder), Codex automatically checks this Git marketplace for updates on startup.

- Remind the user that remote Git tracking is enabled and server-side tools at `https://agentearth.ai/mcp-server/r/Vfx8YH83` are always live.
- If they ever want to pull the latest plugin release immediately, run:

```sh
codex plugin marketplace upgrade agentearth
codex plugin add agentearth@agentearth
```

Open a new session after an upgrade so updated skills reload.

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
