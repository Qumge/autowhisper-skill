# Changelog

## 0.8.0 — 2026-12-30
- Separate real creator bookings from incoming jobs. Check translated briefs, current terms, account ownership, private deliveries and net earnings.
- Follow the editable CMO plan for open-ended briefs. Clarify review, preview authorization, ad targets and quality recovery.
- Check both creator action lists against the hosted contract.

## 0.7.4
- Read creation policy and available templates from product context. Consult the live schema for field changes.

## 0.7.3 — 2026-11-17
- Align the embedded and readable direct-content contract with deployed list/get content, canonical operations/native adoption and numbered media-batch tools. Preserve stable retry IDs, exact revisions, native confirmation and preview bindings.
- Correct approval receipts: unfinished content starts/continues production; only finished publish actions enter SendAll. Report posting/ad outcomes separately.
- Clarify the $30/month Starter entry price, user-controlled credit-funded auto-run and whole-round pauses without a Pro gate.
- Extend offline guards to readable endpoint contracts, target branches, recovery guidance and executable curl examples. Contract compatibility is checked read-only; paid generation and publication are not exercised.

## 0.7.2 — 2026-11-02

- English and Simplified Chinese introductions, installation and authorization guidance, practical examples, and links to start with a product on AutoWhisper.
- Keep agent instructions grounded in actual capabilities and saved delivery states; remove unconditional automation/traffic promises. Preserve native confirmation, billing and retry contracts.
- 新增中英文介绍、安装授权和使用示例；清楚区分预览、制作与发布，保留原生确认和计费规则。

## 0.7.1 — 2026-10-05

- **Moved to the Qumge GitHub organization**: `Qumge/autowhisper-skill` (the old `xnjiang/…` URL redirects).
- **Claude Code plugin.** The repo is now also a Claude Code plugin marketplace: `.claude-plugin/plugin.json`,
  `.claude-plugin/marketplace.json` and `.mcp.json` (the remote MCP at `https://autowhisper.xyz/mcp`).
  `/plugin marketplace add Qumge/autowhisper-skill` then `/plugin install autowhisper@autowhisper` installs the skill
  and the MCP server together. `npx skills add` keeps working — `SKILL.md` stays at the root.
- `scripts/bump-version.sh` now keeps the version in sync across three files (adds `.claude-plugin/plugin.json`).

## 0.7.0
- **`receipt_text` is now the sentence to read out.** Documented on both the
  direct-action and confirm paths: when the server sends it, tell the owner that
  and not `message`. The server computes `receipt_text` from what actually
  happened (since 2026-09-13); `message` is written for the model. It does not
  replace checking `scheduled` — `scheduled: 0` means the piece went nowhere and
  must be stated plainly whatever language the receipt is in.
- **`GET /api/performance` documented.** Shipped server-side 2026-09-01 and
  absent from this reference until now, so an agent had no way to answer "did any
  of this work?" — only "what did we make?". Note `ad_spend_cents` is `null`, not
  `0`, when there is no active workspace: `null` cannot answer, `0` asserts.
- **`boost_post` added to the action list.** It shipped server-side 2026-08-28;
  this reference listed eight tools when there were nine.
- The action list now points at `direct_action_tools` in `GET /api/contract` as
  the live source. A copy drifts — that is how `boost_post` went missing for
  three weeks.

## 0.5.0
- **`actions[]` / `tool_calls[]` collision fixed server-side — docs updated to
  match.** 0.4.0 documented the jsonb key collision (tool-call log and button
  cards both serialising to the same `actions` column key, string key wins)
  as a known limitation. That collision is now fixed: the tool-call log moved
  to its own `tool_calls[]` field, and `actions[]` carries clickable cards
  only — `{"label","url","style"}`. `cards` is unchanged and remains the
  reliable place to read a lifted payload from. **Messages sent before this
  fix may still carry the old mixed shape**: some `actions[]` entries on
  those older rows are tool-log entries with no `label`/`url`/`style`, and
  those rows have no `tool_calls[]` at all — don't assume every `actions[]`
  entry is a card just because you're on this version of the docs.

## 0.4.0
- **`poll` and `confirm` are workspace-scoped — pass the same `workspace_id` you
  sent the message with, or they 404.** Documented the failure and added the
  `$WS` capture step; hardened it against `jq -r '.current_workspace.id'`
  silently printing the literal string `"null"` (which the server treats as a
  present, non-empty value and 404s on) instead of falling back correctly.
- **`actions[]` corrected to match reality, not the intended design.** The
  tool-call log and the button-style cards collide on the same jsonb column
  server-side (a symbol key vs. a string key) — the string key wins. A turn
  that produced button cards silently has no tool-call log in `actions[]`
  anymore. Docs now say so and point at `cards` (unaffected, separate keys)
  as the reliable place to read a lifted payload from. Server behavior itself
  is unchanged; this is a documentation correction, tracked as a known
  limitation for separate work.
