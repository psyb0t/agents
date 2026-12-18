# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v1.19.0 (2026-12-18)

- Add linksosmol to the Codex and Claude Code marketplaces for managing short links and redirects.

## v1.18.0 (2026-12-14)

- Add `mql5com-skills` to both marketplaces for writing MetaTrader Workshop strategies, signals, levels and scanner buckets.

## v1.17.1 (2026-12-09)

- The README no longer has an "Adding your own" section: this is my own catalog and it does not take entries from others.

## v1.17.0 (2026-12-07)

- Added market-range-forecaster to the Claude Code and Codex marketplaces, under Finance. It forecasts how far a market moves in the next hour, 4 hours and day from 15-minute bars: a likely range and a 90% limit, from a CLI-only Docker image.

## v1.16.0 (2026-12-07)

- Added assctl to the Claude Code and Codex marketplaces, under Media, for creating, validating, editing and theming ASS subtitles.
- Added modembox to the Claude Code and Codex marketplaces, under Communication, for USB cellular modem control: SMS, calls, audio and AT commands.

## v1.15.0 (2026-11-22)

- Added KeePassBox to the Claude Code and Codex marketplaces for managing KeePass vaults, entries, and TOTP.

## v1.14.0 (2026-11-19)

- Added auto-linux-desk to the Claude Code and Codex marketplaces, under Development, for self-hosted Linux desktop automation over HTTP and MCP.
- Added shared contributor guidance with relative Claude compatibility links.

## v1.13.2 (2026-11-18)

- mailbox's Claude Code marketplace entry now lists its license as AGPL-3.0-only, matching the project's relicense in 0.9.0.

## v1.13.1 (2026-11-18)

- stealthy-auto-browse's Claude Code marketplace entry now lists its license as AGPL-3.0-only, matching the project's relicense in 3.8.0.

## v1.13.0 (2026-11-09)

- Added dikciz-launcher to the Claude Code and Codex marketplaces, under Hardware. It is a programmable Android launcher and owner-controlled MCP device server.
- Added reverse-engineer-anything to the Claude Code and Codex marketplaces, under Development. It reverse engineers Android APKs and other software without source code in a locked-down Docker container, as a Streamable HTTP MCP server or CLI.
- Synced the go-exa and mailbox descriptions with each project's plugin manifest. go-exa now lists agent runs and Websets, and mailbox describes scoped IMAP/SMTP access with drafts and replies.

## v1.12.0 (2026-11-09)

- Added go-workflows to the Claude Code and Codex marketplaces, under Development. It builds durable Go workflows with shared storage, workers, activities, retries, signals and timers.
- rankrat's description now says it speaks MCP over Streamable HTTP at `/mcp`. Its stdio transport was removed in rankrat v0.21.0.

## v1.11.0 (2026-10-19)

- Added monero to the Claude Code and Codex marketplaces, under Finance in Codex. It runs your own Monero node with programmatic wallets over REST and MCP: sync state, blocks and transactions, balances and addresses, and transfers, with a read-only switch.

## v1.10.2 (2026-10-17)

- rankrat moved from the Data category to a new SEO category in Codex and in the README.

## v1.10.1 (2026-10-17)

- Synced 29 plugin descriptions with each project's own plugin manifest, so the marketplace no longer lags behind the projects. Among them, rankrat is now described as writable by default with a read-only switch, which matches how it behaves, and decidealot now lists CLM and hosted Jev decisions.

## v1.10.0 (2026-10-17)

- Added marlinfw-tools to the Claude Code and Codex marketplaces, in a new Hardware category. It inspects and carefully controls a USB-connected Marlin 3D printer from a locked-down Docker container.

## v1.9.0 (2026-10-17)

- Added go-dydx-indexer, a Go client for the dYdX v4 Indexer API, to the Claude Code and Codex marketplaces under API Clients. It is licensed under AGPL-3.0, unlike the other clients, because the specification it is generated from is.

## v1.8.0 (2026-10-17)

- Added 26 Go API clients to the Claude Code and Codex marketplaces under API Clients: go-bfl, go-browser-use, go-btse, go-bunnynet, go-calcom, go-coolify, go-deribit, go-intercom, go-klavis, go-label-studio, go-latitude-llm, go-lovable, go-mem0, go-morphik, go-opik, go-polar, go-postgrid, go-roark, go-skyvern, go-solana-tracker, go-surge, go-twelvedata, go-unstructured, go-vectara, go-zeroentropy and go-zulip.

## v1.7.0 (2026-10-16)

