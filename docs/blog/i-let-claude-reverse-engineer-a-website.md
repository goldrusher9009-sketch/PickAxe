# I let Claude reverse-engineer a website. Here's what it found.

Ask an AI how a website works and you usually get a confident guess. I wanted evidence instead, so I built Pickaxe, a free, open-source MCP server written in Rust.

## The problem

Assistants describe software from memory. They say "this looks like a React app on Cloudflare" with the same tone whether they checked or not. You can't tell observed fact from a guess.

## What Pickaxe does differently

Pickaxe gives the model real tools and records every result as evidence: what was observed, how confident the tool is, and what it could not see. The hosted demo tool, `core_page_study`, fetches one public page as text and reports:

- the final address after redirects and the real response headers
- title, description and meta tags
- the scripts, stylesheets, forms (with field names) and link counts
- stack hints such as framework, host or CMS, labeled as hints, not proof

It never runs the site's code and refuses private or internal addresses, so it is safe to point at any public URL.

## Try it in 30 seconds

1. In Claude, open Settings, Connectors, Add custom connector, and paste `https://pickaxe.run/mcp`. ChatGPT and Grok work the same way.
2. Ask: "Use Pickaxe to study https://example.com and tell me how it's built."
3. Read the answer. Every claim cites an evidence id, and limits are stated.

Prefer a browser? Paste a URL into https://pickaxe.run/report.

## Clean-room by default

The full local install also studies apps, games, files and APIs. Its default mode works only from what a user can see, so you learn how a product behaves, write your own spec, and build your own version without copying code.

## Links

- Code (MIT OR Apache-2.0): https://github.com/goldrusher9009-sketch/PickAxe
- Live demo: https://pickaxe.run

Early alpha. Tell me what breaks and what you'd point it at.
