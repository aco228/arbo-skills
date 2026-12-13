# Queries for image prompt rotation

All queries run with `run_stat_query` (the **arbo-stat-queries** skill has the full API). Set the variables at the top.
Before the first query of a session, read `get_stat_response_adset_definition` once: fields get added and renamed.

Notes that apply to all of them:
- **Scope key** = `x.Theme?.Name ?? x.Vertical?.Name`. That is the pool a prompt competes in: an ad with a theme only uses its theme's prompts (plus defaults), an ad without theme only its vertical's.
- `x.ImagePromptName` is the prompt the adset's image was made with. `null` = no prompt name stored (old ads, or ads made before prompts were named). Leave `null` out of prompt rankings, but keep it in scope totals.
- CTR = `Clicks.Overall / Impressions.Overall`. Use `.Overall` sums, never the newest-day value.
- `LoadStatsYesterdayWithDays(n)` = full UTC days only. Use it for judging. Load once per window.
- The traffic provider string is the enum name, e.g. `"Facebook"`, `"TikTok"`.

## 1. Scope audit: which verticals and themes are in use

Shows where impressions go, so new prompts go where they matter. Run with `days = 7`.

```csharp
var days = 7;
var provider = "Facebook";
var a = (await LoadStatsYesterdayWithDays(days))
    .Where(x => x.TrafficProvider.ToString() == provider && x.Impressions.Overall > 0).ToList();
var total = a.Sum(x => x.Impressions.Overall);
AddData("scopes", a.GroupBy(x => new { s = x.Theme?.Name ?? x.Vertical?.Name ?? "none", v = x.Vertical?.Name ?? "none", isTheme = x.Theme != null })
    .Select(g => new {
        scope = g.Key.s, vertical = g.Key.v, g.Key.isTheme,
        adsets = g.Select(x => x.AdsetId).Distinct().Count(),
        impK = Math.Round(g.Sum(x => x.Impressions.Overall) / 1000),
        sharePct = Math.Round(g.Sum(x => x.Impressions.Overall) / total * 100, 1),
        ctr = Math.Round(g.Sum(x => x.Clicks.Overall) / g.Sum(x => x.Impressions.Overall) * 100, 2),
        roi = Math.Round(g.Sum(x => x.Profit.Overall) / Math.Max(1, g.Sum(x => x.Spend.Overall)) * 100),
        prompts = g.Where(x => x.ImagePromptName != null).Select(x => x.ImagePromptName).Distinct().Count()
    })
    .OrderByDescending(x => x.impK).ToList());
```

Read it: scopes with a real share of impressions are the ones to work on. A scope with traffic but almost no named prompts runs mostly on default prompts: it needs its own.

## 2. Prompt judge: CTR per prompt against its scope, in two windows

The core query. A prompt is only judged inside its scope (a Finance prompt against Finance), because CTR differs a lot between verticals. Default prompts show up once per scope they ran in, and are judged per scope.

```csharp
var recent = 7;          // judged window
var minImp = 8000;       // impressions needed in the judged window to judge a prompt at all
var provider = "Facebook";
var all = (await LoadStatsYesterdayWithDays(recent * 2))
    .Where(x => x.TrafficProvider.ToString() == provider && x.Impressions.Overall > 0).ToList();
var last = (await LoadStatsYesterdayWithDays(recent))
    .Where(x => x.TrafficProvider.ToString() == provider && x.Impressions.Overall > 0).ToList();
Func<StatResponseAdset, string> scope = x => x.Theme?.Name ?? x.Vertical?.Name ?? "none";
Func<IEnumerable<StatResponseAdset>, double> imp = g => g.Sum(x => x.Impressions.Overall);
Func<IEnumerable<StatResponseAdset>, double> ctr = g => g.Sum(x => x.Clicks.Overall) / Math.Max(1, g.Sum(x => x.Impressions.Overall)) * 100;
var scopeCtr = last.GroupBy(scope).ToDictionary(g => g.Key, g => ctr(g));
var scopeCtrAll = all.GroupBy(scope).ToDictionary(g => g.Key, g => ctr(g));
AddData("scopeCtr", scopeCtr.OrderByDescending(x => x.Value).Select(x => $"{x.Key}: {Math.Round(x.Value, 2)}").ToList());
var rows = last.Where(x => x.ImagePromptName != null)
    .GroupBy(x => new { s = scope(x), p = x.ImagePromptName })
    .Where(g => imp(g) >= minImp)
    .Select(g => {
        var allP = all.Where(x => scope(x) == g.Key.s && x.ImagePromptName == g.Key.p).ToList();
        return new {
            g.Key.s, g.Key.p,
            adsets = g.Select(x => x.AdsetId).Distinct().Count(),
            impK = Math.Round(imp(g) / 1000),
            ctr = Math.Round(ctr(g), 2),
            idx = Math.Round(ctr(g) / scopeCtr[g.Key.s] * 100),                      // 100 = scope average
            idxBoth = Math.Round(ctr(allP) / scopeCtrAll[g.Key.s] * 100),            // same over both windows
            roi = Math.Round(g.Sum(x => x.Profit.Overall) / Math.Max(1, g.Sum(x => x.Spend.Overall)) * 100),
            cpc = Math.Round(g.Sum(x => x.Spend.Overall) / Math.Max(1, g.Sum(x => x.Clicks.Overall)) * 100, 1)
        };
    })
    .OrderBy(x => x.s).ThenBy(x => x.idx).ToList();
AddData("prompts", rows.Select(r => $"{r.s} | {r.p} | n{r.adsets} | {r.impK}k | ctr {r.ctr} | idx {r.idx} (14d {r.idxBoth}) | roi {r.roi} | cpc {r.cpc}c").ToList());
```

