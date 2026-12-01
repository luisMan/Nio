# Nio benchmarks

Nio against Claude Code, OpenCode, OpenCode with Gentle-AI and the plain model,
on the same five coding tasks. Every result was scored by an independent check
in a headless browser.

**[Full scoreboard, charts and method](https://docs.nioai.run/benchmarks/2026-11-25-nio-vs-agents.html)**

## Latest run: November 12, 2026 (3 reps of 5 tasks)

| Agent | Finished | Cost, all 15 | Time, all 15 |
| --- | ---: | ---: | ---: |
| Nio as shipped (picks its own model per role) | **15/15** | **$1.90** | **23.7 min** |
| Nio, every role on Claude Sonnet 4.6 | 15/15 | $4.07 | 42.2 min |
| OpenCode + Gentle-AI 4.4.0 on Sonnet 4.6 | 14/15 | $9.58 | 38.3 min |

All 30 Nio sessions passed on the first turn; Gentle-AI passed 11 of 15 on the
first turn. On the same model, Nio cost 58% less than Gentle-AI but took longer.

## November 5–6, 2026 (1 rep of 5 tasks)

| Agent | Finished | Cost | Time |
| --- | ---: | ---: | ---: |
| Nio as shipped | **5/5** | **$0.80** | **9:21** |
| Nio on Sonnet 4.6 | 5/5 | $1.21 | 14:12 |
| Claude Code 2.1.316 on Sonnet 4.6 | 5/5 | $1.59 | 10:51 |
| OpenCode on Sonnet 4.6 | 4/5 | $1.91 | 14:33 |
| OpenCode + Gentle-AI on Sonnet 4.6 | 5/5 | $2.95 | 11:55 |

Claude Code is the strongest same-model rival: pinned Nio cost 24% less but
took longer. One rep, so read it as a close race.

## October 31, 2026 (3 reps of 5 tasks)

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
