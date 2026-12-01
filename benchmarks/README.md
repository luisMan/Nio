# Nio benchmarks

Nio against Claude Code, OpenCode with Gentle-AI, plain OpenCode and the plain
model, on the same five coding tasks. Every result was scored by an independent
check in a headless browser.

**[Full scoreboard, charts, the apps each agent built, and method](https://docs.nioai.run/benchmarks/2026-12-01-nio-vs-agents.html)**

## Latest run: December 1, 2026 (Nio v0.1.297, 3 reps of 5 tasks)

| Agent | Finished | Cost, all 15 | Time, all 15 |
| --- | ---: | ---: | ---: |
| Nio as shipped (picks its own model per role) | **15/15** | **$1.97** | **25.2 min** |
| Nio, every role on Claude Sonnet 4.6 | 15/15 | $5.15 | 51.1 min |
| OpenCode + Gentle-AI 4.4.0 on Sonnet 4.6 | 15/15 | $8.79 | 35.4 min |
| Claude Code 2.1.316 on Sonnet 4.6 | 15/15 | $5.70 | 40.3 min |

Nio as shipped was the fastest agent on 4 of the 5 tasks and the cheapest on
all 5; Claude Code built the app fastest. All 30 Nio sessions passed on the
first turn; Claude Code needed a second turn once. On the same model, Nio cost
41% less than Gentle-AI and 10% less than Claude Code, but took the longest.

| Task, mean of 3 | Nio | Nio on Sonnet 4.6 | Gentle-AI | Claude Code |
| --- | ---: | ---: | ---: | ---: |
| Fix a broken site | **$0.32 · 198 s** | $0.99 · 501 s | $0.91 · 208 s | $0.66 · 287 s |
| Build an app from a spec | **$0.15** · 153 s | $0.25 · 208 s | $0.62 · 152 s | $0.24 · **97 s** |
| Memory, session 1 | **$0.08 · 75 s** | $0.17 · 117 s | $0.65 · 175 s | $0.46 · 138 s |
| Memory, session 2 | **$0.05 · 41 s** | $0.20 · 93 s | $0.43 · 85 s | $0.39 · 197 s |
| Fix a failing test suite | **$0.05 · 37 s** | $0.11 · 102 s | $0.32 · 87 s | $0.15 · 86 s |

### The app each agent built

![The Movie Watchlist app built by each agent, three reps each](img/2026-12-01-apps-all-reps.png)

Rows: Nio as shipped, Nio on Sonnet 4.6, OpenCode + Gentle-AI, Claude Code. All
12 builds passed the 11 browser checks on the first turn.

## October 31, 2026 (Nio v0.1.272, 3 reps of 5 tasks)

| Agent | Finished | Cost, all 15 | Time, all 15 |
| --- | ---: | ---: | ---: |
| Nio as shipped | **15/15** | $2.51 | 24.7 min |
| Nio on Sonnet 4.6 | 15/15 | $7.28 | 67.9 min |
| OpenCode + Gentle-AI on Sonnet 4.6 | 14/15 | $9.19 | 39.6 min |
| OpenCode on Sonnet 4.6 | 12/15 | $5.88 | 84.8 min |
| Sonnet 4.6 called directly | 9/15 | $2.57 | 23.3 min |

## How we measured

- **Tasks:** fix a broken Next.js site (8 browser checks), build an app from a
  spec (11 browser checks), agree on a detail in one session and use it in a
  fresh one, and fix a failing pytest suite.
- **Same start:** every agent got the same project files and prompts.
- **Two Nio rows:** Nio as shipped uses Claude Sonnet 5.5 to build, Claude
  Haiku 4.5 to run commands and GPT-5.1 to review. The pinned row runs every
  role on Claude Sonnet 4.6, the model the other agents used, so the
  same-model comparison is visible.
- **Cost** is a list-price estimate from each request's token counts, cached
  reads included. **Time** is the whole agent turn, including its own installs,
  builds and checks.
- Each run is a separate day and Nio version: compare rows within a run, not
  across runs.