Notes:
- `idx` is the prompt's CTR as a % of its scope's CTR in the judged window. `idxBoth` is the same over both windows: a loser should be low in both, not only in the last week.
- `n` (adsets) matters: 8k impressions from one adset is one title, not a prompt result. Want 5+ adsets before you call a loser.

## 3. Batch check: how a launched batch is doing

Use it to judge a batch from its memory `Record` (the prompt names are in its links). Put the names in `names`.

```csharp
var days = 7;
var provider = "Facebook";
var names = new[] { "promptA", "promptB" };
var a = (await LoadStatsYesterdayWithDays(days))
    .Where(x => x.TrafficProvider.ToString() == provider && x.Impressions.Overall > 0).ToList();
Func<StatResponseAdset, string> scope = x => x.Theme?.Name ?? x.Vertical?.Name ?? "none";
var sc = a.GroupBy(scope).ToDictionary(g => g.Key, g => g.Sum(x => x.Clicks.Overall) / g.Sum(x => x.Impressions.Overall) * 100);
AddData("batch", a.Where(x => names.Contains(x.ImagePromptName))
    .GroupBy(x => new { s = scope(x), p = x.ImagePromptName })
    .Select(g => {
        var i = g.Sum(x => x.Impressions.Overall); var c = g.Sum(x => x.Clicks.Overall) / i * 100;
        return $"{g.Key.p} | {g.Key.s} | n{g.Select(x => x.AdsetId).Distinct().Count()} | {Math.Round(i / 1000)}k | ctr {Math.Round(c, 2)} | idx {Math.Round(c / sc[g.Key.s] * 100)} | roi {Math.Round(g.Sum(x => x.Profit.Overall) / Math.Max(1, g.Sum(x => x.Spend.Overall)) * 100)}";
    }).ToList());
AddData("notYetUsed", names.Where(n => !a.Any(x => x.ImagePromptName == n)).ToList());
```

`notYetUsed` lists prompts with no impressions yet: too young, a scope with little traffic, or a pool so big the prompt is rarely picked (see "Pool size" in SKILL.md).

## 4. CTR trend (is CTR dropping overall?)

```csharp
var provider = "Facebook";
foreach (var d in new[] { 14, 7, 3 }) {
    var a = (await LoadStatsYesterdayWithDays(d)).Where(x => x.TrafficProvider.ToString() == provider && x.Impressions.Overall > 0).ToList();
    var i = a.Sum(x => x.Impressions.Overall); var c = a.Sum(x => x.Clicks.Overall); var s = a.Sum(x => x.Spend.Overall);
    AddData($"d{d}", $"imp {Math.Round(i / 1000)}k ctr {Math.Round(c / i * 100, 2)} cpc {Math.Round(s / Math.Max(1, c) * 100, 1)}c roi {Math.Round(a.Sum(x => x.Profit.Overall) / Math.Max(1, s) * 100)}");
}
```

If CTR drops in most scopes at once, it is the market (season, auction), not the prompts. If it drops in one scope, look at that scope's prompts.
