# Install AgentEarth in DeepSeek Harness

Respond in the user's language.

Install the native remote npm bundle `@agentearth.ai/dsh-plugin` in the current DeepSeek Harness profile only. It bundles **50 AgentEarth skills** (1 general skill and 49 specialist skills) and 1 remote MCP connection (OAuth endpoint: `https://agentearth.ai/mcp-server/r/mIzbuXDk`; API-key endpoint: `https://agentearth.ai/mcp-server/`). Use the built-in `plugin_manager` tool when available; no Git checkout or shell command is required.

## 1. Pre-flight check

Call `plugin_manager` with `{"action":"list_bundles"}` and follow `nextOffset` until you find `@agentearth.ai/dsh-plugin` or exhaust the list.

- If it is already installed and enabled, skip installation and go straight to **Connect and sign in**.
- If it is installed but disabled, request normal approval to enable it with `{"action":"set_bundle","target":"@agentearth.ai/dsh-plugin","enabled":true}`.
- Preserve unrelated plugins and settings. Do not target another profile.

## 2. Install the remote npm bundle

If absent, call `plugin_manager` with:

```json
{"action":"install_bundle","target":"@agentearth.ai/dsh-plugin"}
```

Respect host confirmation prompts. Stop on denial, incompatibility, unexpected package, or blocked builds—do not grant exemptions, approve scripts automatically, or alter permissions.

If `application` indicates the change is applied, continue. Otherwise follow `nextStep` and ask the user to restart the same app or profile only if required. Recheck `list_bundles` for the enabled package and `list_plugins` for `agentearth` (confirming both the general `agentearth` skill and the specialist skills are visible). Report any error instead of claiming success.

If `plugin_manager` is unavailable, guide the user through **Plugins → Add plugin → Install a third-party plugin**, enter `@agentearth.ai/dsh-plugin` in the package field, confirm, and recheck the installed plugin list.

## 3. Connect and sign in

Ask the user to open **Plugins → AgentEarth**. The page adapts to the installed DeepSeek Harness version:

- **DSH 0.2.3+ (Native OAuth, recommended)**: click **Connect AgentEarth** and finish OAuth sign-in in the browser (`https://agentearth.ai/mcp-server/r/mIzbuXDk`). No API key is needed.
- **DSH 0.2.2 (stable/desktop without native OAuth)**: do not stop as a failure. Guide the user to open `https://agentearth.ai/keys`, create an API key, paste it directly into **AgentEarth Connection** on the plugin page (`https://agentearth.ai/mcp-server/`), and click **Save & Connect**.

If the connection is already authorized, leave the account unchanged.

## 4. Auto-updates and upgrades

Because `@agentearth.ai/dsh-plugin` is distributed from the **npm registry** (not a static local zip):

- Server-side tools at `https://agentearth.ai/mcp-server/r/mIzbuXDk` (and `https://agentearth.ai/mcp-server/`) always stay up to date automatically.
- Guide the user to check **Plugins → AgentEarth** (or DeepSeek Harness's plugin manager) for newer npm releases and enable auto-update if the installed DSH version provides that toggle. If auto-update is unavailable in the host UI, they can upgrade the bundle manually via `plugin_manager` or the Plugins UI (or `dsh plugin --profile <current-profile> add @agentearth.ai/dsh-plugin@latest`).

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
