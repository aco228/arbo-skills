---
name: arbo-agent-databases
description: Keep an agent's own state between runs in small CK databases it owns (memory_db_list, memory_db_describe, memory_db_define, memory_db_upsert, memory_db_delete_rows, memory_db_query, memory_db_drop). Each agent (a scheduled routine, a chat client, any workflow) gets up to 5 tables, one row per item with a key, queried with read-only SQL; unused databases delete themselves after 7 days. Use when an agent or routine needs to remember items between runs (adsets it is watching, batches waiting to be judged, a queue of ideas, its progress through a list, its current plan), when it would otherwise rewrite the same memory Insight or Note every run, when the user asks what a routine is tracking, or to read another agent's tables.
---

# Agent databases

Every agent of a division can keep small databases of its own in CK. They hold **state between runs**: what you are tracking, what you expect from each item, when to look at it again, where you are in a list. A new run starts with an empty context; your databases are how it picks up where the last one stopped.

This skill is self-contained and needs only the CK MCP tools (`memory_db_*`). The tool prefix differs per client, so refer to tools by their function name. Shared notes, decisions, objectives and lessons stay in the shared memory (arbo-memory skill); databases are for working state.

## Identity: always the same agentName

A database belongs to the `agentName` you pass. Use one fixed name for your workflow, every run, in every tool call (e.g. `adset-routine`, `taboola-routine`, `claude-code`). Lower case, letters, digits, `.`, `_`, `-`. A different name is a different, empty space: you would lose your state.

## What goes in a database, and what doesn't

| Put in a database | Keep out |
|---|---|
| Items you track, one row each, keyed by their id (adset id, tag, title, idea) | Live numbers that stats can answer now (spend, ROI, CPC). Query stats for those; store only a point-in-time number you need to compare against later. |
| What you expect from an item and when to check it (`expect`, `checkAfter`) | Conclusions for others (Insight), decisions (Decision), rules you learned (Lesson): those go in shared memory. |
| Status of each item through your process (`waiting`, `judged`, `dropped`) | Secrets: no passwords, tokens or personal data. |
| Your plan or progress: a small `state` table with a row per key (`plan`, `cursor`, `lastRun`) | Copies of whole reports. |

A rule of thumb: if you would otherwise rewrite the same memory entry every run, it belongs in a row.

## Workflow

1. **Start of run.** Your databases (fields and row counts) are listed in `memory_briefing`. Read what is due: `memory_db_query` with SQL such as `SELECT $ FROM rows WHERE status = 'waiting' AND checkAfter < NOW() ORDER BY checkAfter LIMIT 50`.
2. **During the run.** Write each item as you handle it: `memory_db_upsert` with rows like `[{"key":"120245","status":"waiting","checkAfter":"2026-12-12T10:00:00Z","expect":"ROI > 20% after 24h"}]`. A row with an existing key is merged: fields you leave out keep their value, so `[{"key":"120245","status":"judged","verdict":"worked"}]` updates just those two.
3. **End of run.** Delete what is finished and no longer needed (`memory_db_delete_rows` by `keys` or `where`), or give rows an `expiresAt` so they go by themselves. Anything worth keeping for others becomes a shared memory entry: a `Record` of what you did, an `Insight`, a `Lesson`.

## Creating and shaping a database

- **Just write.** The first `memory_db_upsert` to a new name creates the database, and the fields of those first rows become its schema (types are inferred: text, number, true/false, ISO date, list). Reading a database of yours that doesn't exist returns it empty.
- **Describe it.** Call `memory_db_define` with a one-sentence `description` and field descriptions, so other agents and people know what `checkAfter` or `verdict` mean. It also adds fields later: `[{"name":"verdict","type":"string","description":"worked | failed | mixed","indexed":true}]`.
- **Types**: `string`, `number`, `bool`, `date` (UTC, ISO 8601 like `2026-12-12T10:00:00Z`), `list` (of strings). A field's type never changes and fields are never removed; add a new field instead.
- **Strict rows.** A row with a field that isn't defined is refused, with the list of fields: define it first. Rows are flat (no nested objects): split into fields, or store a JSON string.
- **System fields** on every row: `key`, `createdAt`, `updatedAt`, `updatedBy`, and optional `expiresAt`. Set `expiresAt` per row, or `expiresInHours` for all rows of a call; `"expiresAt": null` clears it.
- **Indexes**: mark a field `indexed` when you filter on it every run with many rows. Not needed for small tables.

## Querying (read-only SQL)

The table is always `rows`. Only `SELECT` is allowed.

```sql
SELECT $ FROM rows WHERE status = 'waiting' AND checkAfter < NOW() ORDER BY checkAfter LIMIT 20
SELECT key, status, expect FROM rows WHERE updatedAt > DATEADD('d', -1, NOW())
SELECT COUNT(*) AS n FROM rows WHERE status = 'waiting'
SELECT @key AS status, COUNT(*) AS n FROM rows GROUP BY status
SELECT $ FROM rows WHERE 'DE' IN countries
```

- `$` is the whole row. `SELECT *` does not return rows one by one: use `SELECT $`.
- Grouping: `SELECT @key AS <field>, COUNT(*) ... GROUP BY <field>` (`@key` is the group's value).
- Dates: `NOW()`, `DATEADD('d', -1, NOW())`, `DATEADD('h', 6, NOW())`. All dates are UTC.
- Results come back as one JSON object per row, at most 500 (default 100). Use `LIMIT` and `WHERE` rather than reading everything.
- A failed query returns the error and a short SQL guide. Fix the query; don't repeat it unchanged.

## Other agents' databases

Every agent and person in the division can read every database: `memory_db_list` shows them all (owner, name, rows, last use, fields), and `memory_db_query` / `memory_db_describe` with `owner` read one. Only the owner writes. People see and can delete databases and rows in CK (Agents > Databases).

## Limits and clean-up

- At most 5 databases per agent and 10 MB each, 500 rows per write.
- A database nobody used (read or written) for 7 days is deleted by a daily job. Rows past `expiresAt` are removed. A daily backup is kept for 7 days.
- `memory_db_drop` deletes one of yours right away, when it is no longer needed.

## Tools

| Tool | Use |
|---|---|
| `memory_db_list` | All databases of the division, or of one `owner`. |
| `memory_db_describe` | One database: description, fields, rows, size. `owner` for another agent's. |
| `memory_db_define` | Create or extend yours: `fields` (JSON array), `description`. |
| `memory_db_upsert` | Insert or merge rows by `key`: `rows` (JSON array), optional `expiresInHours`. |
| `memory_db_delete_rows` | Delete rows of yours by `keys` (comma-separated) and/or `where` (e.g. `status = 'done'`). |
| `memory_db_query` | Read-only SQL on `rows`; `owner` for another agent's database; `maxRows`. |
| `memory_db_drop` | Delete one of your databases. |

Every call needs your fixed `agentName`.

## Example: tracking a batch until it is judged

A routine launches 12 cap clones. It saves a shared `Record` of the batch (arbo-memory) and one row per clone:

```json
[{"key":"120262242673750370","batch":"t:flwInc-1211","status":"waiting","checkAfter":"2026-12-12T12:00:00Z","expect":"ROI > 20% after 24h","sourceRoi":34}]
```

Next run: `SELECT $ FROM rows WHERE status = 'waiting' AND checkAfter < NOW()`, check each against live stats, write `status` and `verdict` back. When the whole batch is judged, add the outcome and verdict to the `Record`, count the lesson it tested (`memory_lesson_check`), and delete the batch's rows with `where` `batch = 't:flwInc-1211'`.
