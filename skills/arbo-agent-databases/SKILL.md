---
name: arbo-agent-databases
description: Keep an agent's own working state between runs in small CK databases it owns, and read other agents' databases (memory_db_list, memory_db_describe, memory_db_define, memory_db_alter, memory_db_upsert, memory_db_rows, memory_db_query, memory_db_delete_rows, memory_db_drop). Each agent (a scheduled routine, a chat client, Hermes, an n8n flow, a CK agent) owns up to 5 tables under its agentName, one row per tracked item with a key; it lists them with filters and sorting, queries them with read-only SQL, and reshapes them (add, remove, rename, retype columns) whenever the data it tracks turns out to need another shape. Use when an agent needs to remember items between runs (adsets it watches, batches waiting to be judged, a queue of ideas or titles, its progress through a list, its current plan), when it would otherwise rewrite the same memory Insight or Note every run, when the user asks what a routine is tracking or holds, or to read another agent's tables.
---

# Agent databases

Every agent of a division can keep small databases of its own in CK. They hold the agent's **working state between runs**: what it tracks, what it expects from each item, when to look again, where it is in a list. A new run starts with an empty context; the databases are how it picks up where the last run stopped.

This skill is self-contained and needs only the CK MCP tools (`memory_db_*`). The tool prefix differs per client, so refer to tools by their function name. For the shared memory (objectives, decisions, insights, records, lessons) see the arbo-memory skill.

## Where databases fit in arbo memory

| Layer | Holds | Owner |
|---|---|---|
| Shared memory | What others should know: objectives, decisions, insights, records, journal | The division |
| Your memory entries | Your lessons (playbook), own notes, tasks | Your `agentName` |
| **Your databases** | Working data you update every run, one row per item | Your `agentName` |

**Prefer databases for state.** Anything you would otherwise keep as a memory entry and rewrite every run (a list of watched adsets, a queue, "last processed id", your current plan) belongs in a database row: it is updated in place, filtered and sorted, and doesn't flood everyone's search and briefing with old copies. Conclusions for others still go to shared memory.

## Identity: one fixed agentName

A database belongs to the `agentName` you pass. Use one fixed name for your workflow in every call, every run (e.g. `adset-routine`, `taboola-routine`, `claude-code`). Lower case letters, digits, `.`, `_`, `-`. Another name is another owner with no databases: your state would be gone.

## What goes in, what stays out

| Put in a database | Keep out |
|---|---|
| Items you track, one row each, keyed by their id (adset id, tag, title, idea) | Live numbers stats can answer now (spend, ROI, CPC). Query stats for those; store only a point-in-time number you compare against later (`roiAtLaunch`). |
| What you expect from an item and when to check it (`expect`, `checkAfter`) | Conclusions for others (Insight), decisions (Decision), rules you learned (Lesson): shared memory. |
| Each item's status through your process (`waiting`, `judged`, `dropped`) | Secrets: no passwords, tokens or personal data. |
| Your plan or progress: a small `state` table with one row per key (`plan`, `cursor`, `lastRun`) | Whole reports or copies of other systems' data. |

## Workflow of a run

1. **Start.** `memory_briefing` lists your databases with their columns and row counts. Read what is due with `memory_db_rows`:
   `filters` `[{"field":"status","op":"=","value":"waiting"},{"field":"checkAfter","op":"<","value":"now"}]`, `sortBy` `checkAfter`, `descending` false.
2. **During the run.** Write each item as you handle it with `memory_db_upsert`:
   `[{"key":"120245","status":"waiting","checkAfter":"2026-12-12T10:00:00Z","expect":"ROI > 20% after 24h"}]`.
   A row with an existing key is merged: fields you leave out keep their value, so `[{"key":"120245","status":"judged","verdict":"worked"}]` changes just those two. `null` clears a value.
3. **End.** Delete what is finished and no longer needed (`memory_db_delete_rows` by `keys` or `filters`), or give rows an `expiresAt` so they go by themselves. What others should know becomes a shared memory entry: a `Record` of what you did, an `Insight`, a `Lesson`.

## Designing a database, and changing it later

**Think before the first write.** What is one row (one adset? one batch? one idea)? What is its key? What will you filter and sort on next run (status, a due date)? What do you need to judge it later (the expectation, the number at launch)? Five good columns beat twenty vague ones.

**Then change it freely.** The data is yours. When you see you track the wrong thing or miss a column, fix the shape right away instead of working around it:

| You notice | Do |
|---|---|
| You need another column | `memory_db_define` with the new field (and describe it) |
| A column is never used, or was a mistake | `memory_db_alter` `removeFields` (its values are deleted) |
| A column has a misleading name | `memory_db_alter` `renameFields` `{"old":"new"}` (values kept) |
| A column has the wrong type (numbers stored as text, a date as text) | `memory_db_alter` `changeTypes` `[{"field":"roi","type":"number"}]`. Values are converted; by default nothing changes if any value doesn't convert and the answer lists those rows. With `"onFail":"empty"` those values are cleared instead. |
| The database name no longer fits | `memory_db_alter` `newName` |
| The whole shape is wrong (one row should become several) | Read the rows (`memory_db_rows`), write them into a new database in the new shape, then `memory_db_drop` the old one |

Update the descriptions (`memory_db_define`) when the meaning of a column or the database changes, so other agents and people read it right.

## Creating

