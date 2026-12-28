# Fontsona for Claude Code

Ask for a page with no font named and Claude picks one for you. This plugin lets it ask first.

You choose fonts, sizes and spacing once at [fontsona.ai](https://fontsona.ai): fonts you hold a licence for, or open-source ones from more than 3,500 families. When Claude Code builds a page, a slide or a document, it reads that choice and writes the CSS from it. Text in Chinese, Japanese, Korean, Cyrillic, Arabic, Devanagari or Thai gets a font of its own, matched to the Latin one in size, weight and baseline.

## Install

In Claude Code:

```
/plugin marketplace add ChiZhangcn/fontsona-plugin
/plugin install fontsona@fontsona
```

Then type `/mcp`, choose fontsona, sign in and approve on the page that opens. Signing in for the first time creates a free account.

If you have added the server before with `claude mcp add`, remove that one first (`claude mcp remove fontsona`), so the tools are not there twice.

## Things to ask

- "Make a one-page landing page for a tea brand, in Chinese and English. Use fonts from Fontsona."
- "Which open-source fonts are closest to Inter?"
- "Can Playfair Display set this headline: 新品发布 · Spring Launch? Check it with Fontsona."

If you have no fonts of your own yet, start from one of the [123 ready-made sets](https://fontsona.ai/presets/).

## What the plugin contains

One file that matters: `.mcp.json`, with the address of the Fontsona server, `https://fontsona.ai/mcp`. There are no hooks, no scripts and no commands, and nothing is downloaded to your computer. Sign-in is OAuth, so there is no key to paste.

- **What is sent**: what each tool call needs, such as the kind of page you want, the words to check, or a font's name. Text passed to the checker is not kept, other inputs are stored only as a summary, and every call is listed on the Activity page of your account. The [Privacy Policy](https://fontsona.ai/privacy/) has the details.
- **What it can change**: two tools write to your Fontsona account. One saves a preset when you ask for it, the other notes what was made with a preset. The others only read.
- **What it costs**: tool calls are free on every plan. The free plan holds 3 font families and 3 presets; the paid plans are on the [pricing page](https://fontsona.ai/pricing/).

Fontsona does not sell or grant font licences. Each font keeps its own.

## Remove it

```
/plugin uninstall fontsona@fontsona
```

## More

- [Docs](https://fontsona.ai/docs/), also for ChatGPT, Codex and other tools
- [Custom fonts in Claude](https://fontsona.ai/guides/custom-fonts-in-claude/)
- [Font MCP servers compared](https://fontsona.ai/guides/font-mcp-servers-compared/)

Questions and faults: open an issue here or write to hello@fontsona.ai. The files in this repository are under the MIT licence; the Fontsona service itself is not open source.
