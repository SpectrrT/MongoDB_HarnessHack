# Offload × REM: MongoDB "Harness Engineering & Model Wrangling" hackathon

Team entry for the MongoDB × Cerebral Valley hackathon in NYC on Saturday, September 26, 2026, submitted by the
5:00 PM ET deadline; one of six finalists, presented at MongoDB.local NYC on Wednesday, September 30, and won. Team:
Tensae (lead, REM and computer history), Floyd (UI), Ryan (durable harness and Sleep). This repo is SpectrrT/MongoDB_HarnessHack; SpectrrT/MongoDB_Harness keeps the
earlier commit history.

## Read first (auto-imported)

@CONTEXT.md
@docs/00-hackathon-brief.md
@docs/03-rem-concept.md

Read when relevant: `docs/05-retrospective.md` (outcome, history, known issues), `docs/mongodb-atlas-usage.md`,
`docs/04-finals-presentation.md`, `docs/rem-engine.md` (REM architecture, "One Sleep" and the Atlas switch),
`docs/DEMO-NUMBERS.md` and `docs/DEMO-NUMBERS-ATLAS.md`, `docs/LOCAL-HTTPS.md`, `THIRD_PARTY.md`.

## What we're building

**Offload** is the product: it learns the work you repeat, so next time you can hand it over. **REM** (Replay · Evolve ·
Merge) is the engine idea: a harness with a day/night cycle. By day it runs durable tasks with exactly-once effects; at
night it consolidates memory and evolves its own harness against a held-out gym; in the morning it asks once for any new
authority. It targets Statement One (recursive harnessing) and Statement Two (long-horizon memory with hard metrics).

## Layout (JavaScript everywhere)

- `src/`: React 19 + Vite UI (Floyd). The design pass lives in `src/polish.css`, loaded after `styles.css`.
- `server/index.js`: Express API. `shared/workspace.js` is the original mock engine the UI still runs on.
- `rem/`: the REM engine, served at `/api/rem/*` by `server/rem.js`. Its stand-ins (an in-memory, driver-shaped
  store, a scripted model, local embeddings) switch to Atlas, OpenRouter and Voyage by env vars; see `docs/rem-engine.md`.
- `server/harness/`: durable MongoDB harness with fenced workers (Ryan). Its `connectStore()` is the server's MongoDB
  connection. `server/activity/`: computer history.
- `desktop/`: Electron wrapper. `vendor/`: upstream UI sources, see `THIRD_PARTY.md`.

## Commands

- `npm ci`, then `npm run dev` (web on 5193, API on 5194), `npm test`, `npm run test:e2e`, `npm run build`.
- `npm run rem:demo`: the three-minute REM story in the terminal, with real numbers from the engine.
- `npm run harness:server`, `npm run harness:worker`: need a `.env` with `MONGODB_URI`.
- `.mcp.json` gives Claude Code a MongoDB MCP server that reads the same `MONGODB_URI`, read-only unless `.env` sets
  `MDB_MCP_READ_ONLY=false`. It loads when a session starts, so start a new one after editing `.env`.

## REM night: Rehearse and Calibrate (Ryan, 2:30 PM)

- Night phases: Replay, Merge, Distill, Rehearse, Evolve, Calibrate, Asks.
- Rehearse (`rem/rehearse.js`) stress-tests the harness: truth-preserving attacks stacked on train tasks it already
  passes, ranked by how likely they are to break it (`REM_REHEARSE_JUDGE=jev` asks Jev), top six run. A break is kept
  and Evolve validates every edit against it until a version passes it; when all hold, the next level is harder.
  Held-out tasks are never rehearsed. Idle rehearsal is opt-in (`REM_REHEARSE_IDLE=1`), so idle time goes to idle
  Sleep (`ryan/jev-context`), which works on the owner's own goal. On the scripted model nothing breaks after night 1
  (it is a parser). With real models at the medium tier, one session (Calibrate plus Rehearse, 2:20 PM) cost $0.02
  and found a break: Project recap under all six attacks missed a shipped item.
