# Retrospective

Written on December 2, 2026, after the event, so that the project can be understood without the chat sessions that
produced it.

## Outcome

- Submitted before the 5:00 PM ET deadline on Saturday, September 26, 2026. The submitted code is commit `29cc391`
  (4:36 PM ET), the last product commit on `main`; what follows it is this write-up and two test fixes, applied
  on December 2.
- Selected that evening as one of six finalists, out of an estimated 60–90 submissions (about 524 people registered).
- Presented at MongoDB.local NYC on Wednesday, September 30 (showcase and community vote from 10 AM, main stage
  4:30–5:00 PM) and won. The finals script is in `04-finals-presentation.md`.

## Timeline

- **Friday, September 25, evening.** With the organizers' permission to start early: the app shell, landing page and
  Mac packaging; the first Sleep reviews; the UI polish pass; and overnight the REM engine (durable execution spine,
  gym, night phases, demo script, API with a change-stream feed).
- **Saturday, September 26, 10:30 AM–5:00 PM.** Everything else: REM on Atlas with the recall policy, completion gate,
  Rehearse and Calibrate; the durable harness; computer history, hybrid search and the hand-off card; ChatGPT through
  the local Codex CLI and OpenRouter chat; local agent tools, image attachments and Atlas workspace storage; Sleep
  execution, suggestions, context compaction and the matched benchmarks; the REM page; LangSmith tracing.
- **September 26, evening.** Round-one judging and the finalist announcement.
- **September 30.** Finals.

## Two repositories, one history

The first commit of this repo, `a2e90f8`, is a snapshot of the last commit of `SpectrrT/MongoDB_Harness` (`fd4fb7d`),
where the Friday-night work and the first merges of the morning live. The two trees are identical, so the histories
can be joined locally without rewriting anything:

```bash
git remote add old https://github.com/SpectrrT/MongoDB_Harness.git
git fetch old
git replace --graft a2e90f8 "$(git rev-parse old/main)"
```

After that, `git log` and `git blame` see the full history. Without it, GitHub attributes everything in the snapshot
to one commit, which hides who wrote the first 29 commits.

## What was real at the final commit

README "What is real" is the authoritative table. In short: the Atlas storage, the effects ledger, the checkpoints,
the gym with its held-out split, hybrid search and change streams are real code running on the event cluster. REM's
day agent runs on a scripted model unless `REM_MODEL=openrouter`; the proposer is a fixed catalog of twelve bounded
edits; computer history embeds with a local hashing embedder unless `VOYAGE_API_KEY` is set; the sample week and the
engineering example are seeded data, labeled `source: "seed"` everywhere.

## Known issues at the final commit

- `tests/e2e/unified-sleep.spec.js` measures tab layout right after a redirect replays the screen transition, so CI
  sometimes read 43.99998 px for a 44 px tab. The fix (wait for `main.app-content` to reach full opacity) was kept on
  `post-deadline/ci-test-fix` (`897cd74`) until judging ended and applied to `main` on December 2, after the first CI
  run of that day failed the same way. Setting `reducedMotion: 'reduce'` in `playwright.config.js` would remove this
  class of failure.
- `tests/prototype-checks.test.js` (the offline isolated-browser checks) is flaky under load, about one run in four.
  On December 2, 2026, with Google Chrome 158 and Playwright 1.63 on macOS, those checks and the one idle Sleep test
  that uses the offline browser (`tests/idle-execution.test.js`, "real offline browser failure is supplied to the
  repair") fail outright: the browser reports no observations. CI runs them with Playwright's own Chromium
  (`SLEEP_PROTOTYPE_BROWSER: chromium` in `.github/workflows/verify.yml`), which is the setup to reproduce.
- The seeded sample week is the five weekdays before `today`, and its "Weekly brief" title carries the ISO week
  number. From Tuesday to Friday those five days span two weeks, so the week has two brief titles and four counts in
  `tests/activity.test.js` were off. The tests now anchor the seed on the latest Saturday (December 2, 2026); the
  product behaviour is unchanged.
- On Atlas, a run that paused before a server restart stalled at step 0 when resumed; the same flow completes on the
  in-memory store. Not reproduced since.
- `node --watch` restarts the API server whenever a pull touches `server/`, which kills in-flight REM runs and nights.
  Do not auto-pull into the clone that serves a demo.
- `npm test` does not load `.env`, but if `MONGODB_URI` is exported in the shell, `tests/rem-api.test.js` calls reset
  against that database. Unset it before testing.
- If the local API is unreachable, the hand-off card falls back to a bundled copy of the engineering example, labeled
  as a saved analysis.
- `rem/db/index.js` creates eight search indexes with no error handling, and `server/rem.js` caches a failed build, so
  a cluster that rejects `autoEmbed` makes every `/api/rem` call fail until restart.

## What worked

- Hard numbers in the README (pass rate, cost, interventions, exactly-once effect counts, token comparisons with the
  trials attached) made Q&A straightforward.
- Keeping the gym, fixtures and checkers read-only to the proposer, and attaching a prediction to every edit, held up
  as the answer to "how do you stop it gaming the score".
- Labeling seeded data everywhere, and saying plainly what was scripted, cost nothing with the judges.
- Pushing straight to `main` every few minutes, with a fetch, rebase, test and build before each push, kept three
  people integrated all day.

## What to do differently

- Parallel integration branches produced 22 commits that appear twice in the history. Rebase instead of merging back
  and forth.
- Decide the single engine earlier: REM and Sleep v2 overlapped for the first three hours of the event.
- Add `reducedMotion: 'reduce'` to the browser tests from the start.
- Run the app that serves the demo from a clone nothing else pulls into.
