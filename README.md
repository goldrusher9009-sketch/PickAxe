<h1 align="center">⛏️ Pickaxe</h1>

<p align="center"><b>Open-source MCP server that shows your AI how any software works (websites, web apps, desktop and phone apps, games, programs, files and APIs), then helps it rebuild your own version.</b><br>
Reverse engineering, website cloning, software analysis and clean-room rebuilds for Claude, ChatGPT, Grok, Cursor, Codex, Gemini CLI and more. One-click install, no code.</p>

<p align="center">
<a href="https://pickaxe.run">Website</a> ·
<a href="#connect-your-ai-in-30-seconds">Connect your AI</a> ·
<a href="#install-one-command-no-code">Install</a> ·
<a href="#contact">Contact</a>
</p>

<p align="center">
<img alt="License: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-3a3a3a?style=flat-square">
<img alt="Status: early alpha" src="https://img.shields.io/badge/status-early%20alpha-d69e2e?style=flat-square">
<img alt="Built with Rust" src="https://img.shields.io/badge/built%20with-Rust-b7410e?style=flat-square">
<img alt="MCP server" src="https://img.shields.io/badge/MCP-server-5b6ee1?style=flat-square">
</p>

> **Keywords:** MCP server, Model Context Protocol, Claude connector, ChatGPT connector, Grok connector, Cursor plugin, Codex, Gemini CLI, reverse engineering, website analyzer, website cloner, app teardown, API discovery, game file inspection, software analysis, clean-room rebuild, AI agent tools, evidence-based analysis, Rust, open source.

<p align="center"><img alt="Pickaxe demo: an AI studies a website and returns evidence" src="docs/launch/pickaxe-demo.gif" width="720"></p>

## Try it in 30 seconds