- Calibrate (`rem/calibrate.js`) grades the completion gate against the checkers each night: false accepts, false
  rejects and Brier, with the checks as evidence and blind. It commits a new `completionThreshold` only if blind errors
  fall on train and do not rise on held-out. Real models, stub gate, blind: 4 false accepts on train, 5 on held-out.
- `REM_PROPOSER=llm` lets a model on OpenRouter propose edits beyond the catalog, validated like any other.
- `/api/rem/rehearse` is local-only like reset and simulate (`server/rem-guard.js`). `npm test` runs 137 (1 skip).
- Open: ask Jev three questions (required items present, no collateral, final answer matches evidence) and take the
  lowest. `rem/completion.js` belongs to `ryan/jev-context` right now, so that change goes there.
- Merging `ryan/jev-context`: take its side of `tests/e2e/app.spec.js` (its Sleep execution steps replace the
  Overnight tasks tab steps).

## Where things stand (after the hackathon, December 2, 2026)

- The hackathon is over. Offload was one of six finalists on September 26 and won at the finals at MongoDB.local NYC on
  September 30. The submitted code is commit `29cc391` (4:36 PM ET, September 26). Since then `main` has taken only a
  Saturday anchor for the sample-week tests (5931ee7) and the documents written on December 2; the product code is
  unchanged.
  `post-deadline/ci-test-fix` (897cd74) holds a one-line browser-test fix that was kept off `main` until judging ended.
- The repo is public. `docs/05-retrospective.md` records the outcome, the history split between the two repos, the
  known issues at the final commit and what was learned. `docs/mongodb-atlas-usage.md` explains every Atlas feature in
  use with a plain-language glossary; `docs/04-finals-presentation.md` has the finals script and the Q&A answers.
- Everything MongoDB-backed is dormant without a `.env` with `MONGODB_URI`. `OFFLOAD_SKIP_ENV=1` keeps the server on
  in-memory stores and `npm test` never loads `.env`. The event cluster (Cluster0, MongoDB 8.0.32, project "Tensae
  Harness Eng") held `offload_hackathon`, `offload`, `rem`, `rem_demo` and `offload_engineering_demo`; check that it
  still exists before relying on it. The OpenRouter credit was hackathon-funded.
- REM's agent runs on the scripted model by default (`REM_MODEL=openrouter` switches it). Computer history embeds with
  a local hashing embedder unless `VOYAGE_API_KEY` is set. README "What is real" has the full table.
- At the final commit: 463 unit tests pass (one optional Atlas test skipped), the build passes and all 102 browser
  tests pass. `tests/prototype-checks.test.js` is flaky under load, about one run in four.

## Conventions

- Use the `CONTEXT.md` vocabulary exactly (episode, memory, skill, harness, edit, prediction, checkpoint, effect, ask).
- The UI is a window into the engine. A project where a dashboard is the main feature is banned.
- Hard metrics or it didn't happen: pass rate, steps, cost, interventions, memory size, exactly-once effect counts.
- Defend against reward hacking by construction: the gym, fixtures and checkers are read-only to the proposer.
- Atlas: work inside the team's own project ("Tensae Harness Eng"). Org-level settings belong to the organizers.
- Never commit secrets. `.env` is gitignored; `.env.example` documents the variables.

## Performance evidence convention (Ryan, September 26)

For every noticeable context-compaction or session-execution change, update README.md and the judge-facing/project
change description with quantitative baseline-versus-current evidence. Include task count, success criteria, model and
provider, real versus scripted execution, all decision/retrieval overhead, and the raw evidence path. Report losses as
well as improvements. Label projections, estimates, repeated-snapshot tests and untested scale explicitly. Never carry
forward a performance claim without its test conditions. Keep the feature under the product name Sleep.
