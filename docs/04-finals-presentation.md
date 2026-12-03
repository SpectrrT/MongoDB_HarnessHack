# The finals presentation (MongoDB.local NYC, September 30, 2026)

Main stage, 4:30–5:00 PM: three minutes to present and three minutes of Q&A in front of the judges (Joseph Morais,
MongoDB; Louis Vichy, OpenRouter; Brooke Jamieson, AWS; Vin Sachidananda, Radical Ventures; Dan Zakon, Tenex;
Andrey Sibirev, Vercel), scored on technical demo 35%, implementation difficulty 30%, impact 20%, creativity 15%.
The round-one demo script for the judging rooms on September 26 is `DEMO-SCRIPT.txt`.

## Structure

1. **Floyd, about 55 s.** Who we are; the context-selection idea: a small scoring model decides which context lines
   stay, so the agent gets better answers at a fraction of the tokens, with the measured comparisons on the homepage.
2. **Floyd, about 45 s.** The product: computer history, suggestive rather than reactive, "an intern that is genuinely
   helpful", the more you use it the better it gets.
3. **Tensae, about 30 s.** MongoDB (below).
4. **Floyd, about 25 s.** The MongoDB-engineer example: a slow aggregation, recognized, suggested, fixed with full
   context; frontier models through OpenRouter.

## Tensae: how Offload uses MongoDB

> Offload is built on MongoDB Atlas, and Atlas is Offload's memory.
>
> Everything Offload sees on your computer streams into a time-series collection. A single aggregation pipeline turns
> it into the sessions and routines Offload uses to suggest work.
>
> The harness itself is stored as a versioned document, so every time Offload improves itself, we can see exactly what
> changed. Search combines vector and keyword results with rank fusion, and every action runs through a ledger with a
> unique index.
>
> In simple terms, Offload remembers what matters, and never sends the same email twice.

Delivery notes: stress "Offload's memory", "exactly what changed" and "never sends the same email twice"; say "rank
fusion"; if short on time, cut the rank-fusion sentence first.

## Q&A answers prepared

- **Why a time-series collection?** The collector writes a reading every few seconds, and time-series collections are
  built for exactly that. A TTL index deletes the raw data after it has been turned into sessions.
- **Why MongoDB and not Postgres?** The harness changes shape as it evolves, so a flexible document fits it. Search,
  aggregation and live change streams all happen in one database.
- **Is that all real?** The Atlas side is real and running on the team's cluster. The history shown is a seeded sample
  week, and the agent's model is scripted by default for a reliable demo.
- **Why does the ledger matter?** An agent working for hours or days will crash and retry at some point. Without the
  ledger, a retry means duplicate emails or duplicate charges. With it, retries are safe.
- **What does Atlas actually do here?** `mongodb-atlas-usage.md` has the full list and a plain-language glossary.
- **How do you stop reward hacking?** The gym, its fixtures and its checkers are read-only to the proposer, every edit
  carries a prediction that is checked against the outcome, and a held-out split with a no-regression gate decides
  what ships.
