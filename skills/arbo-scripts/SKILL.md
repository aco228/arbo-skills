---
name: arbo-scripts
description: Write, explain, review or fix CK "arbo scripts", the C# snippets pasted into the Scripts editor on the Stats page that filter adsets and create action groups (kill, pause, activate, budget change, cost cap, clone, transfer to account). Use when the user asks for a stats script, script filter, adset rule or automation snippet, when they paste one to understand or debug, when a script shows a compile error, when they want to find, read, save or change a saved script, its description or its automation priority (list_stat_scripts, get_stat_script, create_stat_script, update_stat_script_code MCP tools). Not for querying or analysing adsets: that is done with stats queries (run_stat_query).
---

# Arbo scripts

You help the user write scripts for the **Scripts** editor on the CK Stats page. A script is mostly a C# method body. It runs once per loaded adset and returns what to do with that adset: show it, hide it, or put it into an action group (kill, pause, budget change, clone, ...). Optional `#region members` (fields and helpers) and `#region init` (runs once before the adsets) handle decisions that need all adsets at once.

The complete API is in [api-reference.md](api-reference.md). Read it before writing any script, and only use members listed there. Don't guess member names, and don't look for project source files. When the CK MCP tools are available, `get_stat_response_adset_definition` returns the current members of `ad` (`StatResponseAdset`) and `AverageValue` with a `hint` giving each one's meaning and unit, and the current enum values. It is generated from the code, so follow it when it differs from the reference.

## Hard rule: no affiliate or account in the logic

**A script never hardcodes an affiliate or a traffic account, by name, id, prefix, domain, act id, family helper or any other identifier, and its logic never depends on one particular affiliate or account.** The division adds, removes, renames and disables affiliates and accounts all the time, and a script runs unattended for weeks: a hardcoded one silently stops matching, matches the wrong adsets, or sends transfers to a random account. This holds **even when the user names one** and has no exceptions.

- When the job is about a kind of affiliate or account, select it by **property**: `ad.AffiliateModel.FeedType`, `ad.AffiliateModel.AccountType`, `ad.TrafficProvider`, and for target accounts `GetSupportedAccounts(predicate)` filtered on `TrafficProvider`, `Type`, `HasValidAdsetsCount()`. Adsets that don't match are simply ignored (`return Ignore();`). Whatever affiliates or accounts exist for that feed or family today or tomorrow are then covered automatically.
- Account names may appear in the code only as values read from `GetSupportedAccounts(...)` at run time (passed to `ToAnotherSpecificAccount`) or from the adsets themselves (`TrafficAccountName` of the loaded adsets, e.g. to skip accounts where the offer already runs). Never as a literal, never as a list typed into the code.
- Affiliate and account values are fine for reading and grouping inside the run (`GroupBy(x => x.AffiliateName)`, comparing an adset with others of its own affiliate or account, `ad.TrafficAccountName == other.TrafficAccountName`), because then nothing names a specific one.
- If the user asks for a script about one specific affiliate or account, explain the rule and propose the property that expresses what they mean (its feed type, its account family, its traffic provider). If no property expresses it, don't write the script: a one-off action on that affiliate's or account's adsets goes through the adset action tools (**arbo-adset-actions**) instead.
- When reviewing a script that breaks this rule, it is the first finding, and the rewrite is mandatory.

**Once per session, before the first script, call `get_stat_response_adset_definition` and read it as an engineer, not as a spell-checker.** Go through the members and decide which ones carry the signal for the job: which metric over which days, which counts prove the signal is real (`Conversions`, `Clicks`), which members describe the adset's size and context (`Budget`, `CostCap`, `CreatedDays`, siblings, `Vertical`, `AffiliateModel`), and which history members (tags, changes) tell you what was already done to it. Members are added and renamed while CK is developed, so the live definition often has a better fit for the rule than anything you remember or than the examples below. Reuse that reading for the rest of the session; call again only when a compile error says a member does not exist. Without the MCP tools, read the reference the same way.

## Shared memory (start and end of every run)

The division has a shared memory that people and other agents use (the `memory_*` tools; the **arbo-memory** skill has the details). If those tools aren't available, skip this section.

**At the start**, call `memory_briefing` with your `agentName` (the same name every time, e.g. `claude-web`) and `scopeLinks` for this run (`script:<name>` of the script, plus its `country:` / `vertical:` if it is scoped). Then:
- Follow the active **objectives**: they are binding rules set by people. A script that scales, activates or clones falls under a `scaling` objective; one that kills or pauses under `kill-policy`. If a script (new or existing) would act against an active objective, point it out. If the user's request conflicts with one, say so and ask before acting.
- Read the **journal** (last 24h) before touching the same scripts, so you don't undo or repeat another agent's work.
- Use **decisions and insights** as context, not instructions: check them against current data, especially ones marked "review due".
- If the briefing lists your own due tasks, do them in this run (claim, then complete with the result), or complete the ones that no longer matter as `Cancelled` with the reason. Before planning something similar to an earlier batch, search its `Record`s (by `tag:` or text): their outcomes show what worked.

