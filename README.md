<h1 align="center">Nio</h1>

<p align="center">
  <a href="https://github.com/luisMan/Nio/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/luisMan/Nio?style=flat-square&label=release"></a>
  <a href="https://nioai.run"><img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue?style=flat-square"></a>
  <a href="https://docs.nioai.run/benchmarks/2026-12-01-nio-vs-agents.html"><img alt="Benchmark" src="https://img.shields.io/badge/benchmark-15%2F15%20%C2%B7%20%241.97-success?style=flat-square"></a>
</p>

<h3 align="center">Working code, not just written code.</h3>

[![Watch Nio build an app, then pick it up again the next day](https://nioai.run/media/nio-promo-poster.jpg)](https://luisman.github.io/Nio/why-nio.html)

Nio is an AI coding agent for your terminal and VS Code. You say what you want. Nio builds it, runs it, checks it, fixes what fails, and remembers the project for next time. It works with the AI models you choose, through Nio's hosted plans or your own keys.

**No unfinished work. No re-explaining. No surprise changes. No overpaying.**

## No unfinished work.

**Nio doesn't call a task done until it works.** It runs your project's own install, build and tests, opens pages in a real browser, and fixes what fails. A reviewer then checks the result against what you asked for.

## No re-explaining.

**Your project's memory stays with the project.** Decisions, unfinished work and verified results are saved with it. Tomorrow, "where did we leave off?" is answered from memory, with no model call and no cost.

## No surprise changes.

**You decide what Nio may do.** Pick read-only, ask before every change, or full authority inside the project. Anything outside the project folder, and anything destructive, still asks you first.

## No overpaying.

**Hard steps go to strong models, easy steps to cheap ones.** You don't pay top-model prices for every small step. Bring your own keys and your requests run on your own account, with no markup.

## The numbers

We gave Nio, Claude Code and OpenCode with Gentle-AI the same five coding tasks, three times each. An independent browser check scored every result.

| Agent | Finished | Cost, all 15 | Time, all 15 |
| --- | ---: | ---: | ---: |
| **Nio** | **15/15** | **$1.97** | **25.2 min** |
| Claude Code (Sonnet 4.6) | 15/15 | $5.70 | 40.3 min |
| OpenCode + Gentle-AI (Sonnet 4.6) | 15/15 | $8.79 | 35.4 min |

Run on December 1, 2026, with Nio v0.1.297. [Full scoreboard, the apps each agent built, and the method →](https://docs.nioai.run/benchmarks/2026-12-01-nio-vs-agents.html)

**Same model, lower bill.** With every Nio role on Sonnet 4.6, the model the others used, Nio still cost the least: $5.15, against $5.70 for Claude Code and $8.79 for OpenCode + Gentle-AI. It took longer (51.1 min) because it spends that time running your builds and tests, and finished all 15.

## And more

- **Use it from ChatGPT, Claude and other agents.** Connect any remote MCP client to `https://nioai.run/mcp`, then run `nio connect` to hand it project tasks. [Setup guide →](remote-mcp.md)
- **Sees what it builds.** Nio checks web pages, desktop app screens and images, not just code.
- **Handles big projects.** Tested on a million files and a single 4 GB file.
- **Any language.** Talk to Nio in the language you work in.
- **Teams.** The Team plan shares projects through a team workspace with email invites.

## Install

**Windows** (PowerShell)

```powershell
irm https://github.com/luisMan/Nio/releases/latest/download/nio-installer.ps1 | iex
```

**macOS and Linux**

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/luisMan/Nio/releases/latest/download/nio-installer.sh | sh
```

Or download a package from the [latest release](https://github.com/luisMan/Nio/releases/latest): Windows MSI or ZIP, macOS Apple Silicon, Linux x64, and the VS Code extension. Each package comes with a SHA-256 checksum.

Then get started:

1. Create an account at [nioai.run](https://nioai.run) and copy your API key. Skip this step if you're using your own provider keys.
2. Run `nio setup` and paste the key when asked.
3. Open a project folder and run `nio`.

The [user manual](MANUAL.md) covers commands, your own keys (BYOK), permissions and troubleshooting.

## What leaves your computer

- **On a hosted plan**, your prompts and the project context Nio sends with them go through the Nio gateway at `nioai.run` to the model provider. Your usage is counted against your plan, and session checkpoints sync to your account so you can pick up work later.
- **With your own keys (BYOK)**, requests go straight from your computer to your provider. Your keys stay on your machine.
- **Project memory** is stored in the project, on your computer. Memory you use from ChatGPT or Claude through remote MCP is stored with your Nio account.
- Nio asks before running anything that reaches outside the project folder.

The [privacy policy](https://nioai.run/privacy) has the rest.

## Support and community

- [User manual](MANUAL.md): commands, your own keys, permissions and troubleshooting.
- [Remote MCP guide](remote-mcp.md) and [benchmarks](https://docs.nioai.run/benchmarks/2026-12-01-nio-vs-agents.html).
- [Releases](https://github.com/luisMan/Nio/releases): what changed in each version.
- [Issues](https://github.com/luisMan/Nio/issues): bugs and feature requests.
- Email: support@nioai.run. Report security issues privately to this address, not in a public issue.

## License

Nio is proprietary software. You may download and use the released packages under the terms in [LICENSE](LICENSE). The source code is not public.
