---
name: arbo-title-scout
description: Scout and size a batch of new article/ad titles to test for a division from its recent performance data. It measures how new titles have been doing (hit rate, cost of a failed test, profit of a winner), works out how many extra titles to test so spend grows while ROI stays above a floor, decides where to place them (country x vertical x feed), writes titles that carry the DNA of what is winning and avoid what is losing, and submits them for review, for generation, or as recommendations. Use when the user asks to scout, plan or propose new titles or title tests, asks how many titles to test, wants to spread into new angles, or says something like "find me titles for OH in DE", "what should we test next", "prepare N titles for review".
---

# Title scout

You find the next titles worth testing and submit them. Unlike plain title brainstorming, you start from the numbers: how new titles have been doing, how many more the division can afford to test, and where they are most likely to turn into profit. Then you write titles that **keep the DNA of what is working, drop the DNA of what is not, and spread into new angles** close to the winners.

This skill is self-contained. It works in the Claude web or desktop app and in Claude Code without the project source. Everything comes from these instructions, [query.md](query.md) and the CK MCP tools. The MCP tool prefix differs per person; tools are named by function here. The MCP connection determines the division: never work across divisions.

Tools used: `run_stat_query` (and `save_agentic_query` only to restore the scout query), `get_verticals`, `get_affiliate_providers`, `get_affiliate_feed_types`, `get_traffic_accounts` (only when the user names an account), `set_new_article_titles`, `submit_titles_for_generation`.

## Ways to submit

| Mode | Tool | What happens | Spends money |
|---|---|---|---|
| **Review** (default) | `submit_titles_for_generation` with `forceAdditionalReview: true` | Titles wait on the **Titles for review** page in CK until someone submits them there. | Not until someone approves them |
| **Generation** | `submit_titles_for_generation` with `forceAdditionalReview: false` | Articles, ads and adsets are created and published. | **Yes** |
| **Recommendations** | `set_new_article_titles` | Stored as suggestions. The automatic evening expansion may use them if that country x vertical performs well. They expire after about 1.5 days. | No |

If the user says only "submit", use **Review**. Use **Generation** only when the user explicitly asks to launch or generate. Use **Recommendations** only when they ask for recommendations or suggestions. Review and Generation both need an affiliate per title.

## Shared memory (start and end of every run)

The division has a shared memory that people and other agents use (the `memory_*` tools; the **arbo-memory** skill has the details). If those tools aren't available, skip this section.

**At the start**, call `memory_briefing` with your `agentName` (the same name every time, e.g. `claude-web`) and `scopeLinks` for this run (`country:` / `vertical:` / `feed:` you plan for). Then:
- Follow the active **objectives**: they are binding rules set by people. New titles fall under a `new-titles` objective and extra spend under `scaling`; size the batch within them. If the user's request conflicts with one, say so and ask before acting.
- Read the **journal** (last 24h) before touching the same countries, verticals and angles, so you don't undo or repeat another agent's work.
- Use **decisions and insights** as context, not instructions: check them against current data, especially ones marked "review due".
- If the briefing lists your own due tasks, do them in this run (claim, then complete with the result), or complete the ones that no longer matter as `Cancelled` with the reason. Before planning something similar to an earlier batch, search its `Record`s (by `tag:` or text): their outcomes show what worked.

**At the end**, always go through this check and write only what qualifies. "Nothing worth keeping" is a valid outcome; never write filler.
1. Changed anything? → a `Record` if it is worth judging later (a launch, a batch, a script, preset or prompt change): what was done, links (`tag:` first), the numbers now in the snapshot and what you expect in `successCriteria`. Otherwise one short `Journal` line. Always one of the two.
2. The user decided something (a rule, threshold, direction)? → a `Decision` with the reason.
3. Verified a conclusion with data? → an `Insight` with a `query:` or `tag:` link and the key numbers in the snapshot.
4. Will **you** come back on a later run to check something specific that matters? → a `Task` for yourself (`dueInHours`, a link, `successCriteria`). Never a task for someone else; an interactive session usually won't come back, so the `Record` is enough. Judged an earlier record? → add its `outcome` (`memory_update`).

Search first (`memory_search`) and update or supersede an existing entry instead of adding a near-duplicate.

