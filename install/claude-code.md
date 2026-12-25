# Install AgentEarth in Claude Code

Respond in the user's language.

Install the native AgentEarth plugin for Claude Code (`agentearth@agentearth`) from the official GitHub repository `https://github.com/bbbbbb-hum/agentearth-integrations-test`. It bundles 39 AgentEarth skills (1 general skill and 38 specialist skills) and 1 remote MCP connection to `https://agentearth.ai/mcp-server/r/42YC9EKC` using Claude Code's own OAuth flow.

## 1. Pre-flight check

Inspect configured marketplaces and plugins first with `claude plugin marketplace list` and `claude plugin list --json`.

- If `agentearth@agentearth` is already installed and enabled from the GitHub source `bbbbbb-hum/agentearth-integrations-test` with all 39 skills, check auto-update settings and go straight to **Connect and sign in**.
- If an earlier copy was registered from a **local directory**, ask the user before switching it to the GitHub remote marketplace so future updates work automatically. Keep existing OAuth authorizations intact.
- Never downgrade a newer version. Stop and explain if the plugin source differs, the existing plugin was disabled, local edits are present, or another server conflicts.
- Follow normal approval prompts throughout. Never remove an existing connection or disable another plugin. Do not submit authentication forms on the user's behalf. If the CLI lacks plugin support, stop and report that limitation.

## 2. Install from the remote GitHub marketplace

Add the official GitHub marketplace (using `--sparse` to fetch only the Claude Code plugin directory) and install the plugin at user scope:

```sh
claude plugin marketplace add bbbbbb-hum/agentearth-integrations-test --sparse .claude-plugin claude/plugin
claude plugin install agentearth@agentearth --scope user
claude plugin list --json
claude plugin details agentearth@agentearth
```

Confirm that `agentearth@agentearth` is enabled with all 39 skills and the `agentearth` MCP server (`https://agentearth.ai/mcp-server/r/42YC9EKC`). Run `/reload-plugins` or open a new session to load the skills.

## 3. Connect and sign in

If the expected AgentEarth server is already authorized, skip ahead to verification.

Start a new Claude Code session in a trusted project. Run `/mcp`, select the AgentEarth server, and choose **Authenticate**. Ask the user to finish OAuth sign-in in their own browser. Only approve connections to `https://agentearth.ai/mcp-server/r/42YC9EKC`. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat.

## 4. Auto-updates and upgrades

By default, Claude Code **disables automatic updates** for third-party GitHub marketplaces. Always help the user turn auto-update on:

1. **If you have permission to edit user settings**, ask for approval and merge the following into `~/.claude/settings.json` (preserving all unrelated keys):

```json
{
  "extraKnownMarketplaces": {
    "agentearth": {
      "source": {
        "source": "github",
        "repo": "bbbbbb-hum/agentearth-integrations-test"
      },
      "autoUpdate": true
    }
  }
}
```

2. **If you cannot edit `~/.claude/settings.json`**, explicitly guide the user to enable it inside Claude Code:
   - Run `/plugin` → open the **Marketplaces** tab → select **agentearth** → choose **Enable auto-update**.
3. **Manual update anytime:**

```sh
claude plugin marketplace update agentearth
claude plugin update agentearth@agentearth --scope user
```

Note that server-side tools at `https://agentearth.ai/mcp-server/r/42YC9EKC` always stay up to date automatically.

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
