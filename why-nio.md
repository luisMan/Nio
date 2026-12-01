# Why Nio: it finishes the job, checks its own work and remembers it

Most AI coding tools write code for you. Nio delivers **working** code: it builds, runs and checks the project, fixes what fails, and remembers the project the next time you come back.

[![Watch Nio build an app, then recall it the next day](https://nioai.run/media/nio-promo-poster.jpg)](https://nioai.run/media/nio-promo.webm)

<video src="https://nioai.run/media/nio-promo.webm" poster="https://nioai.run/media/nio-promo-poster.jpg" controls width="100%"></video>

*70 seconds, a real recorded run (Nio v0.1.221), not a mockup. Day 1: Nio builds TaskFlow from scratch in 76 s with 8 tests passing. Day 2: "where did we leave off?" is answered from project memory with **0 provider requests and 0 tokens**. Nio then adds priorities and due dates in 55 s, with 14 tests passing.*

---

## The numbers: Nio against other coding agents

Nio isn't a model. It works *with* your model. We gave Nio, Claude Code, OpenCode, OpenCode with Gentle-AI and the plain model the same five coding tasks, and an independent browser check scored every result. To compare the orchestration on its own, one Nio row runs every role on Claude Sonnet 4.6, the model every other agent used.

### 1. It finishes the job, fastest and cheapest

**Latest run (2026-12-01, Nio v0.1.297, 5 tasks × 3 reps)**

| Agent | Finished | Cost, all 15 | Time, all 15 |
| --- | ---: | ---: | ---: |
| Nio as shipped | **15/15** | **$1.97** | **25.2 min** |
| Nio on Sonnet 4.6 | **15/15** | $5.15 | 51.1 min |
| OpenCode + Gentle-AI on Sonnet 4.6 | **15/15** | $8.79 | 35.4 min |
| Claude Code on Sonnet 4.6 | **15/15** | $5.70 | 40.3 min |

All 30 Nio sessions passed on the first turn. Nio as shipped was the fastest on 4 of the 5 tasks and the cheapest on all 5. In the widest run (October 31), Sonnet 4.6 called directly finished 9 of 15 and plain OpenCode 12 of 15; Nio finished all 15 at about the plain model's cost.

### 2. The same model costs less through Nio

- Against Gentle-AI on Sonnet 4.6: **41% lower cost**.
- Against Claude Code on Sonnet 4.6: **10% lower cost**, but slower.

[Full scoreboard, the apps each agent built, and method](https://docs.nioai.run/benchmarks/2026-12-01-nio-vs-agents.html).

### 3. Your project's memory costs nothing to recall

- Asking "where did we leave off?" the next day is answered locally: **0 requests, 0 tokens, $0.**
- Work that was already verified is reused instead of redone: **$0 and about 1 s** in 4 of 11 repeat runs.

### 4. It handles real-size projects

Measured on 2026-10-09 against generated projects:

| Project | Before | Now |
| --- | ---: | ---: |
| 1,000,000 files | 337 s, 1.1 GB RAM | **19 s, 45 MB** |
| One 4 GB data file | over 4 GB RAM | **36 MB** |
| 100,000 asset files, time to first request | 10 s | **0.4 s** |

---

## Why it works

**It verifies, it doesn't guess.** Nio runs the project's own install, build and tests, checks pages in a real server, and doesn't call a task done until the checks pass. A reviewer then compares the result against what you asked for.

**It remembers.** Decisions, unfinished work and verification results are stored with the project. Tomorrow you continue; you don't re-explain.

**You decide what it may do.** You pick the mode: read-only, ask before every change, or full authority inside the project. Anything that reaches outside the project folder or is destructive still asks you first.

**It sends the hard parts to strong models and the easy parts to cheap ones.** Routing escalates only when a task needs it, so you aren't paying top-model prices for every small step.

**Your keys, your choice.** Use Nio's hosted plans, or bring your own provider keys (BYOK). With BYOK your requests run on your own account, with no markup.

**Any language.** Talk to Nio in the language you work in. It understands meaning through the model, not through an English keyword list.

---

## Where Nio is *not* the best choice (yet)

We'd rather you trust us than be surprised:

- **On the same model, it isn't the fastest.** Pinned to Sonnet 4.6, Nio took 51.1 minutes for the 15 tasks against 35.4 for Gentle-AI and 40.3 for Claude Code. Nio as shipped, with its own model per role, was the fastest.
- **Very small edits** cost more through Nio than a single direct model call, because Nio also runs the tests and checks the result. A one-line change doesn't need that.
- **Small models** gain little: in our earlier tests, GPT-5 mini scored about the same through Nio as called directly, at higher cost.
- **Nio is slower than a single model reply**, because it actually runs your builds and tests. You're paying for a verified result, not for the first draft.

Nio pays off on real work: fixing a broken site, building a feature end to end, coming back to a project the next day.

---

## Try it in two minutes

**macOS / Linux**

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/luisMan/Nio/releases/latest/download/nio-installer.sh | sh
```

**Windows (PowerShell)**

```powershell
powershell -c "irm https://github.com/luisMan/Nio/releases/latest/download/nio-installer.ps1 | iex"
```

Then give it something real: a bug you've been putting off, or the app you've been meaning to build. Ask it again tomorrow and see what it remembers.

- Website and plans: **[nioai.run](https://nioai.run)**
- Downloads and release notes: **[nioai.run](https://nioai.run)**
- Questions: **[support@nioai.run](mailto:support@nioai.run)**

### More videos

| Format | Link |
| --- | --- |
| Full promo, 16:9 with music | [nio-promo.webm](https://nioai.run/media/nio-promo.webm) |
| Social cut, 16:9 | [nio-promo-social-16x9.webm](https://nioai.run/media/nio-promo-social-16x9.webm) |
| Reel / Shorts, 9:16 | [nio-promo-reel-9x16.webm](https://nioai.run/media/nio-promo-reel-9x16.webm) |

---

<sub>How we measured: results and method are in the [benchmark scoreboard](https://docs.nioai.run/benchmarks/2026-12-01-nio-vs-agents.html). Costs are list-price estimates from each request's token counts. The fix-site and build-app checks are browser checks on the running app. Each run is a separate day and Nio version, so compare rows within a run.</sub>
