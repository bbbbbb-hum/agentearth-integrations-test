# Install AgentEarth in Grok Build

Respond in the user's language.

Install the native AgentEarth plugin for Grok Build (formerly Cursor) from the official GitHub repository `https://github.com/bbbbbb-hum/agentearth-integrations-test`. It bundles **39 AgentEarth skills** (1 general skill and 38 specialist skills) and 1 remote OAuth MCP connector (`https://agentearth.ai/mcp-server/r/D9RefJpG`).

## 1. Pre-flight check

Inspect existing plugins and AgentEarth MCP entries in **Customize** (and `~/.cursor/plugins/local/agentearth` if present).

- If AgentEarth is already installed and enabled (via local plugin install or Team / Remote Marketplace) with all 39 skills and matching MCP config, skip installation and go straight to **Connect and sign in**.
- Stop and explain if an existing directory has local modifications or conflicts with another AgentEarth server from a different source.
- Never overwrite unrelated files or remove existing authorizations. Follow normal approval prompts throughout.

## 2. Install the plugin

Choose the highest available path for the user's Grok Build plan and version:

1. **Local plugin install (recommended for individual users):** Use a permanent checkout directory (`~/.agentearth/integrations` on macOS/Linux, or `"$env:USERPROFILE\.agentearth\integrations"` on Windows PowerShell). Because other AgentEarth clients may share this directory, check whether it already exists before cloning:
   - **Directory does not exist:** run `git clone --depth 1 --branch main https://github.com/bbbbbb-hum/agentearth-integrations-test ~/.agentearth/integrations`.
   - **Directory already exists:** verify `git -C ~/.agentearth/integrations remote get-url origin` matches `https://github.com/bbbbbb-hum/agentearth-integrations-test` (with or without a trailing `.git`) and `git -C ~/.agentearth/integrations status --porcelain` is empty.
     - If the remote matches and the working tree is clean, reuse the checkout and run `git -C ~/.agentearth/integrations pull --ff-only` instead of cloning again.
     - If it is not a Git repository, points to a different remote, or has uncommitted local modifications, **stop and explain the conflict**—never delete or overwrite the existing directory.

   Then copy `grokbuild/plugin/` (including the hidden `.cursor-plugin/` directory) into `~/.cursor/plugins/local/agentearth` (Windows: `%USERPROFILE%\.cursor\plugins\local\agentearth`), and run `Developer: Reload Window` in Grok Build.

   *(Enterprise plans control local discovery with **Allow local plugin imports** under **Dashboard → Settings → Marketplace and plugins**. If disabled by an admin, ask them to enable it or use the Team Marketplace option below.)*

2. **Team / Remote Marketplace import (optional, when supported by your Grok Build plan/version):**
   - For team or enterprise workspaces, open **Dashboard → Plugins & MCPs → Team marketplaces → New marketplace → Import from a repository** and paste `https://github.com/bbbbbb-hum/agentearth-integrations-test` (or use the GitHub marketplace import UI / compatible `grok` or `cursor-agent` CLI if your version exposes one).
   - The repository's root `.cursor-plugin/marketplace.json` points to `grokbuild/plugin`. Then install **AgentEarth** from the added marketplace.

## 3. Connect and sign in

Open **Customize** in Grok Build and confirm the AgentEarth plugin (`agentearth`), its MCP server (`agentearth-plugin`), and all 39 skills appear. If authorization is pending, select the AgentEarth MCP server and complete OAuth sign-in in the user's browser.

Only approve connections to `https://agentearth.ai/mcp-server/r/D9RefJpG`. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat.

## 4. Auto-updates and upgrades

Be clear with the user about how updates work for each install path:

- **Local directory install (`~/.cursor/plugins/local/agentearth`):** Local copies do **not** auto-update. Verify the kept checkout `~/.agentearth/integrations` is clean and matches `https://github.com/bbbbbb-hum/agentearth-integrations-test`, run `git -C ~/.agentearth/integrations pull --ff-only`, re-copy `grokbuild/plugin/` (including `.cursor-plugin/`) into `~/.cursor/plugins/local/agentearth`, and run `Developer: Reload Window` to update skills.
- **Team / Remote Marketplace (when used):** Turn on auto-refresh / auto-update if your plan's UI provides that toggle; otherwise refresh manually from the marketplace management page (or run `grok plugin marketplace update agentearth` when using the `grok` CLI with `autoUpdate = true` in `~/.grok/config.toml`).
  - Note: Avoid relying solely on `/add-plugin <url>` without auto-refresh, as direct URL imports can pin to the commit SHA at install time.
- Server-side tools at `https://agentearth.ai/mcp-server/r/D9RefJpG` always stay up to date automatically.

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
