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

## 2. Prompt judge: CTR per prompt against other prompts in the same scope and country

The core query. CTR differs a lot between verticals **and between countries**, and one prompt's ads can sit mostly in low-CTR countries. So every adset is compared only with adsets of **other prompts in the same scope and country**. Comparing with the scope average alone gives wrong losers. Default prompts show up once per scope they ran in.

```csharp
var provider = "Facebook";
var feed = "";            // e.g. "FLW" to judge one feed type, "" = all feeds
var minImp = 8000;        // impressions a prompt needs over the 14 days
var minAdsetImp = 300;    // smaller adsets have no usable CTR
string[] names = {};      // only these prompts (a batch); empty = all with enough impressions
Func<StatResponseAdset, string> scope = x => x.Theme?.Name ?? x.Vertical?.Name ?? "none";
Func<StatResponseAdset, string> cell = x => scope(x) + "|" + x.Country;
Func<List<double>, double> med = v => { var s = v.OrderBy(q => q).ToList(); return s.Count == 0 ? 0 : s.Count % 2 == 1 ? s[s.Count / 2] : (s[s.Count / 2 - 1] + s[s.Count / 2]) / 2; };
var res = new Dictionary<int, Dictionary<string, (int n, double imp, double med, double adj, double roi, double top)>>();
foreach (var d in new[] { 14, 7 }) {
    var all = (await LoadStatsYesterdayWithDays(d)).Where(x => x.TrafficProvider.ToString() == provider
        && (feed == "" || x.AffiliateModel.FeedType.ToString() == feed) && x.Impressions.Overall >= minAdsetImp).ToList();
    var cells = all.GroupBy(cell).ToDictionary(g => g.Key, g => g.ToList());
    var r = all.Where(x => x.ImagePromptName != null).Select(x => {
        var o = cells[cell(x)].Where(y => y.ImagePromptName != x.ImagePromptName).ToList();
        var ok = o.Count >= 3;   // need at least 3 other adsets in the same scope and country
        var m = ok ? med(o.Select(y => y.Clicks.Overall / y.Impressions.Overall).ToList()) : 0;
        var exp = ok ? o.Sum(y => y.Clicks.Overall) / o.Sum(y => y.Impressions.Overall) * x.Impressions.Overall : 0;
        return new { key = scope(x) + " | " + x.ImagePromptName, x, m, exp };
    }).Where(q => q.m > 0 && q.exp > 0).ToList();
    res[d] = r.GroupBy(q => q.key).ToDictionary(g => g.Key, g => (g.Count(), g.Sum(q => q.x.Impressions.Overall),
        med(g.Select(q => q.x.Clicks.Overall / q.x.Impressions.Overall / q.m * 100).ToList()),
        g.Sum(q => q.x.Clicks.Overall) / g.Sum(q => q.exp) * 100,
        g.Sum(q => q.x.Profit.Overall) / Math.Max(1, g.Sum(q => q.x.Spend.Overall)) * 100,
        g.Max(q => q.x.Impressions.Overall) / g.Sum(q => q.x.Impressions.Overall) * 100));
}
AddData("prompts", res[14].Where(p => names.Length > 0 ? names.Contains(p.Key.Split(" | ")[1]) : p.Value.imp >= minImp)
    .OrderBy(p => p.Key.Split(" | ")[0]).ThenBy(p => p.Value.adj).Select(p => {
        var w = res[7].ContainsKey(p.Key) ? $"{Math.Round(res[7][p.Key].adj)}" : "-";
        var v = p.Value;
        return $"{p.Key} | n{v.n} | {Math.Round(v.imp / 1000)}k | adj {Math.Round(v.adj)} (7d {w}) | med {Math.Round(v.med)} | top {Math.Round(v.top)}% | roi {Math.Round(v.roi)}";
    }).ToList());
```

Read it (100 = same as the other prompts in the same scope and country):
- `adj`: clicks the prompt got as a % of the clicks other prompts would have got on the same impressions, over 14 days and (in brackets) the last 7 days. Weighted by impressions.
- `med`: the middle adset's CTR against the middle adset of the other prompts. Every adset counts the same, so one big adset can't decide it.
- `top`: share of the impressions that came from the prompt's biggest adset. Above ~60%, `adj` is mostly about one title: trust `med`.
- `n`: adsets that could be compared. Adsets with fewer than 3 others in the same scope and country are left out, so `n` can be lower than in other queries.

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

`idx` here is against the scope average, without the country correction: use it only to see which prompts got traffic. For the verdict, run the prompt judge (#2) with `names` set to the batch.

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
