# Changelog

## [Unreleased]

Not yet published, not yet wired into any consumer. This is the initial extraction pass.

### Added

- **`css/tokens.css`** — neutral palette (bg/bg-elev/bg-elev-2, line/line-strong, text/text-muted/text-faint),
  a two-step radius scale, motion easing, and font stacks, consolidated from a 2026-07 audit of
  `mercs2-tools`, `mercs2-lua-web-ide`, `mercs2-webmap`, `gfxforge-web`, and `mercs2-skinner`'s
  independently-written `:root` blocks. Accent color deliberately left per-site — see the file header
  and README for why.
- **`js/bridge-client.js`** — the lua-bridge WebSocket client, consolidated from three byte-identical
  copies found in `mercs2-lua-web-ide`, `mercs2-webmap`, and `mercs2-lua-web-ide-ai`, all three already
  ahead of `mercs2-lua-essentials/tools/ess-bridge.js`'s own reference copy (a table-aware result
  serializer that had been flagged in-code as an "upstream candidate" but never actually landed there).
  The one real per-tool difference found (the reconnect backoff cap, tuned lower in the IDE for a snappier
  block-hint) is now a constructor option (`maxReconnectDelay`) instead of a reason to fork the file.
