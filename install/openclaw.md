# Install AgentEarth in OpenClaw

Respond in the user's language.

Install the native AgentEarth plugin for OpenClaw (`agentearth`). It bundles **39 AgentEarth skills** (1 general skill and 38 specialist skills) and 1 remote OAuth MCP server (`https://agentearth.ai/mcp-server/r/57aUcGbJ`).

## 1. Pre-flight check

Verify that the `openclaw` CLI is installed and inspect existing plugins and MCP servers with `openclaw plugins list`.

- If `agentearth` is already installed and enabled with 39 skills, check its install source and go straight to **Connect and sign in**.
- Stop and explain if a same-named MCP server or a plugin from another source already exists (a standalone MCP server entry takes precedence over the plugin's entry).
- Never delete or overwrite unrelated settings. Follow normal approval prompts and do not bypass security warnings or auto-accept permissions.
- If installation cannot run inside the active gateway session, clearly show the exact commands for the user to run in their local terminal.

## 2. Install from the official GitHub repository

Use a permanent checkout directory owned by the user (`~/.agentearth/integrations` on macOS/Linux, or `"$env:USERPROFILE\.agentearth\integrations"` on Windows PowerShell). Because other AgentEarth clients may share this directory, check whether it already exists before cloning:

- **Directory does not exist:** run `git clone --depth 1 --branch main https://github.com/bbbbbb-hum/agentearth-integrations-test ~/.agentearth/integrations`.
- **Directory already exists:** verify `git -C ~/.agentearth/integrations remote get-url origin` matches `https://github.com/bbbbbb-hum/agentearth-integrations-test` (with or without a trailing `.git`) and `git -C ~/.agentearth/integrations status --porcelain` is empty.
  - If the remote matches and the working tree is clean, reuse the checkout and run `git -C ~/.agentearth/integrations pull --ff-only` instead of cloning again.
  - If it is not a Git repository, points to a different remote, or has uncommitted local modifications, **stop and explain the conflict**—never delete or overwrite the existing directory.

Then link the plugin directory from the checkout:

```sh
# 1. If ~/.agentearth/integrations does not exist:
git clone --depth 1 --branch main https://github.com/bbbbbb-hum/agentearth-integrations-test ~/.agentearth/integrations

# 2. If it already exists, first verify remote origin matches https://github.com/bbbbbb-hum/agentearth-integrations-test
#    and `git -C ~/.agentearth/integrations status --porcelain` is empty, then:
git -C ~/.agentearth/integrations pull --ff-only

# 3. Link and verify:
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