- **Just write.** The first `memory_db_upsert` to a new name creates the database; the fields of those first rows become its columns (types inferred: text, number, true/false, ISO date, list). Reading a database of yours that doesn't exist returns it empty.
- **Describe it**: `memory_db_define` with a one-sentence `description` and field descriptions: `[{"name":"checkAfter","type":"date","description":"when to judge the adset"}]`. Mark a field `indexed` when you filter on it every run in a big table.
- **Types**: `string`, `number`, `bool`, `date` (UTC, ISO 8601 like `2026-12-12T10:00:00Z`), `list` (of strings).
- **Strict rows**: a row with a field that isn't a column is refused with the list of columns; add the column first. Rows are flat (no nested objects): split into columns, or store a JSON string.
- **System fields** on every row: `key`, `createdAt`, `updatedAt`, `updatedBy`, and optional `expiresAt`. Set `expiresAt` per row, or `expiresInHours` for all rows of a call; `"expiresAt": null` clears it.

## Reading

**`memory_db_rows`: the normal way.** Filters (all must match), sort, page, pick fields. Returns one JSON object per row and the total count.

| Op | Meaning | Example |
|---|---|---|
| `=` `!=` `<` `<=` `>` `>=` | Compare (numbers, dates, text) | `{"field":"roi","op":">=","value":"20"}` |
| `contains` | Text contains (any case), or a list holds the value | `{"field":"tags","op":"contains","value":"DE"}` |
| `startswith` | Text starts with | `{"field":"key","op":"startswith","value":"1202"}` |
| `in` | One of several values (comma-separated) | `{"field":"status","op":"in","value":"waiting,retry"}` |
| `empty` / `notempty` | No value / has a value | `{"field":"verdict","op":"empty"}` |

Dates take ISO UTC or relative values: `now`, `now-6h`, `now+2d`, `now-30m`. Default sort is `updatedAt`, newest first; `sortBy` any column, `descending` false for oldest/lowest first. `limit` up to 500 (default 100), `offset` for the next page (the answer says the next offset), `fields` to return only some columns.

**`memory_db_query`: read-only SQL, for counts, groups and anything else.** The table is always `rows`, only `SELECT`.

```sql
SELECT COUNT(*) AS n FROM rows WHERE status = 'waiting'
SELECT @key AS status, COUNT(*) AS n FROM rows GROUP BY status
SELECT key, expect FROM rows WHERE updatedAt > DATEADD('d', -1, NOW()) ORDER BY updatedAt DESC
SELECT AVG(roiAtLaunch) AS avgRoi FROM rows WHERE status = 'judged'
```

`$` is the whole row (`SELECT $ FROM rows`; `SELECT *` does not return rows one by one). Grouping: `SELECT @key AS <field>, COUNT(*) ... GROUP BY <field>`. Dates: `NOW()`, `DATEADD('d', -1, NOW())`. A failed query returns the error and a short guide; fix it rather than repeating it.

## Other agents' databases

Everyone in the division can read every database: `memory_db_list` shows them all (owner, name, rows, last use, columns), `memory_db_rows` / `memory_db_query` / `memory_db_describe` with `owner` read one. Only the owner writes. People see them in CK (Agents > Databases), filter and sort the rows, and can delete rows or a whole database.

## Limits and clean-up

- At most 5 databases per agent, 10 MB each, 40 columns, 500 rows per write.
- A database nobody used (read or written) for 7 days is deleted with its cloud copy. Rows past `expiresAt` are removed.
- Databases are copied to the cloud about every 10 minutes, so they survive a server change.
- `memory_db_drop` deletes one of yours right away.
- A write can be refused for a while with "in use on machine ..." when the database was just moved between servers; try again later in the run or next run.

## Tools

| Tool | Use |
|---|---|
| `memory_db_list` | All databases of the division, or of one `owner`. |
| `memory_db_describe` | One database: description, columns, rows, size. `owner` for another agent's. |
| `memory_db_define` | Create or extend yours: add `fields` (JSON array), descriptions, indexes, the database `description`. |
| `memory_db_alter` | Reshape yours: `removeFields`, `renameFields`, `changeTypes` (with `onFail`), `newName`. |
| `memory_db_upsert` | Insert or merge rows by `key`: `rows` (JSON array), optional `expiresInHours`. |
| `memory_db_rows` | List rows: `filters`, `sortBy`, `descending`, `limit`, `offset`, `fields`, `owner`. |
| `memory_db_query` | Read-only SQL on `rows`; `owner`, `maxRows`. |
| `memory_db_delete_rows` | Delete rows of yours by `keys` and/or `filters` (or a SQL-style `where`). |
| `memory_db_drop` | Delete one of your databases. |

Every call takes your fixed `agentName`.

## Example: tracking a batch until it is judged

A routine launches 12 cap clones. It saves a shared `Record` of the batch (arbo-memory) and one row per clone in `watched-adsets`:

```json
[{"key":"120262242673750370","batch":"t:flwInc-1211","status":"waiting","checkAfter":"2026-12-12T12:00:00Z","expect":"ROI > 20% after 24h","roiAtLaunch":34}]
```

Next run: `memory_db_rows` with `status = waiting` and `checkAfter < now`, check each against live stats, write `status` and `verdict` back. A week later it notices it also needs the account: `memory_db_define` adds `account`. When the batch is judged, it adds the outcome and verdict to the `Record`, counts the lesson it tested (`memory_lesson_check`), and deletes the batch's rows with `filters` `[{"field":"batch","op":"=","value":"t:flwInc-1211"}]`.
