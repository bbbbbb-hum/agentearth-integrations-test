# Install AgentEarth in OpenClaw

Respond in the user's language.

Install the native AgentEarth plugin for OpenClaw (`agentearth`). It bundles **39 AgentEarth skills** (1 general skill and 38 specialist skills) and 1 remote OAuth MCP server (`https://agentearth.ai/mcp-server/r/57aUcGbJ`).

## 1. Pre-flight check

Verify that the `openclaw` CLI is installed and inspect existing plugins and MCP servers with `openclaw plugins list`.

- If `agentearth` is already installed and enabled with 39 skills, check its install source and go straight to **Connect and sign in**.
- Stop and explain if a same-named MCP server or a plugin from another source already exists (a standalone MCP server entry takes precedence over the plugin's entry).
- Never delete or overwrite unrelated settings. Follow normal approval prompts and do not bypass security warnings or auto-accept permissions. If asked to trust a non-ClawHub source or approve capabilities, wait for the user's explicit approval for that prompt. If it expires or goes unanswered, stop and report what still needs approval. The original install request does not authorize you to confirm it yourself.
- On desktop, check the active Gateway's own plugin list, using its built-in plugin manager when available. Companion may run under a different user. Never assume the user's terminal sees the same Gateway or files.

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

On Windows PowerShell, use `"$env:USERPROFILE\.agentearth\integrations"` instead of `~/.agentearth/integrations`. Review `openclaw/plugin/openclaw.plugin.json`, `openclaw/plugin/index.js`, and the bundled skills before confirming the local-source warning. Keep the cloned directory in place because `-l` links to it locally.

If installation fails, read the actual error and check the active Gateway's plugin list again. Report what it shows. If you cannot check, say the installation is unverified. Never recommend confirming success before the plugin is listed.

- A generic error such as `Tool failed` does not establish that confirmation is required. Do not guess the cause or give the user an isolated Gateway path to run on their computer. Suggest a native install option only if it is available on that Gateway for this source.
- If the installer explicitly asks for local-source confirmation and the user's terminal targets the same Gateway and checkout, show how to review and confirm there. Never bypass the warning with `--force` or tell the user to accept it blindly.

## 3. Connect and sign in

Ensure the OpenClaw Gateway is running. If the Gateway was already running during installation, run `openclaw plugins reload` (or restart the Gateway) so the newly linked plugin loads before signing in.

### Companion Desktop and Control UI

Use the dashboard even if you have shell access. Never run `openclaw mcp login` here or promise a popup or a chat button. Give the next action and the **Connected** check in one reply. Do not ask the user to confirm completion first.

- Check that **AgentEarth** is enabled. If its **Accounts** section shows **Connected**, skip sign-in. If authorization is pending, finish it in the browser.
- Otherwise, use the native **Sign in** button if visible. If none is visible, give a clickable **AgentEarth** link by appending `/settings/plugins/agentearth` to the current dashboard's known base URL, keeping any path prefix. Never guess the address or port. If the base URL is unknown, open **Customize → Plugins → Installed** or **Settings → Plugins → Installed**, then **AgentEarth**.
- For a new sign-in, click **Sign in** once, complete authorization in the browser, then return to **AgentEarth → Accounts** and look for **Connected**.

### CLI only

Only use this command in a CLI session without a dashboard. The Gateway must be running. Skip it if already connected or awaiting authorization.

```sh
openclaw mcp login agentearth
```

### Confirm the connection in either mode

Only approve connections to `https://agentearth.ai/mcp-server/r/57aUcGbJ`. Keep login details and the OAuth callback in the browser—do not paste credentials or callback URLs into chat. Note that chatting with AgentEarth requires a configured chat model in OpenClaw.

**Connected** confirms sign-in. Never stop the Gateway or run offline diagnostics such as `mcp doctor --probe` to verify the connection. If signed in but the tools have not loaded, say that this chat has not verified the connection yet. Let the user try a normal request. Suggest a new chat only if the tools are still missing. Do not ask the user to send a separate reply or request a balance check.

## 4. Auto-updates and upgrades

Be clear with the user about how OpenClaw tracks updates:

- **Server-side tools** at `https://agentearth.ai/mcp-server/r/57aUcGbJ` always stay up to date automatically.
- **Bundled skills (`-l ./openclaw/plugin`):** OpenClaw treats linked local Git paths as operator-managed and **skips them during `openclaw plugins update`**. To update bundled skills later, stop the Gateway, run `git pull --ff-only` in the kept checkout, and restart the Gateway.

## If OAuth is unsupported or fails

Offer an API key only if native OAuth is confirmed unsupported or has failed. Adding a standalone API-key MCP is a separate fallback and does not verify the native plugin’s OAuth connection.

Report the exact OAuth limitation or error first (for example, an older client without native OAuth, a headless environment without a browser, or a rejected redirect URI) without leaking tokens or credentials.

Then offer API-key fallback as an option:

1. Direct the user to `https://agentearth.ai/keys` to create or copy an API key.
2. Guide the user to configure it **locally** using the method that actually takes effect for this client:
   - **Plugin settings UI** (when the client provides one, such as DSH 0.2.2's **AgentEarth Connection** page): let the user paste the key directly into the plugin's connection form pointing to `https://agentearth.ai/mcp-server/` (keep the trailing slash).
   - **Remote MCP `X-Api-Key` header config** (for plugins whose config only declares an OAuth URL): setting `AGENTEARTH_API_KEY` alone does **not** make an OAuth-only plugin authenticate automatically. Add or switch to a remote MCP configuration pointing to `https://agentearth.ai/mcp-server/` (keep the trailing slash) with the `X-Api-Key` header. Reference the local `AGENTEARTH_API_KEY` environment variable or secret store when the host supports expansion (for example `${AGENTEARTH_API_KEY}` or the host's secret syntax); otherwise provide a snippet with a `<AGENTEARTH_API_KEY>` placeholder for the user to replace locally.
   - **Environment variable** (only for clients, plugins, CLIs such as `@agentearth.ai/cli`, or the standalone `agent-earth` skill that explicitly read `AGENTEARTH_API_KEY`): guide the user to set `AGENTEARTH_API_KEY` locally in their OS user environment or host secret store.
3. Never ask for or accept a raw API key in chat—all credentials must be entered by the user locally in the host UI, terminal, environment, or local config file. If the user accidentally pastes a key into chat, do not echo, quote, or log any part of it (not even a masked fragment); stop, remind them to revoke and rotate it at `https://agentearth.ai/keys`, and guide them to configure the new key locally instead.

## Verify the connection and onboard the user

Check this AgentEarth plugin or connection before asking the user to sign in again.

- **Tool available.** Call its own `GetAccountOverview` once (free, read-only), respecting normal approval. Reuse a successful check from this setup. On success, skip sign-in. If authentication is required, show only the relevant sign-in step, then verify once after login. For other errors, explain what failed and stop. Never loop or run a billable tool automatically.
- **Action still needed.** If the user needs to reload, finish browser sign-in or approve a tool call, say what is done and give only the next action. Wait before claiming success.
- **Installed and signed in, but the tool has not loaded.** Say that verification is still pending in this chat. Offer the three examples from part 3 below so the user can try one. Suggest a new chat only if the tool is still unavailable after that. Never start an internal `app-server`, export schemas, write custom JSON-RPC scripts or read local logs or databases to force a check.

After a successful check, reply in the user's language with a **compact product card (about one screen)**. Skip version numbers, skill counts, internal tool lists, unrelated connector warnings and update commands.

Include these 3 concise parts:

1. **One-line positioning (plus real balance if available):**
   Explain in plain language what AgentEarth is and what problem it solves—one account connects **2,800+ live data sources and AI model tools**, so there is no need to sign up for or configure separate API keys; just call what you need on demand. Include the credit balance or free starter credits **only** if `GetAccountOverview` actually returned them—never guess or invent a balance (omit it if unavailable).

2. **3–4 line capability snapshot (tailored by language):**
   - **For Chinese users** (lead with standout China-ecosystem capabilities):
     - **国内电商与直播带货**：拼多多/淘宝/天猫/京东/1688 搜货比价与近 180 天历史价、抖音直播带货榜与直播间销量复盘
     - **社媒热点与内容洞察**：小红书爆款笔记、抖音热榜与评论、公众号文章、B 站/微博/知乎
     - **AI 生图、视频与声音**：Midjourney、Nano Banana、FLUX、可灵、Veo、即梦 Seedance、ElevenLabs 等一站直调
     - **商业工商与金融研究**：企查查/天眼查工商与招投标、A 股/港美股行情与财报、学术论文与专利
   - **For English users** (lead with global & cross-border capabilities):
     - **Global & Cross-Border E-Commerce**: TikTok Shop/Kalodata rankings & livestream sales, Amazon product/review research, 1688 factory sourcing, Meta/TikTok ad creatives
     - **Social & Web Intelligence**: YouTube, TikTok, X, Reddit, Instagram, live web/news search, clean URL extraction
     - **AI Media Studio**: Midjourney, Nano Banana, FLUX, Kling, Veo, Seedance, ElevenLabs for image, video, voice & 3D
     - **Finance, Code & Research**: global stocks/ETFs, SEC filings, CoinGecko crypto data, GitHub, academic papers & patents

3. **3 copy-ready example prompts (all starting with 「用 ae …」 / “Use ae to …”):**
   - **First example — prioritize the user's own context:** Look at the current conversation, open workspace/project, and any available user memory. If AgentEarth can directly help with what the user is working on right now, craft the first example specifically for that task (strictly on public data/capabilities—never put private code, credentials, or personal data in external queries). If there is no clear context, pick a third example from the featured pool below.
   - **Remaining 2 examples (or all 3 if no context) — pick from the featured pool (concrete and distinctive, never generic):**
     - **Chinese featured pool** (include standout capabilities such as Pinduoduo price comparison / price history and Douyin livestream commerce data):
       - `用 ae 查一下拼多多、淘宝和京东上“降噪蓝牙耳机”的热门款价格和近 180 天历史价格走势。`
       - `用 ae 查一下近期抖音护肤品类的热门带货直播间，整理几场代表场次的销量、销售额和主推商品。`
       - `用 ae 在 1688 找三家便携咖啡机源头工厂，对比起订量、批发价和发往广东的参考运费。`
       - `用 ae 查一下小红书最近一周露营装备的高赞笔记，总结大家最常推荐的单品和避坑点。`
       - `用 ae 生成一张极简风新品宣传海报（雨夜咖啡馆主题，适合做公众号封面）。`
     - **English featured pool:**
       - `Use ae to check TikTok Shop's top-selling home gadgets over the past 30 days with sales trends and links.`
       - `Use ae to review recent TikTok Shop or Douyin livestream commerce rankings and highlight top-selling SKUs.`
       - `Use ae to find three verified 1688 suppliers for magnetic phone stands and compare MOQs and wholesale prices.`
       - `Use ae to generate a studio-lit product hero image for a minimalist ceramic pour-over coffee dripper.`
   - Only after successful verification, end with a short reminder that the user can call tools directly in this conversation using **「用 ae …」** (English: **“Use ae to …”**), with no need to remember specific tool names.