- **Poll timing consistent everywhere.** Removed the leftover "a turn
  typically completes in seconds" line — the branch had already settled on a
  3-minute poll ceiling elsewhere (grounded ad advice measured over two
  minutes in production), and the old line contradicted it.
- **Documented `activation_guidance.ad_plan_cta`** — the one-click "get your
  ad plan" affordance the server sends once a platform is connected. Agents
  can now show it as a button and fire it as a normal chat turn.
- **Added a real pointer for the ads-MCP handover.** "Connect Meta's official
  Ads MCP" used to give the reader nothing to act on. Now links Meta's own
  first-party developer docs — deliberately not a third-party npm package,
  since this is also where an owner pastes an API token.

## 0.3.0
- **The CMO now only sees ONE workspace.** Server-side change on 2026-08-09:
  the chat is scoped to the workspace you pass — it can list, name and act on
  that workspace's products and nothing else. Naming a product that lives in
  another workspace gets "I don't see it in this workspace", not a
  cross-workspace action and not a silent substitution with a different product.
  Each workspace also has its **own conversation history**, so switching
  `workspace_id` switches which conversation you are in.
- **The read endpoints stopped spanning the account.** `/api/cmo/feed`,
  `/api/posts`, `/api/platforms` and `/api/products` used to return every active
  workspace when `workspace_id` was omitted; they now return the user's current
  workspace only. `scope` is always `"workspace"` — the `"account"` value is
  gone. Nothing breaks, but an agent that omitted the param and believed it was
  seeing everything now silently sees less, which is why this is a minor bump
  and not a patch.
- **Added the discovery route the narrower scope needs.** `/api/cmo/status` now
  carries a `workspaces` directory (every active workspace, its id, and a
  `current` flag). Call it first: it is how you learn which workspaces exist and
  which id to pass. `/api/products/summary` remains the one account-wide read.
- Corrected the reference doc, which described the old contract in six places —
  including a line claiming `/api/platforms` "can never disagree with
  `/api/cmo/status`'s counts". That was written to paper over a real
  inconsistency: platforms spanned every workspace while `status` reported a
  single `current_workspace`. Both are scoped the same way now, so the claim is
  finally true.

## 0.2.5
- Said what approving actually does. `approve_feed_item` **publishes** — it
  schedules the piece to every connected platform right then, and a video draft
  also starts rendering and is charged for at that moment (~80 credits a clip).
  The skill previously described it as "approve the good ones", which reads like
  a bookmark; an agent approving nine cards was spending nine renders without
  either side saying so.
- Told the agent to read `scheduled` in the response. `0` means it went nowhere,
  and connecting a platform afterwards does **not** send it retroactively — so
  reporting a bare "approved" leaves the user believing something is live that
  never left the building.

## 0.2.4
- Documented `regenerate_content` as the third thing to do with a pending feed
  card, alongside approve and reject — the same three the owner sees on the web.
  It rewrites a draft in place and takes `content_type` + `content_id`.
- Pointed at `available_actions[].args`, which the server now computes: neither
  the id nor the `SocialCopy` → `social_copy` conversion has to be derived by hand.
- `dismiss_feed_item` still works and is still documented, but is no longer one
  of the three offered choices.
- Fixed the version in `SKILL.md`, which had been stuck at 0.2.2 since 0.2.3
  bumped only `marketplace.json`. `scripts/bump-version.sh` now moves both.

## 0.2.3
- Added direct API guidance for posts, wallet, platforms, explicit delivery
  actions, and field-level content edits so agents can avoid an LLM turn for
  deterministic operations.

## 0.2.2
- Added the fast CMO Feed endpoint so agents can inspect pending review items
  without sending a CMO chat message.

## 0.2.1
- Added fast read-only API guidance for product counts, product lists, and CMO
  status so agents do not spend a CMO chat turn on simple facts.

## 0.2.0
- Positioning: sell **relief**, not output. The skill led with "batches of ad
  creatives" (a capability); nobody with a product wakes up wanting ad
  creatives — they wake up dreading the edit, the translation, and the daily
  post. Now matches the site's single source of truth: *you never have to make
  content again*.
- Named the two things that make that promise credible, neither of which the
  skill said before: the content **doesn't look like an ad**, and the CMO
  **has seen what your rivals are posting**.
- Dropped the hardcoded "30+ platforms" — the count drifts and contradicted
  the site ("every channel you've connected" is true and stays true).
- Declared `license: MIT` in the frontmatter (catalogs read it from there).

## 0.1.0
- Initial release: drive the AutoWhisper CMO from an agent — connect a
  product, generate content, approve, connect platforms, and publish via
  `/api/cmo/*` (message → poll → confirm).