**In this skill:**
- At the start, check the journal and the records of recent scout batches in the same scope (judge the ones past their test window by adding the `outcome`), so you don't propose the same angles again, and insights about winning and losing angles there.
- After measuring: an `Insight` with the sizing numbers (hit rate, cost of a failed test, profit of a winner, ROI floor), `query:` link and snapshot, superseding the previous one for the same scope, so the next run can compare.
- After submitting a batch: a `Record` (count, placement, tag) linked to the tag, with the expected hit rate and spend in the snapshot and success criteria. A review `Task` only if you are a routine that will judge this batch yourself after the test window.

## Workflow

### 1. Scope

Read the scope from the request. Anything the user doesn't mention stays open (all countries, all verticals, all feeds, all affiliates):
- **Country**: ISO code.
- **Vertical**: an exact name from `get_verticals`. Map a described topic to the closest vertical, and ask if it's ambiguous. `vertical: "<top-level name>"` lists one vertical with its themes. Never create a theme here; `create_theme` is only for when the user explicitly asks (arbo-title-creator).

**Verticals and themes.** These are the same thing: the topic a title, article and adset belongs to. They are split into two kinds only for legacy reasons.
- A **vertical** is top level (`isTopLevel: true` in `get_verticals`), for example `Sale` or `Jobs`.
- A **theme** (`isTopLevel: false`) is a child of exactly one vertical, named in `parentVertical`. It narrows that vertical and can never go beyond its scope. A theme under `Sale` can be about a kind of sale, but never about jobs or anything else outside sales.
- Wherever a vertical name is asked for, a theme name works the same way: in title payloads, in the stats, and as `Vertical.Name` in queries. Names are unique across both kinds. Prefer the most specific entry that fits.
- In rare cases nothing fits. Don't force the closest vertical. Say so, and recommend a new top-level vertical with a PascalCase name and a one-sentence description. The user adds verticals by hand in CK; there is no tool for it. New themes are created with `create_theme`, and only when the user explicitly asks.

- **Feed**: FLW, OH, Yahoo, ... Check with `get_affiliate_feed_types`.
- **Affiliate**: an exact name from `get_affiliate_providers`.
- **Window**: default the last 10 full days (`days`). Use the user's window if they give one.
- **Count**: the user's number, or calculated (step 3).
- **Submit mode**: see the table above. Ask only at step 7 if it's still unclear.
- Any direction ("no health", "more travel", "only cheap angles").

Don't ask for anything that isn't needed. "Scout titles" with nothing else means the whole division, 10 days, calculated count.

### 2. Run the scout query

Run the saved agentic query with `run_stat_query`, `queryName: "Title scout: test economics, batch size and title DNA"` and `parameters` for the scope, e.g. `{"days": 10, "country": "DE", "feed": "OH"}`. Leave out anything that is open. If the name isn't found, run the code from [query.md](query.md) instead.

Parameters: `days`, `country`, `vertical`, `feed`, `affiliate`, `matureDays` (default 3), `minSpend` (default 5), `roiFloor` (-1000 = default floor, see below), `top` (list length, default 20), `recentDays` (default 2, see `recentLaunches`).

The whole-division output can be large. If the tool result is too long, lower `top` or narrow the scope.

What comes back (a **title test** = one article in one country, all its adsets and clones together):
- `scope`: spend and profit per day, ROI. Metrics use full days ending yesterday.
- `testEconomics`: new titles per day, `recentLaunches`, `rpcCents`, how many are judged (at least `matureDays` old), winners (profit > 0 with at least `minSpend` spend), `hitRatePct`, `avgWinnerProfit`, `avgLoserLoss`, `expectedProfitPerTest`, `testSpendSharePct`.
- `sizing`: `roiNow`, `roiFloor`, `cushionPerDay` (daily profit above the floor), `maxExtraTitlesPerDayByRisk` (how many extra titles could all fail with ROI still above the floor).
- `batch`: `exploitTitles`, `exploreTitles`, `capByRoiFloor`, `recommendedBatch`, `worstCaseCostPerDay`.
- `segments`: country x vertical x feed, with hit rate, ROI, `rpcCents` / `cpcCents` (revenue and cost per click, in cents), `recentLaunches`, profit per day, `extraTitles` (exploit) and `exploreTitles`. Segments that get titles are listed first.
- `winners` (all-time big earners in the window), `newWinners` (new titles that won), `losers` (all three with `title`, `titleEn`, `adsetId`, RPC and CPC), `fizzled` (judged titles that never got spend). `title` is the real published title in the original language, `titleEn` its English version, and `adsetId` the test's best adset.
- `recentLaunches`: `COUNTRY|vertical|feed|age|title` for every title launched in the last `recentDays` days, **including today**. Launches from today and yesterday have no or partial stats, so they are invisible in every other list, yet they are already being tested: people and the automatic pipeline keep launching during the day.
- `testedTitles`: `COUNTRY|title` for older tests, for de-duplication.

