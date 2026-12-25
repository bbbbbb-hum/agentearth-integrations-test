# Install AgentEarth in OpenClaw

Respond in the user's language.

Install the native AgentEarth plugin for OpenClaw (`agentearth`). It bundles **50 AgentEarth skills** (1 general skill and 49 specialist skills) and 1 remote OAuth MCP server (`https://agentearth.ai/mcp-server/r/57aUcGbJ`).

## 1. Pre-flight check

Verify that the `openclaw` CLI is installed and inspect existing plugins and MCP servers with `openclaw plugins list`.

- If `agentearth` is already installed and enabled with 50 skills, check its install source and go straight to **Connect and sign in**.
- Stop and explain if a same-named MCP server or a plugin from another source already exists (a standalone MCP server entry takes precedence over the plugin's entry).
- Never delete or overwrite unrelated settings. Follow normal approval prompts and do not bypass security warnings or auto-accept permissions.
- If installation cannot run inside the active gateway session, clearly show the exact commands for the user to run in their local terminal.

## 2. Install from the official GitHub repository

Clone the official repository into a permanent directory owned by the user and link the plugin directory:

```sh
git clone --depth 1 --branch main https://github.com/bbbbbb-hum/agentearth-integrations-test ~/.agentearth/integrations
cd ~/.agentearth/integrations
openclaw plugins install -l ./openclaw/plugin
openclaw plugins list
openclaw skills list
```

On Windows PowerShell, use `"$env:USERPROFILE\.agentearth\integrations"` instead of `~/.agentearth/integrations`. Review `openclaw/plugin/openclaw.plugin.json`, `openclaw/plugin/index.js`, and the bundled skills before confirming the local-source warning. Keep the cloned directory in place because `-l` links to it locally. If a non-interactive terminal exits or hangs on the non-ClawHub local-source confirmation prompt, show the commands for the user to run and confirm in their own local terminal (do not add `--force` to bypass the prompt).

## 3. Connect and sign in

Ensure the OpenClaw Gateway is running. If the Gateway was already running during installation, run `openclaw plugins reload` (or restart the Gateway) so the newly linked plugin loads before signing in.

- In the OpenClaw console, open **Settings → Plugins → Installed**, confirm **AgentEarth** is enabled, open its details, and click **Sign in** to authorize in the browser.
- Or, with the Gateway running, run:

```sh
openclaw mcp login agentearth
```

Only approve connections to `https://agentearth.ai/mcp-server/r/57aUcGbJ`. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat. Note that chatting with AgentEarth requires a configured chat model in OpenClaw.

## 4. Auto-updates and upgrades

Be clear with the user about how OpenClaw tracks updates:

- **Server-side tools** at `https://agentearth.ai/mcp-server/r/57aUcGbJ` always stay up to date automatically.
- **Bundled skills (`-l ./openclaw/plugin`):** OpenClaw treats linked local Git paths as operator-managed and **skips them during `openclaw plugins update`**. To update bundled skills later, stop the Gateway, run `git pull --ff-only` in the kept checkout, and restart the Gateway.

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