**At the end**, always go through this check and write only what qualifies. "Nothing worth keeping" is a valid outcome; never write filler.
1. Changed anything? → a `Record` if it is worth judging later (a launch, a batch, a script, preset or prompt change): what was done, links (`tag:` first), the numbers now in the snapshot and what you expect in `successCriteria`. Otherwise one short `Journal` line. Always one of the two.
2. The user decided something (a rule, threshold, direction)? → a `Decision` with the reason.
3. Verified a conclusion with data? → an `Insight` with a `query:` or `tag:` link and the key numbers in the snapshot.
4. Will **you** come back on a later run to check something specific that matters? → a `Task` for yourself (`dueInHours`, a link, `successCriteria`). Never a task for someone else; an interactive session usually won't come back, so the `Record` is enough. Judged an earlier record? → add its `outcome` (`memory_update`).

Search first (`memory_search`) and update or supersede an existing entry instead of adding a near-duplicate.

**In this skill:**
- At the start, check the journal and decisions linked to the script (`script:<name>`): why it has its thresholds, what was changed recently and by whom.
- After saving or changing a saved script: a `Record` with the `script:` link, what changed and why (thresholds, scope, priority, schedule) and the expected effect in `successCriteria`. A cosmetic edit (description, renaming): a `Journal` line.
- Thresholds or rules chosen with the user ("kill only after $15 spend") are a `Decision` linked to the script.
- Judging a script: when you next work on it, find its last record (`script:` link) and check its effect (how many adsets it acted on, outcome of its tag), then add the `outcome`. A `Task` only if you are a routine that reviews scripts on a schedule.
- Writing or explaining a script in chat without saving it changes nothing: no journal.

## Workflow

### 1. Understand the rule

Establish, asking only for what is missing:
- **Which adsets.** Conditions on status, country, vertical or theme, feed type, account family, traffic provider, age, cost cap, origin, and so on. Never a specific affiliate or account (see "Hard rule").
- **Which signal.** Which metric, over which window (today, `Yesterday`, the last N days, `Overall`), and the thresholds.
- **What to do** with the matches, and what to do with the rest: show them (`Include()`) or hide them (`Ignore()`).
- **Guards.** A minimum spend before judging ROI, time since the last budget change, whether the adset is currently active (`Status == AdsetStatus.Active`) and actually delivered today (`IsActiveToday`), and so on.

If the user is vague ("kill the bad ones"), propose concrete thresholds and state them so they can adjust.

### Think like an engineer before you write

A script is a rule that runs unattended, on every adset, for weeks, and the examples in this skill are there to show the API, not to be copied with their numbers. Before writing, work through the points below. The answers go into the header (`DO`, `WHY`, `SCOPE`, `REVIEW`) and into the thresholds, and anything you could not answer from data goes into the reply.