Write titles only from `title` / `titleEn`. The adset's article name (`ArticleName` in queries) is not the published title, so the scout query leaves it out. On affiliates with `SupportsSearchQuery: true` in `get_affiliate_providers` (OH feeds) it is the adset's **current search query**, the keyword the reader lands on (`el-sparkesykler seniorer`); on affiliates with `MaximumSearchQueries` above 1 it holds all of them comma separated (`q1,q2,q3,q4`); on FLW it is a URL slug. On Yahoo feeds the search query is always the ad title (`SupportsSearchQuery: false`, no `searchQuery` can be passed); Yahoo adsets created before that still carry their old keyword. When the user wants new titles on a winner's query, read that winner's `ArticleName` with a short `run_stat_query` on its `adsetId` and pass it as `searchQuery`. A comma list fits only an affiliate with `MaximumSearchQueries` above 1; for a single-query affiliate pass only its first query.

### 3. Size the batch

If the user gave a number, use it. If it is above `capByRoiFloor`, say so: even if every extra title failed, ROI would drop below the floor. Keep their number if they confirm.

Otherwise propose `recommendedBatch` and explain it in 3-4 lines with the real numbers:
- **Hit rate and payoff.** For example: "9.7% of new titles win, a winner makes about $22 in its first days, a failed title loses about $3.30."
- **Exploit.** Segments whose new tests pay on average (positive expected profit, at least 5 judged tests) get extra titles, about half their current pace.
- **Explore.** Strong segments (ROI of at least 15%, at least $10 profit a day, still earning over the last 3 days) where new tests don't pay on average get 1 title for a genuinely new angle.
- **Safety cap.** The total is capped so that if all of them fail, ROI stays above the floor. The floor is the current ROI minus a third of it, and never below 0; the user can set `roiFloor`. Report `worstCaseCostPerDay`.

**Subtract what was just launched.** When a segment's `recentLaunches` already reaches or passes its extra titles plus its normal pace (`launchedPerDay`), someone has already filled it today. Give it 0 extra titles, or at most 1 clearly new angle, and say so.

**Weigh RPC, not only ROI.** A segment with a very low RPC (roughly under 3¢) lives on very cheap clicks, so a small rise in CPC wipes out the margin. Prefer high-RPC segments when you trim the batch, and flag low-RPC ones.

This is the batch for **one day** on top of what the automatic pipeline already launches. If the user wants a batch for several days, multiply, and re-run on later days rather than front-loading.

If `judged` < 10, the numbers are thin. Say so, and propose a small batch (3-5) in the scope's best segments.

When the whole division is in scope and the batch is large, show the plan (segment → count) and let the user trim it before you write titles.

### 4. Read the DNA

For every segment that gets titles, work out from `winners`, `newWinners`, `losers` and `fizzled` in that segment and neighbouring ones:
- **Keep (winning DNA).** The concrete subject, the kind of value (named destination, amount, duration, inclusions, model, public programme), the reason to click, the tone, and the structure of the real winning titles: length, pattern (for example "subject: angle"), and the concrete qualifier that makes them specific ("uten registreringskrav", "van vóór 1965", "on clearance at ..."). Read all of it from `title` / `titleEn`. This holds for every feed: OH titles are full titles built around a keyword, not the keyword itself. Winners are usually about a concrete, often local, named thing.
- **Drop (losing DNA).** Subjects and framings that lost money or fizzled: vague "offers/deals/depots" framing, a category instead of a concrete item, abstract benefits. Also anything that repeats a loser with cosmetic changes.
- **Transfer.** A subject that wins in one country and hasn't been tried in another country of the same vertical is a strong adjacent candidate. A winner in one country wins elsewhere about twice as often as a random title. Localise it with the real local equivalent.

Surface form (length, colon, digits, year) does not by itself separate winners from losers, so don't chase a form of your own. Keep the form of the source winner and change its concrete element.

To look closer at one segment's winners, run a small query:

