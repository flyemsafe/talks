# Agentic SRE Walkthrough

A Claude Code session demonstration: seven words diagnosed an infrastructure incident end-to-end. Self-driven walkthrough — open `index.html`, hit play on the terminal replays, read at your own pace.

## What it covers

1. **The demo** — a homelab NVR fails, the operator types seven words, Claude Code investigates and ships a fix in the same session
2. **What makes it work** — three layers of context (project docs, persistent memory across tools, encoded methodology via skills) and how each compounds
3. **The open question** — what would it take to do this with local models on your own infrastructure, no Claude Code as the harness

## Read it online

<https://flyemsafe.github.io/talks/agentic-sre-walkthrough/>

## Run it locally

```
git clone https://github.com/flyemsafe/talks.git
cd talks/agentic-sre-walkthrough
xdg-open index.html   # or `open` on macOS
```

## Navigation

| Key | Action |
|---|---|
| → / Space | Next slide |
| ← | Previous slide |
| Home / End | First / last slide |
| `+` / `−` | Increase / decrease font size |
| `0` | Reset font size |

The three embedded terminal replays have their own play/pause/scrub/speed controls.

## Built with

- Pure HTML + CSS + vanilla JS — no framework, no build step
- [asciinema-player](https://github.com/asciinema/asciinema-player) for terminal replays
- [JetBrains Mono](https://www.jetbrains.com/mono/) + [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) via Google Fonts CDN