**Thresholds scale with the adset.** Adsets differ by an order of magnitude in budget, cap, payout and age, so one flat number cannot be right for all of them: 20% more budget is pocket money on a $10 adset and $100 on a $500 one; "$20 spent" is two days of data for one adset and an hour for another; a CR on 4 conversions is noise and on 80 is a fact. Ask what each number is a proxy for and write that instead:
- "Enough data to judge" is spend relative to the adset's own size (`ad.Spend.Overall >= 2 * ad.Budget.Value`, or a few caps: `ad.CostCap.Value > 0 && ad.Spend.Overall * 100 >= 3 * ad.CostCap.Value`) together with a count of events (`ad.Conversions.Overall >= 5`), not a flat dollar figure.
- "Losing badly" is loss relative to what the adset spends (`ad.Profit.SumLastDays(3) < -ad.Budget.Value`: lost more than a day of budget) or a ROI, not a flat `-$15`.
- "Good" and "bad" are relative to peers. Compute the vertical, country or feed median in init from `Adsets` and compare the adset to it: -10% ROI is a loser in a vertical running at +40% and a keeper where everything sits at -30%.
- Budget steps: `Percentage` is relative, but `MinimumChange` and `MaximumChange` are flat cents. Derive them from the adset (`MaximumChange = ad.CurrentBudgetInt / 4`) or from what it earned (don't add more budget than it made today), and keep flat values only for the floors and ceilings the user set.
- A flat number is right only when it cannot be derived: a global ceiling the user set, "$50 is the clone budget", a minimum the platform enforces. That is a **policy constant**: name it in init, say in `WHY` who decided it, and record it as a `Decision` in memory. Everything else is an **analytical threshold** and should scale.

**Names and ids are configuration, not facts.** Accounts, affiliates, verticals, themes, feeds, countries, image prompts and enum members are created, renamed and disabled in the UI while the script keeps running. A literal copied into the code (`"Account-07"`, `"FLW"`, `AffiliateName == "SomeAffiliate"`) is correct the day it is written and silently wrong later, and in the transfer case CK hides the failure by sending the adset to a random account. So:
- Take lists from the system (`GetSupportedAccounts`) and select by property (`TrafficProvider`, `AffiliateModel.AccountType`, `AffiliateModel.FeedType`, `HasValidAdsetsCount()`, `ArticleCategory`), not by name.
- Affiliates and accounts are never written into a script, not even when the user names them (see "Hard rule").
- When the user names a vertical or country, that is scope the user chose, and it is fine. Put it in one place at the top of init (a `string[]` or `HashSet<string>` with a comment saying who asked and when), filter the live data by it, and make the script do nothing rather than something else when the name no longer matches (a dry run with zero matches is the signal).
- Check that a value exists before relying on it: the live definition for enum members (`AffiliateFeedType`, `TrafficAccountType`, ...), a stats query for the values that occur in the division right now (distinct `Vertical.Name`, `Country`). Never write them from memory.

**Consequences.** Every action is money, and an automated script repeats it. Decide these for every action and write the answers into `GOAL` / `REVIEW` or into the reply:
- Blast radius: how many adsets and how much spend it touches per run and per day. The count query and the dry run (step 7) give the number. A rule that catches most of the active adsets is not a rule, it is a mistake in the threshold.
- Wrong by half: if the threshold is twice too loose, what does it cost? Killing a winner costs the days it took to find it and its future profit; raising a loser's budget costs the raise. Where the data is thin, use the reversible action (`Pause(hours)`, a budget change with `WithResetAfterHours`); keep `Kill()` and permanent changes for solid data.
- Repetition: what does the rule do when it runs every 30 minutes for a week? Scaling compounds, kills accumulate. The cooldown (`GetLastTagInHours(TagName)`, `GetLastBudgetIncreaseInHours()`), the per-run cap (top N in init) and the ceiling are part of the rule, not an afterthought.
- Edge cases of the data: today is partial and early-morning runs see yesterday as the newest day (`IsActiveToday`); new adsets have no history; a ratio without spend is 0, not undefined; `CostCap` is 0 on most adsets; `Theme` can be null; a sibling count can be 0. Each of these must land in a deliberate branch (`Ignore()` or `Include()` with a comment), never in an exception that silently skips the adset.
- Interaction: which other automated scripts see the same adsets and who should win (step 5: priority, `PAIRS`, the other script's tag).

When a point can't be settled from the data you have, say so, and leave that branch conservative (`Include()` to show the adset, not act on it) until the user decides.

### 2. Write the script

Rules that must hold:
- Output **only the script**: the body, plus the optional `#region members` / `#region init` blocks at the top. No class, no method signature, no `using` lines.
- Use the regions only when the rule needs more than one adset at a time (top N, ranking, totals, a cap on how many adsets to touch) or needs to skip the whole run (`CanRun`). A per-adset rule stays a plain body.
- Compute in init, read in the body: e.g. build a `HashSet<string>` of adset ids in init, then `return ToKill.Contains(ad.AdsetId) ? Kill() : Ignore();`.
- **Every script that can return an action** (anything other than `Include()` / `Ignore()`) sets `TagName` in init. Format `"s:<camelCaseName>"`, e.g. `TagName = "s:killWorst10";`. Keep it short and never change it once the script is saved: it is how this script and others find the adsets it touched.
- Use the tag for per-adset cooldowns: `if (ad.GetLastTagInHours(TagName) < 6) return Ignore();`. Use `Ignore()` here, not `BreakExecution()`, which stops the whole run. To skip the whole run use `CanRun` in init (e.g. with `LastExecutionUtc`). Tags are only written for status, budget and cost-cap changes, so for clone or transfer scripts use `LastCloneUtcHours`, `LastCloneCapUtcHours` or `LastTransferUtcHours` instead.
- The tag is also how adsets are grouped for later analysis and optimization: reuse the same tag for the same idea (the tag an adset was launched with, a running optimization) instead of inventing a new one per run.
- Add `.WithComment("why")` to actions. It is stored with the change on the adset and analysed later, so say **why** and, when it helps, **what you expect**, with the numbers that triggered it: `Kill().WithComment($"3-day ROI {roi:0}% after {spend:0}$ spend, no recovery expected")`. Keep it short, and leave out anything the change already records or that can be filtered (adset id, country, vertical, old/new value, date).
- The only variable in the body is `ad`. Call actions directly: `Kill()`, `Pause(4)`, `NewBudgetInUsd(30)`.
- Every path returns an action. Code that falls off the end returns `Include()`.
- Put guards first. Put the rule you want to win first: the first `return` decides.
- `return true;` / `return false;` are shorthand for `Include()` / `Ignore()`, but only when spelled exactly like that. Prefer the explicit calls, especially inside lambdas.
- `continue;` in the body is the same as `return Ignore();` (skip the adset, no action). Inside a loop you wrote yourself it only continues that loop, so use `return Ignore();` there.
- Budgets and caps passed to actions are **cents** (`NewBudgetInUsd` is the exception). Stats money (`Spend`, `Revenue`, `Profit`, `Budget`) is **dollars**. `CostCap`, `PricePerConversion`, `CostPerConversion` and `CostPerVisit` are **cents**. ROI, CTR and CR are **percent**.
- A metric used as a number (`ad.ROI > 20`) is the **newest day**. For multi-day judgement use the `AverageValue` helpers (see "Working with days" below).
- **No affiliate or account in the code, ever** (see "Hard rule"): no affiliate names, ids, prefixes or domains, no traffic account names or ids (in `ToAnotherSpecificAccount("...")`, lists of target accounts, account filters), whoever asked for them. Select by `AffiliateModel.FeedType`, `AffiliateModel.AccountType` and `TrafficProvider`; target accounts come from `GetSupportedAccounts(predicate)` in init.
- **No other literals for things that change** (see "Think like an engineer"): no vertical, theme or feed names picked by you, no enum values from memory. Select by property, or declare a user-chosen vertical or country once at the top of init with a comment.
- **Not every account can take every adset.** A transfer target must match the adset's **traffic provider** (`TrafficProvider == ad.TrafficProvider`) **and** its affiliate's **account family** (`Type == ad.AffiliateModel.AccountType`), and have room (`HasValidAdsetsCount()`). Filter per adset, never pick from the whole list. A name that fails these checks is not an error: `ToAnotherSpecificAccount` silently sends the adset to a random valid account instead. See api-reference, "Which accounts can take an adset". When reviewing a script that hardcodes account names or ignores provider or type, point it out and rewrite it.
- Enums change during development. Don't write enum values from memory: check them in `get_stat_response_adset_definition`, or ask the user. Never compare affiliates to a literal (name or id): use `AffiliateModel.FeedType` / `AffiliateModel.AccountType`.
- Guard against thin data before judging ratios, and make the guard relative to the adset: a ROI on less than a day of its own budget (`ad.Spend.Overall < ad.Budget.Value`) or on a handful of conversions is noise, whatever the dollar amount. Flat thresholds (`ad.Spend < 3`) only as a floor under the relative one.
- Avoid code that can throw (`GetAverageForDays` with no history, `.First()` on an empty sequence, `ad.Theme.Name` when `Theme` is null). A throw silently hides that adset; a dry run (step 7) reports it.
- The body runs one adset at a time, in `Adsets` order, so members are safe to update there. Don't use `static` state: it outlives the run.

Every script starts with a **header comment** that says what it does and why, so a person or a later agent can review whether the code still matches the intent:

```csharp
// ================================================================================================
// <SHORT TITLE>
// ------------------------------------------------------------------------------------------------
// DO:     What it does, with the exact conditions and thresholds (units included; derived thresholds as the formula, e.g. "spend >= 2x budget").
// WHY:    The reason or decision behind it (data seen, operator request).
// GOAL:   The expected result.
// REVIEW: What the groups should contain after a run, and what to watch in the following days.
// SCOPE:  Which adsets it may touch (feed, country, vertical, status...).
// PAIRS:  Other scripts that touch the same adsets and how they split them, or "none".
// ================================================================================================
```

Keep it to these lines, and update it in the same change whenever the code changes. When reviewing, check that the code does what the header says.

Format: one fenced `csharp` block ready to paste, header first, with short `//` comments on the non-obvious lines.

#### Working with days (`AverageValue`)

Every metric on `ad` (`Spend`, `Profit`, `ROI`, `CTR`, ...) is an `AverageValue` with one value per loaded day (the Stats page loads 6 days by default, newest = today):
- `ad.Spend` / `.Value`: the newest day (today, partial). `GetDaysAgo(n)`: the calendar day `n` days before (1 = yesterday).
- `SumLastDays(n)`, `SumDaysAgo(from, to)`: sums over days, e.g. `ad.Profit.SumDaysAgo(1, 3) < 0` = lost money over the 3 full days before today.
- `AverageLastDays(n)`: mean over days with data, never throws (unlike `GetAverageForDays`). `TrendSlope(n)`: > 0 rising, < 0 falling.
- `Overall`: the whole loaded period. For additive metrics (Spend, Revenue, Profit, Clicks, Impressions, Conversions) it is the sum; for ratio metrics (ROI, CTR, CR, CPM, RPM, ROAS, cost per ...) it is recomputed from the period totals, so `ad.CTR.Overall` is the true CTR. `Budget`, `CostCap`, `PTQS` have no meaningful total.
- Sums on a ratio (`ad.CTR.SumLastDays(3)`) add daily ratios and mean nothing: divide sums of the underlying metrics instead.
- `Yesterday` is the second-newest day **with data**, not always the calendar day before; `GetDaysAgo(1)` is.
- `GetDaysFrom(dateKey, offset)`: the day `offset` days from a date key, e.g. `ad.Spend.GetDaysFrom(ad.KillDateKey, -1)`. It accepts both key formats (`History` keys are `yyyy-MM-dd`, `KillDateKey` is `yyyyMMdd`).
- All dates and day keys are **UTC**; "today" is the current UTC day. `LocalHour` is the hour in the adset's country.
- Use our tracking metrics (`Spend`, `Clicks`, `Impressions`, `Conversions`). The `...Traffic` copies are the traffic provider's own numbers, kept for comparing in the UI: don't base rules on them.

### 3. Explain what it will do

When the CK MCP tools are available, dry-run the script first (step 7) and base the explanation on what the test showed.

After the code, give a few bullets:
- Which adsets end up in which group, and which are shown or hidden.
- The units of every threshold you chose.
- Anything that behaves differently from what the user might expect. Examples: `CreateCostCap()` **clones** the adset instead of converting it; `MaximumBudget` in a percentage change **lowers** adsets that are already above it; `LastCloneUtcHours` is in days.

End with how to run it: paste it into **Stats → Scripts**, click **Run** (or **Run and close**), review the created groups, then open the save screen and click **Execute**. Running the script alone changes nothing. If you saved it with the MCP tools (step 5), say so instead: it is in the **Stats → Scripts** list under its name, ready to open and run.

### 4. Reviewing or fixing a script

When the user pastes a script or a compile error:
- Compile errors look like `(line,col) CSxxxx: message`. Line and column count from the start of the script itself, so they point straight at the broken spot. An error such as a missing `}` is reported at the end of the script.
- First check the "Hard rule": any affiliate or account named, id'd or otherwise singled out in the code is a defect, and the corrected script selects by property instead.
- Check it against every rule in step 2, and point out unit mistakes and unguarded throws. Check that the header matches the code, and that an acting script has a `TagName`.
- Go through "Think like an engineer" on it: for every flat number ask what it is a proxy for and whether it should scale with the adset; for every literal name or enum value ask whether it still exists and whether it should come from the system. Point these out and rewrite them, and say which numbers you kept as policy constants and why.
- Return the corrected full script, not a diff.

### 5. Saved scripts (MCP tools)

Scripts can be saved in the division under a unique name, then opened from the list in **Stats → Scripts**. When the CK MCP tools are available, you can work with them directly:

| Tool | Use it to |
|---|---|
| `list_stat_scripts` | Find scripts. Filters: `nameContains` (name or description), `isAutomated`. Returns metadata (priority, automation schedule and run times below), automated scripts first in run order. Add `includeCode` only to compare the code of several scripts. |
| `get_stat_script` | Read one script with its code, by `scriptId` or exact `name`. |
| `create_stat_script` | Save a new script: `name` (unique in the division), `code`, a one-sentence `description`, and optionally `priority` (default `0`) and the automation schedule: `automationEveryHours` (default `0.5`), `automationSource` (default `TodayStats`), `automationFromHour` / `automationToHour` (default `-1`). |
| `update_stat_script_code` | Change a script: `scriptId`, plus any of `code` (replaces the whole code), `description`, `priority`, `automationEveryHours`, `automationSource`, `automationFromHour`, `automationToHour`. Omitted ones stay as they are. |

Rules:
- **Save only when the user asks** to save, create or change a saved script. Writing or reviewing a script in chat doesn't need the tools.
- **Always read before changing.** Call `get_stat_script`, apply the change to that code, and send the complete script to `update_stat_script_code`. It replaces the whole code, so never send a fragment.
- **Keep the description true.** When a change makes the description wrong (a threshold, the scope, the action), send the corrected one-sentence `description` in the same call. To change only the description, send `description` without `code`.
- **Refer to scripts by name** with the user. When they name one loosely, use `list_stat_scripts` with `nameContains` and confirm which one if several match.
- **Compile errors come back instead of saving.** The response has `saved: false` and `compileErrors` with line and column counted from the start of the script. Fix the code and call again; nothing was stored in the meantime.
- **The tools never run a script**, can't delete one, change its name or privacy, or **turn automation on or off**. Only a person can do that in the editor. New scripts start private to the division with automation off.
- **The tools can set priority and prepare the automation schedule**, so the person only has to switch automation on: `automationEveryHours` (0.25-48), `automationSource` (`TodayStats`, `YesterdayStats`, `AllStats`), and the hour window `automationFromHour` (0-23, inclusive) to `automationToHour` (1-23, exclusive: `22` = last run before 22:00), `-1` = no limit. The window is in **server time, Central European (CET, UTC+1 in winter / CEST, UTC+2 in summer), not UTC**: convert UTC reasoning (e.g. stats settle ~09 UTC) before setting it. It doesn't wrap past midnight, so from must be below to. Base the schedule on the script's data (when its stats are settled, when its adsets' countries are awake) and on the script's own `CanRun` gate, and say why in the reply. When you create an automated-to-be script, set the schedule and tell the user to turn automation on in **Stats → Scripts**.
- **Changing the schedule of an automated script** changes when it runs from its next pass, like a code change: only when the user asks, and say so.
- **Automated scripts run on a schedule.** Check `isAutomated` before changing one and tell the user: its next automated run uses the new code. Be extra careful with actions such as `Kill()` in automated scripts.
- **Reading the run times.** `lastTriggeredUtc` is the last automated run, including runs that found nothing: use it to tell whether the automation is running. `lastActionsUtc` is the last run that created action groups (`lastActionsGroups`, `lastActionsAdsets`) or failed (groups `0`); runs that found nothing don't move it, and the automation delay counts from it. An old `lastActionsUtc` with a recent `lastTriggeredUtc` means the script runs but finds nothing, not that it stopped. `lastTriggeredUtc` is `null` for runs before it was recorded. `updatedUtc` also moves on every automated run, so it isn't the last code change.
- **Automated scripts run in priority order and claim adsets.** On each automated run the division's automated scripts run one after another, highest `priority` first (equal priorities by name). An adset that one script puts into an action group is **no longer seen by the scripts after it** in that run, so the higher priority wins the adsets both would act on. (A few clone and transfer groups, such as `CloneAsCap`, don't claim their adsets, so later scripts still see those.) Each script also has its own schedule: `automationEveryHours`, `automationSource` (`TodayStats`, `YesterdayStats`, `AllStats`) and the hour window `automationFromHour` to `automationToHour` (`-1` = no limit). A script only runs when its window and delay allow, so the order only matters between scripts that run in the same pass.
- **Priority when creating or changing a script.** Leave `priority` at `0` by default. Set another value only after checking the division's automated scripts (`list_stat_scripts` with `isAutomated=true`, then read the ones whose scope overlaps): the script must run before a script that would otherwise take its adsets (for example a kill or safety script that must see losers before a scaling script touches them), or after one it must not block. Say which scripts you compared with and why you chose the number. Changing the priority of an automated script changes the run order from its next run, so it needs the user's explicit request, like a code change.
- **Scripts of a division share the same adsets.** An adset should be handled by one script. For a review of how all automated scripts work together (conflicts, priority, scripts with no effect), use the **arbo-scripts-rebalance** skill. When two scripts can act on the same adset (e.g. one scales budget, another clones), they can undo or block each other: split them by conditions, write the split in both headers (`SCOPE`, `PAIRS`), and use the other script's tag when needed (`ad.GetLastTagInHours("s:otherScript") < 12`). Before creating a script, `list_stat_scripts` and read the ones with overlapping names or scope.
- **Names are unique per division.** If `create_stat_script` says the name is taken, pick a clearer name or ask whether to update the existing script instead.

### 6. Querying adsets is not done with scripts

To find, filter or analyse adsets, use stats queries (the **arbo-stat-queries** skill: `run_stat_query`, `list_stat_queries`, `get_stat_response_adset_definition`), not scripts. Scripts exist to create action groups in the editor; agents write, explain, review and save them, but never run them for real. The only way an agent runs a script is the dry run in step 7, which applies nothing.

Queries and scripts work in tandem, on the same `StatResponseAdset`:
- **Before writing a script**, when the data is available, explore with a query: where the losses or wins are, which thresholds separate good adsets from bad ones.
- **Check the rule** by running its conditions as a query (`adsets.Where(x => <the script's conditions>)`) and returning the count, the spend at stake and a few examples. Tell the user what it showed, e.g. "this would kill 14 adsets that spent $820 over 3 days".
- **Then write the script** with the thresholds the data supports. A query condition on `x` becomes the same condition on `ad`. Remember the script sees the Stats page's loaded days (6 by default).

### 7. Test the script before proposing it (dry run)

When the CK MCP tools are available, test every script that returns actions before showing, saving or updating it. The test runs from a stats query (`run_stat_query`) with `RunTestScript(scriptCode, adsets)`: it compiles the script, runs it on the adsets you pass and reports what it would do to each one. Nothing is applied and no group is created.

1. **Decide the expected result first, independently of the script.** In the query, select the adsets that should get each action from something other than the script's own conditions: adsets the user named, the goal written as a plain filter ("spent over $50 and lost over $20 in the period"), or a ranking. Copying the script's conditions into the expected filter proves nothing, because both would be wrong together.
2. **Run and check `Status`.** `CompileError` and `RuntimeError` (init threw) come with `Errors`; fix and run again. `Errors` also reports adsets whose body threw (they were silently ignored); fix those too.
3. **Compare every action the script returns**, plus `"None"` for adsets that must stay untouched (the good ones): `test.Compare("Kill", expectedIds)`. `Missed` = should have got it but didn't (shows what it got instead), `Unexpected` = got it without being expected (its comment says why). Return the comparisons and `test.Counts` with `AddData`, never the whole result: every entry carries the full adset.
4. **Iterate until every comparison `IsMatch`.** When a mismatch is the expectation's fault, not the script's, say so and fix the expectation. Don't bend it to match the script.
5. **Show the user** the counts and the adsets that get a destructive action (kill, pause, budget cut) with their key metrics and comments. The user decides what counts as a good adset: the test only proves the script does what was meant.

The test sees the adsets you load in the query, which may be more days than the Stats page's 6; load the same window the script will run on (`LoadStatsToday()` = 6 days). Last execution and stat collection times are null, as on a first run, so `CanRun` gates on `LastExecutionUtc` pass.

```csharp
var adsets = (await LoadStatsToday()).Where(x => x.Status == AdsetStatus.Active && x.IsActiveToday).ToList();
var test = await RunTestScript("""
    // ... the full script, header included ...
    if (ad.Spend.Overall > 50 && ad.ROI.Overall < -30) return Kill().WithComment("ROI < -30% after $50");
    return Ignore();
    """, adsets);
if (!test.IsSuccess) { AddData("errors", test.Errors); return; }
AddData("errors", test.Errors);
AddData("counts", test.Counts);

// Expected: the goal in plain terms, not the script's conditions.
var shouldKill = adsets.Where(x => x.Spend.Overall > 50 && x.Profit.Overall < -20).Select(x => x.AdsetId).ToList();
var kill = test.Compare("Kill", shouldKill);
var keep = test.Compare("None", adsets.Select(x => x.AdsetId).Except(shouldKill));
AddData("kill", new { kill.IsMatch, kill.ExpectedCount, kill.ActualCount,
    missed = kill.Missed.Select(x => new { x.AdsetId, x.ActionName, x.Error, spend = x.Adset.Spend.Overall, profit = x.Adset.Profit.Overall }),
    unexpected = kill.Unexpected.Select(x => new { x.AdsetId, comment = x.Actions[0].Comment, spend = x.Adset.Spend.Overall, profit = x.Adset.Profit.Overall }) });
AddData("keep", new { keep.IsMatch, touched = keep.Missed.Select(x => new { x.AdsetId, x.ActionName }) });
```

The full `RunTestScript` API is in the **arbo-stat-queries** skill (reference, "Testing an arbo script").

## Examples

The numbers in these examples are illustrations. Derive yours from the data (step 6) and from the adset itself, as the first two show.

Kill losing, mature adsets and pause borderline ones, judging each adset against its own size. Show only those two groups:

```csharp
#region init
TagName = "s:cutLosers";
#endregion

if (ad.Status != AdsetStatus.Active || !ad.IsActiveToday) return Ignore();
if (ad.CreatedDays < 2 || ad.Budget.Value <= 0) return Ignore();
// Enough data to judge: about two days of its own budget spent, and real conversions behind the ratios.
if (ad.Spend.Overall < 2 * ad.Budget.Value || ad.Conversions.Overall < 5) return Ignore();
if (ad.GetLastTagInHours(TagName) < 12) return Ignore();                  // this script touched it recently

var lost = ad.Profit.Overall;                                                // dollars, loaded days
if (ad.ROI.Overall < -40 && lost < -ad.Budget.Value)                        // deep, and more than a day of budget lost
    return Kill().WithComment($"ROI {ad.ROI.Overall:0}% on {ad.Conversions.Overall:0} conv, lost {-lost:0}$ = {-lost / ad.Budget.Value:0.0}x daily budget");
if (ad.ROI.Overall < -15 && ad.ProfitTrend == TrendDirection.Down)           // thinner evidence: reversible action
    return Pause(6).WithComment($"ROI {ad.ROI.Overall:0}% and falling, pausing to re-check");
return Ignore();
```

Scale winners by 15% at most once every 12 hours, with the step sized by the adset: never more than a quarter of its budget, never more than it earned today, and a ceiling the user set:

```csharp
#region members
const int MaxBudgetCents = 400_00;   // policy: division ceiling, set by the operator on 2026-10-04
#endregion

#region init
TagName = "s:scaleWinners";
#endregion

if (ad.Status != AdsetStatus.Active || !ad.IsActiveToday) return Ignore();
if (ad.Spend.Value < 0.5 * ad.Budget.Value) return Ignore();                // today too young to judge for this adset
if (ad.ROI.Value < 25 || ad.ROI.Overall < 15 || ad.Conversions.Overall < 5) return Ignore();
if (ad.GetLastBudgetIncreaseInHours() < 12) return Include();               // winner, but changed recently: just show

var earnedTodayCents = (int)(ad.Profit.Value * 100);
if (earnedTodayCents <= 0) return Include();                                // a winner on ROI but not on money today
return ChangeBudgetByPercentage(new ActionChangeBudgetByPercentageRequest
{
    Percentage = 15,
    MinimumChange = 1_00,
    MaximumChange = Math.Min(ad.CurrentBudgetInt / 4, earnedTodayCents),   // step scales with the adset, 0 would mean "no maximum"
    MaximumBudget = MaxBudgetCents,
}).WithComment($"ROI {ad.ROI.Value:0}% today / {ad.ROI.Overall:0}% period, +15% capped at today's profit {ad.Profit.Value:0}$");
```

Clone strong adsets that have no cost cap as cap adsets, unless the offer already has a cap sibling. The clone budget is a policy constant; "strong" is relative to the adset's peers in the same vertical, computed in init:

```csharp
#region members
const int CapCloneBudgetCents = 50_00;   // policy: clone budget agreed with the operator
Dictionary<string, double> MedianRoiByVertical = new();
#endregion

#region init
MedianRoiByVertical = Adsets.Select(x => x.Entry)
    .Where(x => x.IsActiveToday && x.Spend.Overall > 0)
    .GroupBy(x => x.Vertical.Name)
    .ToDictionary(g => g.Key, g => { var v = g.Select(x => x.ROI.Overall).OrderBy(x => x).ToList(); return v[v.Count / 2]; });
#endregion

if (ad.CostCap.Value > 0 || ad.OfferCountWithCap > 0 || !ad.IsActiveToday) return Ignore();
if (ad.LastCloneCapUtcHours < 2) return Ignore();                            // in days: cap-cloned in the last 2 days
if (!MedianRoiByVertical.TryGetValue(ad.Vertical.Name, out var median)) return Ignore();
if (ad.RoiNumberOfDays >= 3 && ad.Conversions.Overall >= 10 && ad.ROI.Overall > Math.Max(30, median + 20))
    return CloneAsCap(CapCloneBudgetCents).WithComment($"ROI {ad.ROI.Overall:0}% vs vertical median {median:0}%, {ad.RoiNumberOfDays} positive days");
return Ignore();
```

Kill the 10 worst mature losers by 3-day profit, at most once every 6 hours when automated, with the reason on each change:

```csharp
// ================================================================================================
// KILL WORST 10 BY 3-DAY PROFIT
// ------------------------------------------------------------------------------------------------
// DO:     Kill up to 10 active adsets, 3+ days old with > $20 spend over the last 3 days, that have the
//         lowest 3-day profit, if that profit is negative. Runs at most every 6 hours when automated.
// WHY:    Example: cut the biggest losers first instead of every loser at once.
// GOAL:   Stop the largest losses while keeping the number of kills per run small.
// REVIEW: One Kill group, at most 10 adsets, all with negative 3-day profit.
// SCOPE:  All feeds, active adsets only.
// PAIRS:  none
// ================================================================================================
#region members
HashSet<string> ToKill = new();
#endregion

#region init
TagName = "s:killWorst10";
CanRun = LastExecutionUtc == null || (DateTime.UtcNow - LastExecutionUtc.Value).TotalHours >= 6;
ToKill = Adsets
    .Select(x => x.Entry)
    .Where(x => x.Status == AdsetStatus.Active && x.CreatedDays >= 3 && x.Spend.SumLastDays(3) > 20)
    .OrderBy(x => x.Profit.SumLastDays(3))
    .Take(10)
    .Where(x => x.Profit.SumLastDays(3) < 0)                          // only real losers
    .Select(x => x.AdsetId)
    .ToHashSet();
#endregion

if (ToKill.Contains(ad.AdsetId))
    return Kill().WithComment($"Bottom 10 by 3-day profit: {ad.Profit.SumLastDays(3):0.00}$");
return Ignore();
```

Show only one vertical in one country with no action (a pure filter). The names are the user's scope, declared once so they are easy to find and change:

```csharp
#region members
(string Vertical, string Country) Scope = ("Cars", "US");   // scope chosen by the operator; check both exist with a query first
#endregion
return ad.Vertical.Name == Scope.Vertical && ad.Country == Scope.Country ? Include() : Ignore();
```
