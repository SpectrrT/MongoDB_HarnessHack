# How Offload uses MongoDB Atlas

Everything MongoDB-backed in Offload runs on one Atlas cluster, Cluster0 (M10, MongoDB 8.0.32, AWS us-west-1), in the
team's own Atlas project. The automated tests use a throwaway in-memory MongoDB instead, so they never touch real data.
Without `MONGODB_URI` in `.env`, the app falls back to in-memory stand-ins that keep the driver's call shapes (unique
indexes, TTL sweeps, change streams, transactions); with it, every store below reads and writes Atlas. README "What is
real" has the switch-by-switch table.

## Databases on the cluster

| Database | Contents | Written by |
| --- | --- | --- |
| `offload_hackathon` | computer history (raw samples, sessions, routines, saved workflow proposals) and durable harness runs | `server/activity/`, `server/harness/` |
| `offload` | the app workspace: chats, conversations and tasks (`VITE_STORAGE_MODE=api`) | `server/index.js` |
| `rem` (`REM_DB_NAME`) and `rem_demo` | the REM engine: episodes, memories, skills, harness versions, edits, checkpoints, effects, asks, metrics | `rem/` |
| `offload_engineering_demo` | the labeled MongoDB-engineer example history | `server/activity/engineering-seed.js` |

## What each part of the product uses Atlas for

### Computer history (`/app/history` and the "Find work to hand off" card)

- **Raw activity.** The macOS collector records the frontmost app, window and page every few seconds into
  `activity_events`, a **time-series collection** with an `expireAfterSeconds` **TTL** of seven days, so raw samples
  expire on their own once they have been turned into sessions.
- **Sessions.** One **aggregation pipeline** (`$setWindowFields` to look at each sample's neighbours, then `$group`
  and `$merge`) folds samples into sessions such as "Gmail, 11:08–11:10 PM" and writes them to `activity_sessions`.
- **Routines.** A `$group` aggregation over sessions finds sequences of apps that recur across days.
- **The card's finding.** One aggregation over the sessions groups by hour of day, counts app switches and returns the
  hour with the most back-and-forth, with the timestamped list of that night. A deterministic planner turns it into
  the proposed workflow. "Hand it off" inserts one document into `activity_workflows`.
- **Search.** History search is **hybrid**: `$rankFusion` over **Atlas Vector Search** (explicit 256-dimension
  vectors from a local hashing embedder, or Voyage with `VOYAGE_API_KEY`) and **Atlas Search** (the `activity_text`
  keyword index). Without Atlas, the same fusion runs in the app.
- **Live updates.** A **change stream** on the sessions collection feeds the page over Server-Sent Events, which is
  what the "Live" badge means.

### REM, the harness that sleeps (`rem/`)

| Collection | Holds | Atlas feature |
| --- | --- | --- |
| `episodes` | raw tool calls, observations, corrections, demonstrations | `autoEmbed` (voyage-4) on `summary`; TTL on `expireAt` once consolidated |
| `memories` | consolidated facts with provenance links to their episodes | vector and text search, fused with `$rankFusion` |
| `skills` | procedures with a test, required scopes and approval status | unique `name`; vector and text search |
| `harnesses` | immutable genome versions with a parent pointer, diff and fitness | lineage queries |
| `edits` | proposals with predictions and outcomes | hybrid search ("have we tried this before?"); the track record is an aggregation |
| `checkpoints` | per-run state | unique `runId`; one transaction with `effects` |
| `effects` | the effects ledger | unique `effectKey`: a retry hits error 11000 instead of a second send |
| `connections` | token state and granted scopes | a change stream resumes runs paused for authorization |
| `asks` | permission requests and decisions | unique `dedupeKey`, so a run asks once |
| `metrics` | per-day metrics | time-series collection |

`rem/db/schema.js` defines the indexes and the search definitions. On the event cluster all eight `autoEmbed` indexes
reached READY and hybrid recall ran as `$rankFusion` (`docs/DEMO-NUMBERS-ATLAS.md`).

### Durable harness (`server/harness/`)

A job queue on MongoDB: idempotent enqueue, atomic claims with `findOneAndUpdate`, renewable leases and fencing tokens,
so a worker whose lease expired cannot overwrite a newer worker's writes. Each run saves checkpoints and receipts.

### Developer tooling

`.mcp.json` starts the MongoDB MCP server against the same `MONGODB_URI`, read-only unless `MDB_MCP_READ_ONLY=false`.
It was how the team confirmed that `$rankFusion`, Atlas Search and Vector Search work on the cluster.

## Atlas features, in one list

Vector Search, Atlas Search, `$rankFusion` hybrid search, `autoEmbed` with Voyage, change streams, multi-document
transactions, unique indexes, TTL indexes, time-series collections, and aggregation pipelines (`$setWindowFields`,
`$group`, `$merge`).

## The one-breath version

Atlas is the harness's memory and its source of truth. The harness itself is a versioned document, memory is
searchable with hybrid vector-plus-keyword search, side effects are exactly-once through a unique-index ledger with
transactions, and computer history becomes workflows through a single aggregation, with live updates from change
streams.

## Where a careful reader could push back

- Computer history embeds with a local 256-dimension hashing embedder unless `VOYAGE_API_KEY` is set. Only REM uses
  `autoEmbed` with Voyage.
- If the local API is unreachable, the hand-off card shows a bundled copy of an earlier analysis instead of querying
  Atlas, and labels it as such.
- REM's agent runs on a scripted model by default. The Atlas storage underneath it is real.

## The terms, in plain language

**Storage**

- *Cluster.* The set of servers Atlas runs for you. "M10" is its size tier.
- *Database* and *collection.* A named container, and a table inside it. A *document* is one record, stored as JSON;
  documents in the same collection may have different shapes, which suits a harness that changes shape as it evolves.
- *Connection string* (`MONGODB_URI`). The address plus credentials. It lives in `.env` and is never committed.

**Indexes and special collections**

- *Index.* A lookup structure that makes queries fast.
- *Unique index.* Refuses a second document with the same value. The effects ledger keys each side effect ("send this
  email for run 7, step 3") and a unique index on that key makes a retry fail instead of sending twice.
- *TTL index* ("time to live"). Deletes documents automatically once they reach a set age. Raw activity samples and
  consolidated episodes expire this way: forgetting is a feature.
- *Time-series collection.* Built for a stream of timestamped readings, stored compactly, with fast time-range queries.

**Queries**

- *Aggregation pipeline.* A query written as a series of steps, each reshaping the data for the next. `$group` buckets
  documents and computes totals, like a pivot table; `$setWindowFields` lets each document look at its neighbours
  ("what app came right before this one?"); `$merge` writes a pipeline's results into another collection.

**Search**

- *Embedding.* A list of numbers that represents the meaning of a text; similar meanings give similar numbers.
- *Vector Search.* Finds documents whose embeddings are closest to the query's, so it matches by meaning.
- *Atlas Search.* Keyword search with typo tolerance.
- *Hybrid search and `$rankFusion`.* Run both searches and merge the two ranked lists into one, so meaning matches
  and exact matches both surface.
- *`autoEmbed`.* Atlas computes the embedding itself whenever a document is saved, using a Voyage model.

**Reliability**

- *Transaction.* Several writes that all happen or none happen. A run's checkpoint and its ledger entry are written
  together.
- *Change stream.* A live feed of changes to a collection. It drives the "Live" badge and resumes paused runs.
- *Checkpoint.* A saved snapshot of where a task is, so any worker can continue it.
- *Lease and fencing token.* A worker claims a task for a limited time; the token stops a worker whose claim expired
  from writing over the worker that took over.