1. Add `https://pickaxe.run/mcp` as a custom connector in Claude, ChatGPT or Grok (steps below).
2. Ask: *"Use Pickaxe to study https://example.com and tell me how it's built."*
3. Or paste any public URL into the [live report page](https://pickaxe.run/report) and read the evidence in your browser.

If it helps, a star on GitHub helps other builders find it.

## See it work

You say: *"Use Pickaxe to study this booking site and build me my own version."*

```text
You      Copy the booking site I found and make it mine.
Pickaxe  Studying the site...
  ✓ 12 pages mapped
  ✓ 9 server calls understood
  ✓ your copy written: index, pricing, signup, dashboard
  ✓ 11 of 12 screens match the original
  !  1 screen needs your eye. Open it?
```

Every answer cites the evidence behind it, and anything the tools are unsure about is flagged, not guessed.

## Connect your AI in 30 seconds

**Fastest: the hosted demo server.** Nothing to install. Safe by design: it cannot read or write files and runs no programs.

Server URL: `https://pickaxe.run/mcp` (no sign-in)

| Your AI | Steps |
|---|---|
| **Claude** (web, desktop, mobile) | Settings → Connectors → **Add custom connector** → paste the URL → Add |
| **ChatGPT** | Settings → Plugins → **Add → Add custom MCP server** → paste the URL, set authentication to *No authentication* → Create |
| **Grok** | Settings → **Connect Apps** → *Add a custom connector* → paste the URL → Add MCP |
| **Perplexity** (Mac app) | Settings → Connectors → **Add custom** → paste the URL |
| **Hermes, Muse Code, Cursor, Codex, Gemini CLI, Claude Code** | Run the installer below. It finds them and connects them for you |

The Muse chat app cannot reach MCP servers yet. Use Muse Code.

The hosted demo is read-only. It can study any public web page (how it's built, without running it) and shows how an investigation works, but it can't open files or programs. To study apps, games, files and APIs, use the installer below (one command).

## Install (one command, no code)

**macOS / Linux**
```sh
curl -fsSL https://raw.githubusercontent.com/goldrusher9009-sketch/pickaxe/main/install/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://raw.githubusercontent.com/goldrusher9009-sketch/pickaxe/main/install/install.ps1 | iex
```

The installer sets up Pickaxe, adds its reverse-engineering toolkit beside it, and connects both to every coding agent it finds (Claude Code, Cursor,
Codex, Gemini CLI, Copilot and more). Restart your agent and say *"Use Pickaxe to study this app."*
Use `--no-rea` to skip REA and `--dry-run` to preview.

Prefer Rust tooling? `cargo install --git https://github.com/goldrusher9009-sketch/PickAxe pickaxe-cli` installs the CLI and MCP server in one line.

## What it does

1. **Study:** inspect a website, desktop app, phone app, game or file with real tools, with the
   evidence behind every answer.
2. **Build:** a coding agent builds a new project in the stack you ask for.
3. **Check:** the build is compared with the original and refined until it's close.
4. **Ready:** open, play or preview it, or ask for changes.

**Clean room** (default) works only from what a user can see. **Deep** also reads program code,
for your private, authorized use. Every tool is a CLI command and an MCP tool (30+ listed by
`pickaxe-cli doctor`), so any agent can drive the same engine as the desktop app.

## Build from source

```sh
git clone https://github.com/goldrusher9009-sketch/pickaxe && cd pickaxe
cargo run --release -p pickaxe              # desktop app
cargo install --path apps/pickaxe-cli       # CLI + MCP server
pickaxe-cli setup --all-detected --yes      # connect your coding agents
pickaxe-cli doctor
```
Needs Rust 1.97+. On Debian/Ubuntu see `docs/` for the system packages.

## Status

Early alpha. Prebuilt CLI binaries for Linux, macOS and Windows are on the
[releases page](https://github.com/goldrusher9009-sketch/PickAxe/releases), and the install scripts download them. `setup` connects agents and `doctor` self-tests the MCP server. See `docs/ROADMAP.md` for open work.

## Use cases

- **Analyze a website:** headers, scripts, forms, links, API calls and the stack behind a page, without running its code (works in the hosted demo).
- **Understand an app or game:** inspect desktop apps, phone apps, game files and programs with real tools, with the evidence behind every claim.
- **Discover an API:** see what a client sends and receives, then write your own spec.
- **Clean-room rebuild:** record what a product does, keep observed facts apart from guesses, then build your own version.
- **Competitor and legacy research:** learn how software you are allowed to study actually works.

## FAQ

**What is Pickaxe?** A free, open-source MCP (Model Context Protocol) server in Rust that lets Claude, ChatGPT, Grok, Cursor, Codex and Gemini CLI study how software works, with evidence, and then helps rebuild your own version.

**How do I add it to Claude, ChatGPT or Grok?** Add `https://pickaxe.run/mcp` as a custom connector (steps in the table above). No sign-in needed.

**Is it a reverse engineering tool?** Yes, for software you own or are authorized to examine. It is clean-room by default: it works from what a user can see and keeps observed facts separate from guesses.

**Is it free?** Yes. MIT OR Apache-2.0.

**Does the hosted demo run websites' code?** No. It fetches a page as text, never runs scripts, and refuses private or internal addresses.

If Pickaxe is useful, a star on GitHub helps other builders find it.

## Contact

Questions, ideas or help connecting your AI: **husham@allamericancg.com** or **(929) 888-2848**.
Bugs and feature requests: [GitHub issues](https://github.com/goldrusher9009-sketch/PickAxe/issues).
Privacy, terms and support: [pickaxe.run/privacy](https://pickaxe.run/privacy), [pickaxe.run/terms](https://pickaxe.run/terms), [pickaxe.run/support](https://pickaxe.run/support).

## Responsible use

See [DISCLAIMER.md](DISCLAIMER.md). Use Pickaxe on software you own or are authorized to examine.

## License

MIT OR Apache-2.0. The full license texts and required legal notices are in
[LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE) and [NOTICE](NOTICE).