- Added 26 Go API clients to the Claude Code and Codex marketplaces under a new API Clients category: go-cerebras, go-contextual-ai, go-elevenlabs, go-etoro, go-exa, go-fireworks, go-hubspot, go-ibkr, go-jina, go-julep, go-kalshi, go-llama-api, go-mistral, go-perplexity, go-render-api, go-revolut-business, go-runway, go-supabase-management, go-tinker, go-togetherai, go-trading212, go-valtown, go-vercel, go-weave, go-writer-ai and go-xai.
- Added mql-compiler to both marketplaces. It compiles MQL4 and MQL5 sources to .ex4/.ex5 on Linux with MetaEditor under Wine in Docker.
- Added peen to both marketplaces. It is a durable coding-agent backend with Docker workspaces, WebSocket work submission and SQLite-backed sessions.
- Plugin descriptions no longer use em dashes.

## v1.6.0 (2026-10-15)

- Added gen-asyncapi to the Claude Code and Codex marketplaces. It generates Go or TypeScript types, validation and a WebSocket client from AsyncAPI 3 specs.
- Added go-asyncapi to both marketplaces. It loads AsyncAPI 3 documents in Go with `$ref`s followed and traits merged.

## v1.5.0 (2026-09-24)

- Added Decidealot to the Claude Code and Codex marketplaces. It runs local Laya and Von typed decisions through REST and MCP.
- Added Vibecheck to both marketplaces. It runs typed classification, scoring, and policy decisions through REST and MCP.

## v1.4.0 — 2026-08-14

Adds `pr0xteus` and `gitrakz` to the catalog after each source repository gained
a Claude Code/Codex documentation skill.

