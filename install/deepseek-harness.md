# Install AgentEarth in DeepSeek Harness

Respond in the user's language.

Install the native remote npm bundle `@agentearth.ai/dsh-plugin` in the current DeepSeek Harness profile only. It bundles **50 AgentEarth skills** (1 general skill and 49 specialist skills) and 1 remote MCP connection (OAuth endpoint: `https://agentearth.ai/mcp-server/r/mIzbuXDk`; API-key endpoint: `https://agentearth.ai/mcp-server/`). Use the built-in `plugin_manager` tool when available; no Git checkout or shell command is required.

## 1. Pre-flight check

Call `plugin_manager` with `{"action":"list_bundles"}`. Follow `nextOffset` only until you find `@agentearth.ai/dsh-plugin` or reach the end. Reduce `limit` only if a page is truncated. Use the manager and the session's tools. Do not search source code, package files, logs or credential stores.

- If it is already installed and enabled, skip installation and go straight to **Connect and sign in**.
- If it is installed but disabled, request normal approval to enable it with `{"action":"set_bundle","target":"@agentearth.ai/dsh-plugin","enabled":true}`.
- Preserve unrelated plugins and settings. Do not target another profile.

## 2. Install the remote npm bundle

If absent, call `plugin_manager` with:

```json
{"action":"install_bundle","target":"@agentearth.ai/dsh-plugin"}
```

Respect host confirmation prompts. Stop on denial, incompatibility, unexpected package, or blocked builds—do not grant exemptions, approve scripts automatically, or alter permissions.

When the manager reports `applied` and the bundle is enabled, go straight to the connection check. Do not enumerate installed plugins or skills. If the change is pending, follow `nextStep` and restart only if required. Report any error instead of claiming success.

If `plugin_manager` is unavailable, guide the user through **Plugins → Add plugin → Install a third-party plugin**, enter `@agentearth.ai/dsh-plugin` in the package field, confirm, and recheck the installed plugin list.

## 3. Connect and sign in

If the plugin's `GetAccountOverview` is already visible, verify once as described below. On success, skip login.

Only if sign-in is required, open **Plugins → AgentEarth** (also shown as **AE互联·全网工具，一站搞定**). If the account shows **已连接** (Connected), leave **重新授权** and **退出登录** untouched. Verify directly if the tool is available. Otherwise, for a disconnected account, show just the step for the installed version.

- **DSH 0.2.3+ (Native OAuth, recommended)**: click **Connect AgentEarth** and finish OAuth sign-in in the browser (`https://agentearth.ai/mcp-server/r/mIzbuXDk`). No API key is needed.
- **DSH 0.2.2 (stable/desktop without native OAuth)**: do not stop as a failure. Guide the user to open `https://agentearth.ai/keys`, create an API key, paste it directly into **AgentEarth Connection** on the plugin page (`https://agentearth.ai/mcp-server/`), and click **Save & Connect**.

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

## 4. Optional updates after verification

Server-side tools update automatically. If asked about the bundle, check **Plugins** for an auto-update toggle or an npm release of `@agentearth.ai/dsh-plugin`. Use the plugin manager for approved upgrades.