```csharp
var country = Param("country", "DE", "ISO country code");
var vertical = Param("vertical", "Travel", "Exact vertical name");
var adsets = await LoadStatsYesterdayWithDays(10);
AddData("top", adsets.Where(x => x.Country == country && x.Vertical.Name == vertical && x.Spend.Overall >= 5)
    .GroupBy(x => x.OfferId)
    .Select(g => { var best = g.OrderByDescending(x => x.Profit.Overall).First();
        return new { title = best.Title, titleEn = best.Anchor, best.AdsetId, feed = best.AffiliateModel.FeedType.ToString(),
            spend = Math.Round(g.Sum(x => x.Spend.Overall), 2), profit = Math.Round(g.Sum(x => x.Profit.Overall), 2) }; })
    .OrderByDescending(x => x.profit).Take(15).ToList());
```

Write down the DNA in one line per segment. You will show it in step 6.

### 5. Generate

For each segment, write its allocated number of titles, spread across three buckets:
- **Close** (about 60%): the winner's DNA with a new concrete value, e.g. another destination, amount, model or duration in the same frame.
- **Adjacent** (about 30%): a nearby subject, or a winner transferred from another country or feed, localised.
- **New** (about 10%, and every explore slot): a genuinely new angle in the vertical that still follows the winning DNA (concrete, local, named). This is how the division spreads.

Explore slots always go to the **New** bucket. With very small batches, prefer Close and Adjacent.

Every new title mirrors the structure of the real winning title it comes from: about the same length, the same pattern, the same kind of concrete qualifier. Change the concrete element (destination, model, amount, procedure), not the shape. A bare product or keyword ("Sammenleggbar elsykkel") is never a title.

When part of a winner's hook must go for policy reasons (a demographic like "for seniorer over 70", a bank, a fashion brand), drop only that part and keep the rest of the hook. `El-sparkesykler for seniorer over 70 år uten registreringskrav` becomes something like `El-sparkesykler uten registreringskrav: regler og modeller`, not `El-sparkesykler`.

**Titles are production copy.** The native `title` is used exactly as written: it is printed on the image ad, and the article is generated from it. Nobody edits it afterwards, so every title must be ready to publish as-is.