- **[`pr0xteus`](https://github.com/psyb0t/pr0xteus)** — private
  WireGuard-backed SOCKS5 tunnel pools for trusted services that need a
  configured country exit without exposing an open proxy.
- **[`gitrakz`](https://github.com/psyb0t/gitrakz)** — self-hosted GitHub
  activity tracker: syncs a user's gh activity into local SQLite, renders a
  filterable timeline and derived work sessions, and runs deterministic
  programmatic templates that export to CSV/PDF/JSON.
- Both are listed in both catalogs and the README, and each ships a
  documentation skill only — neither exposes an MCP endpoint, so an OpenClaw
  bridge would be fake plumbing.

## v1.3.0 — 2026-08-03

Adds `rankrat` to the catalog.

- **[`rankrat`](https://github.com/psyb0t/rankrat)** — self-hosted MCP server
  over Google Search Console, Bing Webmaster Tools, GA4 and PageSpeed Insights.
  Search analytics, indexing and crawl diagnostics, ranking and opportunity
  reports. Read-only by default and scoped to the properties configured on the
  server, so an agent cannot widen its own account scope.
- Listed in both catalogs and in the README table in the same change, under
  **Data** for Codex and `seo-analytics` for Claude Code.
- Skill only, no MCP-bridge plugin: rankrat's default mode already speaks MCP
  over stdio, so a client spawns the image directly and a stdio-to-HTTP bridge
  would add a hop for nothing.

## v1.2.3 — 2026-08-01

Infrastructure only. No catalog entry, README line, or plugin manifest changed.

- The repository is now mirrored to GitLab and Codeberg on every branch and tag
  push, and archived to the Wayback Machine and Software Heritage on pushes to
  the default branch, on tags, and once a month. Both live in one
  `mirror-and-archive.yml` beside the pipeline. Gitee is wired but off: without
  a mobile number bound to the account it silently creates the repo private
  instead of refusing.
- Issues opened on the Codeberg and GitLab mirrors are pulled back into GitHub
  every six hours. The scheduled run jitters up to ten minutes so an account's
  crons do not hit both mirrors at once; a manual run does not wait.
- `.telemetry/` is excluded from the Docker build context.

## v1.2.2 — 2026-07-30

- The `loop` entry described a mechanism the plugin no longer uses. It was
  listed as running on Goal mode plus a session-owned background timer; as of
  loop v0.3.0 it holds one turn open and waits on the `clock.sleep` tool
  between iterations. Updated in both the catalog and the README listing.

## v1.2.1 — 2026-07-29

- The category links under Plugins in the table of contents were crammed onto
  one line separated by dots, the only inline item in an otherwise vertical
  list. They are nested list items now, like everything else.

## v1.2.0 — 2026-07-29

- Replaced the plugin table with sections grouped by category — Development,
  Infrastructure, Media, Finance, Communication, Data — each entry a single
  line linking straight to its repository.
- **Fixed a misleading Install column.** The table gave
  `claude plugin install <name>@psyb0t` for all but one row, which read as
  though those plugins were Claude Code only. Every plugin except `loop` works
  in both clients; `loop` is Codex-only because it is a Codex CLI plugin and
  there is nothing for Claude Code to install. The install commands are now
  stated once, in Install, with that exception called out, instead of being
  repeated 25 times with one word changed.
- Repository links are generated from each entry's `source.url`, so they cannot
  drift from the marketplace file.

## v1.1.2 — 2026-07-29

- Corrected the v1.1.1 entry, which named two README sections that do not exist.
  It was written against an earlier draft and cited "Adding an entry" and "How a
  skill gets invoked"; the sections that shipped are "Adding your own" and
  "Calling them".

## v1.1.1 — 2026-07-29

- Rewrote the README. It opened by explaining that entries are metadata-only
  plugins rooted at each repository's `.agents/` directory — internal plumbing
  nobody installing a plugin needs to know — and got three paragraphs in without
  saying what the catalog actually gives you. It now leads with the range:
  trading terminals, audio and video pipelines, RF on a Raspberry Pi, mail, a
  Telegram account, object storage, stealth browsing, coding agents in
  containers.
- All source-layout detail moved under "Adding your own", where it belongs, and
  a "Calling them" section covers the `$<plugin>:<skill>` form and the plain
  `$<skill>` form Codex uses inside a tool's own repository.
- Fixed a claim that survived v1.1.0: "How it is wired" still said every entry
  used a `git-subdir` source, which stopped being true when `loop` landed with a
  `url` source.

## v1.1.0 — 2026-07-29

- Added `loop` to the Codex marketplace — a Codex CLI plugin that repeats
  instructions at a fixed interval in the active TUI session, using Goal mode
  plus a session-owned background timer.
- `loop` is the first entry using `source: "url"` rather than `git-subdir`. Its
  plugin lives at the repository root instead of under `.agents/`, and
  `git-subdir` cannot express that: it requires a `path`, and Codex rejects
  root-equivalent values such as `"."` or `"./"`, silently skipping the plugin
  so `codex plugin add` reports it as not found. Omitting `path` on a `url`
  source makes the whole repository the plugin.
- `loop` is Codex-only — it ships no Claude manifest, so it is absent from
  `.claude-plugin/marketplace.json` and its README row gives
  `codex plugin add loop@psyb0t` instead of the `claude plugin install` form
  used by every other entry.
- Corrected the README intro, which claimed every entry is rooted at its
  repository's `.agents/` directory. That stopped being true with `loop`.
- Added `.github/workflows/pipeline.yml` rendering the version and license
  badges on tag pushes, and the badge block at the top of the README.

## v1.0.2 — 2026-07-27

- Added the Codex install command to the README. The Install section listed
  `claude plugin install <plugin>@psyb0t` but nothing equivalent for Codex, so a
  Codex user was told to register the marketplace and left with no way to install
  from it. The command is `codex plugin add <plugin>@psyb0t` — the verb is `add`,
  and `codex plugin install` does not exist.
- Noted that registering a marketplace installs nothing by itself, and that an
  installed plugin's skill is invoked in Codex as `$<plugin>:<skill>` while a
  skill discovered from a repository's own `.agents/skills/` invokes as
  `$<skill>`.

## v1.0.1 — 2026-07-27

- Renamed the `docker-mailbox` entry to `mailbox` in both marketplace files and the
  README index, so it installs as `mailbox@psyb0t`. It was the only plugin named after
  its repository rather than the tool, and the new name matches the MCP-bridge plugin
  shipped at `docker-mailbox/.agents/plugins/mailbox`. Published in
  [docker-mailbox v0.4.8](https://github.com/psyb0t/docker-mailbox/releases/tag/v0.4.8);
  the ClawHub skill is unaffected and remains `@psyb0t/docker-mailbox`.

## v1.0.0 — 2026-07-27

First release — the marketplace catalog for every psyb0t agent skill and plugin.

- Added `.claude-plugin/marketplace.json` (Claude Code) and
  `.agents/plugins/marketplace.json` (Codex), each listing the same 24 plugins.
  Both are metadata only; no entry ships hooks, executables, or MCP servers.
- Every entry resolves through a `git-subdir` source pointing at the `.agents/`
  directory of the tool's own repository, so a plugin is always whatever that
  repository last released and nothing is duplicated here.
- Added a README index: the shared `marketplace add` commands, a table of all 24
  plugins with their install line and source repo, and the reason a single
  catalog exists — a marketplace registers under its `name`, so a second one
  claiming a registered name replaces the first in Claude Code and is rejected
  outright by Codex.
