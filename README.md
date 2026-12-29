<div align="center">

<a href="https://www.geo-tool.com/en/developers">
  <img src="docs/assets/hero-banner.jpg" alt="geo-tool-check - CLI and MCP server scoring AI search readability 0-100 across Direct Answers, Structure, Schema Markup, Citations, Multimedia, and AI crawler access" width="100%" />
</a>

<br />
<br />

[![npm](https://img.shields.io/npm/v/geo-tool-check?style=for-the-badge&color=a8e06a&label=npm&labelColor=080b12)](https://www.npmjs.com/package/geo-tool-check)
[![CI](https://img.shields.io/github/actions/workflow/status/geo-tool-com/geo-tool-check/ci.yml?style=for-the-badge&label=CI&labelColor=080b12)](https://github.com/geo-tool-com/geo-tool-check/actions/workflows/ci.yml)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.shufflethis%2Fgeo--tool--check-7736ad?style=for-the-badge&labelColor=080b12)](https://registry.modelcontextprotocol.io/v0/servers?search=geo-tool-check)
[![Node](https://img.shields.io/node/v/geo-tool-check?style=for-the-badge&color=a78bfa&labelColor=080b12)](https://www.npmjs.com/package/geo-tool-check)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=for-the-badge&labelColor=080b12)](LICENSE)

<br />

**Is this page readable for AI search?**<br />
One command scores crawler access, structure, and citability for ChatGPT, Perplexity, Claude, and Google AI (0 to 100) with concrete findings. Zero runtime dependencies. 100% local.

[geo-tool.com](https://www.geo-tool.com) ·
[Developer Docs](https://www.geo-tool.com/en/developers) ·
[Free Web Audit](https://www.geo-tool.com/en/geo-score) ·
[npm Package](https://www.npmjs.com/package/geo-tool-check) ·
[Smithery](https://smithery.ai/server/tracktronaut/geo-tool-check) ·
[Browser Extension](https://github.com/geo-tool-com/geo-tool-extension) ·
[Examples](examples/)

</div>

---

```bash
npx geo-tool-check example.com
```

<p align="center">
  <img src="docs/assets/cli-demo.png" alt="Real run against www.geo-tool.com/en: 91/100 Excellent, 2047 words in 231 ms - directAnswers 25/25, structure 14/20, schemaMarkup 15/15, citations 12/15, multimedia 5/5, platformSpecific 20/20; one finding: no table for comparison questions" width="100%" />
</p>

> [!IMPORTANT] > **Everything runs on your machine.** No account, no API key, no telemetry. Nothing is ever sent to geo-tool.com. The scoring engine in `src/core/` is vendored byte-identical from the free [website audit on geo-tool.com](https://www.geo-tool.com/en/geo-score), so local CLI, MCP, website, and browser extension always produce the exact same score.

## 100-Point AI Readiness Engine & Surfaces

<p align="center">
  <img src="docs/assets/scoring-architecture.jpg" alt="geo-tool-check 100-Point AI Readiness Engine: 6 scoring categories (Direct Answers 25 pts, Structure 20 pts, Platform Specific 20 pts, Schema Markup 15 pts, Citations 15 pts, Multimedia 5 pts) exposed via Local CLI and CI Gate, Local MCP Server (stdio), and Hosted MCP plus Claude Code Plugin" width="100%" />
</p>

- **npm:** [`geo-tool-check`](https://www.npmjs.com/package/geo-tool-check) (Node 18+, zero runtime dependencies)
- **MCP registry:** [`io.github.shufflethis/geo-tool-check`](https://registry.modelcontextprotocol.io/v0/servers?search=geo-tool-check) (stdio server included in the package)
- **Hosted MCP (no install):** `https://www.geo-tool.com/mcp` (Streamable HTTP) · manifest [`/.well-known/mcp.json`](https://www.geo-tool.com/.well-known/mcp.json)
- **Docs:** [Copy-paste examples](examples/) · [Getting started](docs/getting-started.md) · [CLI reference](docs/cli.md) · [MCP setup](docs/mcp.md) · [GitHub Actions](docs/github-actions.md) · [How scoring works](docs/scoring.md) · [FAQ](docs/faq.md) · [Troubleshooting](docs/troubleshooting.md) · [Architecture](docs/architecture.md)

## When to Use It

- **"Is example.com readable for AI search?"** Full 0 to 100 score with per-category breakdown and concrete findings.
- **"Which AI crawlers does my robots.txt block?"** Checks GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended, and more, explaining what each block costs you.
- **"Why doesn't my pricing page show up in ChatGPT answers?"** Pinpoints missing direct answers, structure, Schema.org markup, or citable evidence.
- **"Is this draft worth citing?"** `check_citability` scores a text passage locally with zero network requests.
- **Gate a deploy in CI:** `--min-score 70` turns readiness into a deterministic build exit code ([GitHub Actions guide](docs/github-actions.md)).

This tool checks whether AI systems **can** read and cite a page. For measuring whether AI answers actually mention your brand across ChatGPT, Perplexity, and Gemini daily, use the hosted [geo-tool.com workspace](https://www.geo-tool.com).

## Quick Start

| I want to...                            | Run                                                     |
| :-------------------------------------- | :------------------------------------------------------ |
| Score a page                            | `npx geo-tool-check example.com`                        |
| See which AI crawlers robots.txt blocks | `npx geo-tool-check example.com --crawlers`             |
| Gate a deploy in CI                     | `npx geo-tool-check https://example.com --min-score 70` |
| Get machine-readable output             | `npx geo-tool-check example.com --json`                 |
| Use it from an AI agent (MCP)           | `npx geo-tool-check --mcp` ([setup guide](docs/mcp.md)) |

## Use It From an AI Agent (MCP)

Almost every MCP client accepts this block ([per-client setup](docs/mcp.md), [ready-to-copy configs](examples/mcp/)):

```json
{
  "mcpServers": {
    "geo-tool-check": {
      "command": "npx",
      "args": ["-y", "geo-tool-check", "--mcp"]
    }
  }
}
```

Clients supporting Streamable HTTP can skip installation and connect directly to the hosted endpoint (same tools, rate-limited, fetches run through geo-tool.com's infrastructure):

```bash
claude mcp add --transport http geo-tool https://www.geo-tool.com/mcp
```

Both local stdio and hosted HTTP expose the same three tools:

| Tool                 | Arguments                  | What it answers                                                             |
| :------------------- | :------------------------- | :-------------------------------------------------------------------------- |
| `check_ai_readiness` | `url`, optional `lang`     | Full 0 to 100 readiness score with per-category breakdown and findings      |
| `check_ai_crawlers`  | `url`, optional `lang`     | Which AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, ...) robots.txt blocks |
| `check_citability`   | `content`, optional `lang` | How quotable a draft passage is, with zero network requests                 |

## Claude Code Plugin

Install once:

```text
/plugin marketplace add geo-tool-com/geo-tool-check
/plugin install geo-tool-check@geo-tool
```

Then check any page immediately, without restarting:

```text
/geo-tool-check example.com
```

## FAQ

<details>
<summary><strong>How do I check whether ChatGPT can read my website?</strong></summary>

Run `npx geo-tool-check example.com`. Two things must be true: `robots.txt` must not block OpenAI's crawlers, and the content must exist in plain HTML, because ChatGPT's crawlers do not execute JavaScript.

</details>

<details>
<summary><strong>Does robots.txt really affect AI visibility?</strong></summary>

Yes. `Disallow: /` for GPTBot or OAI-SearchBot stops OpenAI's systems from reading your content. The checker flags blocked **scored** search crawlers separately from training-only bots because the impact differs.

</details>

<details>
<summary><strong>Why does a JavaScript-rendered page score poorly?</strong></summary>

Because AI crawlers see what `curl` sees. If content only appears after client-side rendering, crawlers see an empty shell; the low score **is** the finding. Fix it via SSR, static generation, or prerendering.

</details>

<details>
<summary><strong>Do I need an llms.txt file?</strong></summary>

Optional and cheap. Google states it does not use it, while several AI tools read it. The check detects a genuine `llms.txt` and ignores SPA catch-all HTML fakes.

</details>

<details>
<summary><strong>Does geo-tool-check upload my content anywhere?</strong></summary>

No. Every fetch goes directly from your machine to the target site, never to geo-tool.com. The package verification build fails if the bundle attempts any unexpected upload.

</details>

More answers in the [full FAQ](docs/faq.md).

## Honest Limits

Node runs no JavaScript, and neither do GPTBot, ClaudeBot, or PerplexityBot. A client-rendered page that scores low here is the finding, not a measurement gap. To compare the crawler's raw HTML view against the rendered DOM in your browser, use the [browser extension](https://www.geo-tool.com/en/ext-report) ([source](https://github.com/geo-tool-com/geo-tool-extension)).

This checker measures whether a page **can** be read and cited. Whether AI systems actually recommend your brand in live answers is measured daily by the hosted [geo-tool.com workspace](https://www.geo-tool.com).

## Ecosystem & Links

| Resource                                 | Link                                                                                                              |
| :--------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **npm package**                          | [geo-tool-check](https://www.npmjs.com/package/geo-tool-check)                                                    |
| **Official MCP Registry**                | [io.github.shufflethis/geo-tool-check](https://registry.modelcontextprotocol.io/v0/servers?search=geo-tool-check) |
| **Smithery**                             | [tracktronaut/geo-tool-check](https://smithery.ai/server/tracktronaut/geo-tool-check)                             |
| **Browser Extension**                    | [geo-tool-com/geo-tool-extension](https://github.com/geo-tool-com/geo-tool-extension)                             |
| **Developer Documentation**              | [geo-tool.com/en/developers](https://www.geo-tool.com/en/developers)                                              |
| **Hosted AI Search Visibility Platform** | [geo-tool.com](https://www.geo-tool.com)                                                                          |

## License

**[MIT](LICENSE)**. Built by [track by track GmbH](https://www.geo-tool.com).