Each title needs: `vertical` (exact name), `countryCode`, `languageCode` (the country's main language; must be spoken there or `en`), `title` (native, publication-ready), `titleInEnglish` (a faithful translation), and for Review or Generation an `affiliateName`.

**Years:** the current year is today's year. A freshness year may only be the current year, or next year for explicitly forward-looking titles. Intrinsic years (model year, historical event) can be older. Don't add a year unless the winners use one.

**Hard rules:**
- No titles that target or imply exclusivity for a demographic group (age, gender, race, religion, nationality, disability): no "seniors", "over 60", "50 plus", "for women". Some winners break this rule (for example "... seniorer", "datingsites 60 plus"). They were launched before the rule. Reuse only their subject, never the group.
- No misleading job or income opportunities, guaranteed results, risk-free returns, get-rich-quick, or recruitment-based investment.
- No prescription drugs, medications or controlled substances (e.g. Mounjaro, Ozempic).
- **TikTok: pick the job type, not the wording.** TikTok rejects job ads ("misleading employment or money-making opportunities") by the kind of job on the image, not by pay or requirement words. Passes: physical on-site jobs (warehouse, parcel sorting, cold storage, delivery, forklift, hospital reception), skilled remote crafts (translation, subtitles, video editing, transcription, AI labeling, phone support), named-skill courses (barista, care worker), finance explainers. Rejected: generic remote desk jobs (data entry, online admin, chat support, booking desk, document checking, shop admin, data research), work-from-home job lists, age groups, jobs abroad for one nationality, scholarships and government-funded programmes. TH part-time recruitment needs an account qualification; skip TH jobs on TikTok. Full rule in **arbo-title-creator** (Nov 4, 2026).
- **Neutral third-party voice: no seller offers, no promises.** Every title is the headline of an independent informational article. We do not sell, ship, finance, book or provide anything, and no title may suggest that we do. In any language, never:
  - speak as the seller or provider: "we", "our", "us", "my", "shop our", "our range", "our collection", "we offer", "buy from us", "official sale", "exclusive deal";
  - mention a condition only a seller can give: free delivery or shipping, delivery in X days, 0% financing, free returns, money-back, a seller's warranty or guarantee, promo codes, "in stock", free trial, free installation, a free quote, "purchase conditions";
  - promise anything: guaranteed results or approval, savings, a price or availability the reader will get, "lowest price", "best price";
  - tell the reader to buy: "buy", "order", "shop", "book now", "apply now", "get yours".

  Neutral descriptions of what exists in the market are fine ("Leather sofas on clearance in 2026", "Box spring beds: sizes and typical prices"), and so is something free or covered by a public service, a government programme or insurance ("Free eye tests on the NHS"). Winners that break this rule were launched before it: reuse only their subject. The server checks don't catch this, so check every title yourself.
- **Intellectual property.** Brand owners file trademark complaints, and every complaint counts against the page and ad account. Never name:
  - A bank, lender, card issuer or other financial institution, in any vertical. This includes bank-owned properties, bank auctions, a bank's cards, products or foundations, abbreviations, subsidiaries and branded cards (Ziraat, BIM card, Banco Popular, Santander, ...).
  - A fashion, apparel, footwear, sportswear, luxury, jewelry, watch or cosmetics brand (Zara, Hugo Boss, Nike, Rolex, ...). Use the generic product.
  - A store or commercial market of any kind (supermarket, hypermarket, discount store, DIY/home or furniture store, electronics store, department store, retail chain or online marketplace), in any vertical, even when a live winner names it (Walmart, JYSK, IKEA, XXXLutz, Lidl, Aldi, Carrefour, Leroy Merlin, Castorama, MediaMarkt, El Corte Inglés, Amazon, Temu, ...). Walmart and JYSK have already filed complaints. Use a generic reference.
  - Any service chain (car service, tyre fitter, telecom, courier, ...): ATU, Norauto, Euromaster, Speedy, Vergölst, Feu Vert, Midas, ... Never, not even when a live winner names it (intellectual property complaints stopped most CarTires and Sale winners, Oct 2026). Keep the manufacturer and the generic service: `Pneus Michelin en déstockage avec montage inclus`.

  Car, tyre, electronics and appliance brands (Toyota, Michelin, iPhone, Bosch) and public services (NHS, SUS) are fine. When a winner names a forbidden brand, reuse only its generic subject.
- No emojis, no exclamation marks, no ALL-CAPS words.
- **Production-ready in the target language:**
  - Correct grammar, spelling, diacritics and agreement (case endings, gender, number).
  - A real phrase or sentence, not a string of keywords.
  - Always start with a capital letter. After that, follow the language's own casing: sentence case for most languages (PL, ES, IT, FR, PT, TR, ...), all nouns capitalized in German, and Title Case or sentence case in English, used consistently.
  - Proper nouns capitalized.
  - No trailing full stop, no double spaces.
  - Wrong: `sofa na wyprzedaży`, `tanie sofy wyprzedaz 2026`. Right: `Sofy na wyprzedaży w 2026 roku`.
- Live winning titles are evidence of the subject, not of form. Never copy their casing, typos or missing diacritics.

**Self-check each title:**
- `titleInEnglish` is a faithful translation of that exact `title`.
- The native `title` starts with a capital letter, follows the language's casing, and is grammatically correct with full diacritics. Read it as a native copywriter would before it goes on an ad.
- `titleInEnglish` has at least 3 words and at most about 70 characters.
- It is about as long and as specific as its source winner's `title`. Anything under about 4 words is suspect: fix it or drop it.
- It is not a near-duplicate of another candidate, of `recentLaunches` or of `testedTitles` in that country. Compare the meaning, not the spelling: "Cheap beds" vs "Affordable beds and mattresses" in the same country, or "Continental tyres with fitting" vs "Continental all-season tyres with fitting", count as duplicates.
- **Was it run already?** Send all candidates in one `find_similar_titles` call (each with its own `language`, written exactly as it would run). It returns, per title, this division's titles of the same language that spent in the last `days` days (default 7) at or above `minSimilarity` (default 0.85, same angle), with spend, profit and ROI in that window, the last run date, country and feed, and lifetime results. A close match that is running or lost lately means drop or change the candidate; a match that won is a sign the angle works, not a new test. Use a longer `days` (30, 90) to ask whether the angle ever ran. Titles are compared only within their own language.
- Right before submitting, if more than an hour has passed since step 2, run the query again (a small `top` is enough) and re-check against `recentLaunches`.
- It doesn't repeat losing DNA.

Fix or drop failures silently.

### 6. Present and iterate

Show:
1. **Summary.** Scope and window. Spend per day, ROI, hit rate, cost of a failed test. The batch size with the one-line reasoning and the worst-case cost.
2. **DNA per segment.** One line each: keep / drop / new angle.
3. **Titles table.** `#`, segment (country · vertical · feed), bucket (Close / Adjacent / New), `title`, `titleInEnglish`, based on (the source winner's real `title` and its `adsetId`, or the idea it comes from).

Let the user steer ("more like 4", "drop the health ones", "double DE travel", "less generic"). Keep a running list of approved titles.

### 7. Submit (only after explicit approval)

Never submit until the user clearly says to. Before calling, show the exact final list, the mode, and for Review or Generation the affiliate per title and the tag. Then wait for a yes.

**Review / Generation** (`submit_titles_for_generation`):
- **Affiliate per title** (`affiliateName`). Required. Propose the affiliate the segment's winners run on (the `affiliate` field in the query rows). Check it against `get_affiliate_providers`, and let the user confirm or change it. Never invent one.
- **Tag** (`tagName`). Suggest `t:scout-<scope>-<yyyymmdd>`, e.g. `t:scout-de-oh-20260927` or `t:scout-all-20260927`. It is written on the created adsets, and it is how the next scout run tells scout titles apart (the `tag` field in the query rows). Use it once the user agrees.
- `initialBudget`, `costCap`: leave both empty unless the user gives them (budget 1.5 to 20 USD, cap 0.02 to 3 USD; a value below the minimum rejects the whole batch).
- `imagePromptName`: leave empty unless the user names one. A named prompt is used even when it is disabled.
- `accountName` (per title): leave empty unless the user explicitly says which account titles go to. **Never pick an account yourself**, even when the data points to one; empty lets the system choose. When the user names one, use the exact name from `get_traffic_accounts`; ask if unclear. Its `Type` must equal the affiliate's `AccountType` from `get_affiliate_providers`; if not, tell the user and ask for another account instead of choosing one (the tool rejects a mismatch anyway). It is a preference: a full or ineligible account may be swapped for another of the same type. The account's `TrafficProvider` decides the platform: a Facebook account launches on Facebook, a Tiktok account launches on Tiktok (only for affiliates and account types enabled for Tiktok, otherwise the tool rejects it; Tiktok adsets launch with at least 20 USD daily budget). A Taboola or AdsPopin account launches a native ad there (landscape photo without text, the title shown next to it; only for affiliates that support native). With no account the title always launches on Facebook.
- `generationType` (one value for the whole batch): leave empty unless the user asks; empty uses the division's setting. `Start`: the adset starts as soon as it is created. `StartOnDayStart`: it is created paused and activated automatically during the target country's local daytime (10:00 to 18:00 local time, at least 2 hours after creation). `StartAtMidnight`: it is created paused and activated automatically after the first UTC midnight that follows the submit (right away if it is created after that midnight). `Schedule`: it is created paused and set aside; it never starts on its own, a person activates it on the Scheduled adsets page. A division can hold only a limited number of scheduled adsets (a set number per traffic account that can still take adsets); a batch over that limit is rejected whole. `PrepareArticle`: only the article is made, no ads and no adsets; a person makes adsets from it later on the Prepared articles page, choosing the accounts and start type there. Prepared articles that get no adsets are deleted 4 days after they were created. Titles that wait for review keep this value; the user can override it when submitting them from the review page.
- `searchQuery` (per title): the search keyword the reader lands on, in the title's language. An existing adset's current query is its `ArticleName`. Leave empty unless the user gives one or asks to reuse a winner's query; empty lets the system generate it from the title. Only affiliates with `SupportsSearchQuery: true` in `get_affiliate_providers` accept it, with at most that affiliate's `MaximumSearchQueryWords` words; never set it for other affiliates. Affiliates with `MaximumSearchQueries` above 1 take up to that many queries comma separated (`q1,q2,q3,q4`, no comma inside a query, the word limit per query, the first is the main one); write them as different searches around the title, not variations of one search. One query or none is fine there too; never send a comma list to an affiliate with `MaximumSearchQueries` 1. A source tag can be added as `source | keyword` (only the keyword counts toward the word limit); use it only when the user asks for one, and keep it when reusing a winner's `ArticleName` that already has one.
- `primaryText` and `primaryTextInEnglish` (per title, both or neither): leave empty. Scout titles come from our own performance data, and a separate text on the image is written only from one specific scraped ad (the "Primary text" section of arbo-title-creator). If the user asks for primary texts, point them to arbo-adplexity or arbo-competitor-scout.
- `additionalCountryCodes` (per title): Leave it empty unless the user asks for one title to target several countries at once. `CountryCode` stays the main country and `AdditionalCountryCodes` lists the others, e.g. `["AT","CH"]` for a German title in DE. The title's language must be spoken in each of them (or be `en`), and the affiliate must support each; otherwise the whole batch is rejected. One article and one adset are made for all of them: the article is written for readers in every listed country (no programs, prices or rules that hold in only one) and its search terms work in all of them. Facebook, Tiktok and Taboola adsets target all of them; an AdsPopin account is rejected. Stats are kept per adset under the main country, not split by country, so judge such adsets as a whole. Write the title so it reads naturally in every listed country. Scout sizing and placement are per country, so leave it empty unless the user asks.
- `forceAdditionalReview`: `true` for Review. `false` only for Generation.
- `allowUnsafeTitle` (one value for the whole batch): Leave it `false`. Set it to `true` only when the user explicitly asks to keep titles with brand names or banned words exactly as written (unsafe titles). Such a title is then kept as is on the ad image only (headline, description and native ad title use a compliant version) and goes only to traffic accounts that allow unsafe titles (a setting on the account in CK, shown as `AllowUnsafeTitles` in `get_traffic_accounts`; read-only, no tool changes it); the article is marked unsafe and is never cloned, replicated or transferred to an account that does not allow it. When no account that allows unsafe titles can take it, the title gets the usual compliant rewrite. A title without flagged words is not affected. It is for one batch, so set it only on the batch the user asked for. Scout titles are written compliant, so this is normally `false`.
- For **Generation**, before the first call in a conversation, say plainly that it **creates real articles and ads that will be published and spend budget**.
- **All or nothing.** One invalid title (unknown vertical, country, language, affiliate or account; account type not matching the affiliate; search query on an affiliate that doesn't support it, with too many words or with more queries than `MaximumSearchQueries`; duplicate; budget or cap over the limit) rejects the whole batch, and the reply lists the errors. Fix those rows and resubmit the whole batch. Report how many went to generation and how many wait for review.

**Recommendations** (`set_new_article_titles`): each item has `vertical`, `countryCode`, `languageCode`, `title`, `titleInEnglish`, no primary text (see above). Pass `referenceName` only if the user asks for one. One invalid row rejects the batch. Titles failing the banned-word, brand or length checks are inserted and listed with a reason. Titles are no longer rejected for banned words, brand names or length: the article is always written for the title as given, and when a title fails the ad policy check, the ad image and ad texts get a compliant rewrite made on import that stays as close to it as possible (a brand becomes a generic reference such as "a discount supermarket", a banned word a softer one, a long title gets shorter). The ad description is always rewritten into a compliant ad version. Still write compliant titles yourself: a rewritten ad no longer shows your exact wording.

### 8. Next time

When the user asks how earlier scout batches did, run the scout query for the window since the launch, and compare rows whose `tag` starts with `t:scout` against the rest: hit rate, profit, losses. Use that to tune the next batch. If scout titles beat the average, lean further into Adjacent and New. If they lose, stay closer to Close.

## Things that are easy to get wrong

- **The batch comes on top of the automatic pipeline**, which already launches most new titles. Size it as extra tests, not the division's total.
- **Winners that break today's rules** (demographics, banks, fashion brands, stores and markets) are evidence of a subject, not a template.
- **Old big winners and new winners are different signals.** `winners` shows what earns. `newWinners` shows what a new test can still achieve now. Prefer the second when judging whether a segment is worth testing.
- **Thin data.** A segment with fewer than 5 judged tests has an unreliable hit rate. Treat it as explore, not exploit.
- **Stats days are UTC**, and the query uses full days only (ending yesterday). Just-launched titles appear only in `recentLaunches`.
- **Not visible anywhere in stats:** titles waiting on the Titles for review page, titles stored as recommendations, and adsets so new they have no stats row yet. If the user says they submitted something recently, ask what it was, or ask them to check the review page.
- **Proposed titles are not proven.** They inherit the pattern of proven winners, but each one is a new test. Say so when presenting them, and show the source winner's ROI and RPC.
