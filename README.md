# mercs2-tools-shared

Local-only, not yet published. The consolidated design tokens and bridge client for the mercs2.tools
ecosystem, extracted from a 2026-07 audit of what five independently-built tools (mercs2-tools,
mercs2-lua-web-ide, mercs2-webmap, gfxforge-web, mercs2-skinner) had each quietly reinvented on their own.

This repo holds **source to vendor, not a runtime dependency.** Nearly every tool in this ecosystem is
built to also run as a single, offline, double-clickable HTML file (and some browsers are flaky about
WebSocket from a page loaded off a remote origin at all) — so nothing here is ever meant to be loaded via
a live `<link>`/`<script src>` to this repo. A consuming tool's own build step copies a pinned version of
these files in and bakes them into its output, the same way `mercs2-lua-essentials`'s release workflow
already `curl`s another repo's release artifact into its own zip.

**Status: extracted and consolidated, not yet wired into any consumer.** Migrating the five existing tools
to actually pull from here is separate follow-up work — this pass was audit + consolidation only.

## What's here

- **`css/tokens.css`** — the neutral palette (background/panel/border/text hierarchy), a two-step radius
  scale, the motion easing curve, and the font stacks. See the file's own header for what's deliberately
  *not* included (accent color — see below).
- **`js/bridge-client.js`** — the WebSocket client that talks to lua-bridge. Consolidated from THREE
  byte-identical copies of `mercs2-lua-essentials/tools/ess-bridge.js` — in `mercs2-lua-web-ide`,
  `mercs2-webmap`, and `mercs2-lua-web-ide-ai` (a further-along, in-development successor to the live IDE,
  checked specifically because it was expected to be the most likely to have moved this forward — it
  hadn't; identical logic, confirming the other two aren't stale by comparison). All three had already
  diverged *ahead* of the Ess repo's own "reference" copy (a table-aware result serializer neither that
  copy nor the wiki's spec had yet, flagged in-code as an "upstream candidate" that never actually got
  upstreamed). This is now the version to vendor going forward, with the one deliberate per-tool difference
  (the reconnect backoff cap) turned into a constructor option instead of something you fork the file to
  change.

  **Recommended consumption shape**, taken from how `mercs2-lua-web-ide-ai` already does it (the cleanest
  of the three): don't call `EssBridge` directly from UI code. Wrap it in a small per-app adapter — that
  fork's `10_bridge.js` is 21 lines: it owns the one `EssBridge` instance, re-emits `connect`/`status`/`log`
  as events on the app's own internal bus, and exposes just `connect()/disconnect()/run()/connected()`
  to the rest of the app. That's the seam a future version of this repo should probably formalize (a tiny
  `wrapEssBridge(bus)` helper), rather than every consumer hand-rolling its own adapter too.

## Why accent color isn't unified

Every tool's accent hue reads as its own identity: mercs2.tools is amber/orange, the Lua Web IDE is cyan,
Live Map is lime, GFXForge is amber, Skinner is blue. That looks like a real (if never explicitly designed)
signal that each subdomain is its own place, not a bug to fix. `tokens.css` standardizes the neutrals every
tool already treats the same way and leaves `--accent`/`--accent-soft`/`--accent-line` for each site to set
locally.

## Which tools actually need the bridge client

Two of the five live/public tools actually connect to a running game over WebSocket: **the Lua Web IDE**
and **Live Map**. GFXForge, Skinner, and the WAD Simulator don't (confirmed by grepping each repo for
`WebSocket` — zero hits outside those two). Don't add this dependency to the other three without a real
reason; it isn't cargo-culted duplication there, it's genuinely not needed.

A third copy exists in **`mercs2-lua-web-ide-ai`** — not yet public (deploys to a plain `github.io` URL,
no `ide.mercs2.tools`-style custom domain), a much larger in-development successor to the live IDE with
its own numbered `src/app/00_..99_*.js` module structure (echoing Ess's own `src/NN_name.lua` convention)
plus an LLM coding-assistant layer on top. Worth knowing about for whenever this repo's consumer list
grows, and its `10_bridge.js` wrapper is where the "recommended consumption shape" note above comes from.

## Token mapping (for migrating an existing tool)

None of the five tools' current variable names match this file byte-for-byte — this is the target scheme,
not a drop-in replacement for any one of them. Renaming is incremental, not all-at-once.

| Shared token | mercs2-tools | lua-web-ide | webmap | gfxforge-web | mercs2-skinner |
|---|---|---|---|---|---|
| `--bg` | `--bg` | `--bg` | `--bg` | `--bg` | `--bg` |
| `--bg-elev` | `--bg-elev` | `--panel` | `--panel` | `--panel` | `--panel` |
| `--bg-elev-2` | `--bg-elev-2` | *(none)* | `--panel-2` | `--panel-2` | `--panel2` |
| `--line` | `--line` | `--edge` | `--line` | `--border` | `--line` |
| `--line-strong` | `--line-strong` | `--edge2` | *(none)* | *(none)* | *(none)* |
| `--text` | `--text` | `--ink` | `--ink` | `--text` | `--fg` |
| `--text-muted` | `--text-muted` | `--dim` | `--muted` | `--text-dim` | `--dim` |
| `--text-faint` | `--text-faint` | *(none)* | *(none)* | `--text-faint` | `--faint` |
| `--radius` / `--radius-sm` | `--radius` / `--radius-sm` | hardcoded 4–8px, no token | hardcoded 4–8px, no token | hardcoded 3–6px, no token | not checked |

Two notes this table can't show:

- **`mercs2-lua-web-ide` has a third surface level (`--bar`, its toolbar)** that doesn't fold cleanly into
  a 3-step bg/bg-elev/bg-elev-2 scale — don't force it; that tool may genuinely need a 4th step, or `--bar`
  may just stay a local one-off.
- **`gfxforge-web` and `mercs2-skinner` each already have their own status-color triad**
  (`--green`/`--red`/`--amber` and `--ok`/`--warn`/`--bad` respectively) that look like the same semantic
  pattern (success/warning/error) reinvented twice. Worth a follow-up audit once a third tool needs the
  same thing, to see if the actual color values agree closely enough to share — not done yet, so nothing
  here assumes it.

## Versioning

Same convention as the rest of this ecosystem: bump the version noted at the top of whichever file
changed, add a `CHANGELOG.md` entry. No build/release automation yet since this repo isn't published —
add that (mirroring Ess's tag-triggered release workflow) when it's time to actually wire consumers up to
pull pinned versions instead of copy-pasting.
