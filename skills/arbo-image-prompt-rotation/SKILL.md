---
name: arbo-image-prompt-rotation
description: Run a full image prompt refresh for a CK division, the repeatable "rodeo": find which verticals and themes are in use, judge every image prompt's CTR against its own vertical or theme, scout competitors' image ads (Facebook ad library scrape and AdPlexity, grouped by vertical, language and angle) for styles the division does not have yet, write several new base prompts per vertical or theme, check their test images, and rotate the pool (retire proven losers, keep winners, judge the new batch a few days later). Uses list_image_prompts, get_image_prompt, save_image_prompt, set_image_prompts_enabled, get_verticals, run_stat_query, get_facebook_scrape_overview, search_facebook_scrape_ads, search_adplexity_ads and the memory tools. Use when the user asks to refresh, rotate, evaluate or add image prompts for all (or several) verticals, asks how the image CTR is doing or which prompts hurt, wants new image styles from competitors, or wants to judge an earlier batch of image prompts.
---

# Image prompt rotation

You keep a division's ad image prompts fresh and profitable. One cycle:

1. **Audit**: which verticals and themes carry the traffic, and how many prompts each has.
2. **Judge**: CTR of every prompt against other prompts in the same vertical or theme and the same country; find winners and proven losers.
3. **Scout**: competitors' image ads, for styles the division does not have yet.
4. **Build**: several new base prompts per vertical or theme, and check their test images.
5. **Rotate**: retire proven losers (with the user's yes), record the batch, and judge it a few days later.

The user may ask for one step only ("how is our CTR", "which prompts hurt us", "find styles from competitors", "judge last week's batch"). Do just that step, but always read the shared memory first.

This skill is about **running the cycle**. How to write one good base prompt (structure, placeholders, the BRANDS block, compliance, the quality review) is in the **arbo-generate-image-prompt** skill: read it before writing prompts, and follow it. Stats query details are in **arbo-stat-queries**. The tested queries for this skill are in [query.md](query.md).

Tools: the CK MCP tools. Their prefix differs per person; refer to them by function name. The connection decides the division: never work across divisions.

## How CK picks a prompt (why rotation matters)

- An ad **without a theme** uses its vertical's enabled prompts that have no theme, plus the enabled **default** prompts (no vertical, no theme).
- An ad **with a theme** uses only its theme's enabled prompts, plus the enabled defaults. Prompts of the parent vertical are never used for a themed ad.
- If that theme or vertical is set in CK to "use only own image prompts" and has enabled own prompts, the defaults are skipped. Only people change that setting.
- Prompts with affiliate or feed filters are set up by people in CK; a filtered prompt with auto rotation off is exclusive for its affiliate or feed. The tools don't show filters: if the stats don't match the scope rules, ask whether filters exist.
- Among the candidates, CK picks **at random, evenly**. With N candidate prompts, each gets about 1/N of the new ads.

What follows from that:
- **The pool size sets the test speed.** A new prompt needs roughly 8,000+ impressions over 5+ adsets to be judged. Time to judge ≈ N × 8,000 / (impressions of new ads per day in that scope). With 35 prompts in a scope, a new prompt gets under 3% of new ads and may take weeks. Retiring losers is what makes room for tests.
- **Default prompts compete in every scope.** A default that wins in Travel and loses in Finance and Health hurts most of the book. Judge defaults per scope.
- **Disabling only affects new ads.** Old ads keep their image, so a disabled prompt still shows impressions for days. Don't read that as "the disable didn't work".
- A prompt's name is stored on every adset (`ImagePromptName`). Renaming a prompt splits its history; a new design is a new name.

## Verticals and themes

Verticals and themes are the same thing: the topic a title, article and adset belongs to. A vertical is top level and a theme is its child; they are separate only for legacy reasons. A theme narrows its vertical and never goes beyond its scope: a theme under `Sale` can't be about jobs. Names are unique across both, and a theme name works anywhere a vertical name does. `get_verticals` returns both with `isTopLevel` / `parentVertical`.

For prompts, the **scope** of an ad is its theme if it has one, else its vertical: `x.Theme?.Name ?? x.Vertical?.Name` in stats. Prompts are saved with `theme` (theme scope), `vertical` (vertical scope, ads without theme) or neither (default). Never create themes in this skill.

Competitor ads use a fixed list of **Coinis vertical names** (Auto, Beauty, Education, Employment, Finance, Health, Home Improvement, Law, Lifestyle, Miscellaneous, Real Estate, Services, Shopping, Technology, Travel). They are not the division's verticals: map them yourself (e.g. Shopping → the division's sale vertical, Auto → cars and tires, Employment → jobs, Education → school).

## Shared memory (start and end of every run)

If the `memory_*` tools are available (the **arbo-memory** skill has the details):

**At the start**, call `memory_briefing` with your `agentName` and `scopeLinks` such as `prompt:` names you will touch. Then:
- Follow the active **objectives** (binding rules set by people), e.g. style bans or "no new prompts this week".
- Read the **journal** (last 24h): don't redo or undo another agent's prompt work.
- `memory_search` for earlier prompt batches and reviews (text "image prompt", topic `image-prompts`, `prompt:` links). Their `Record`s say what was launched, why and when to judge it; their `Insight`s say what won and lost. **Read these before running stats**: the reason for a batch decides how to judge it.
- Look for `Decision`s and `Note`s about creatives (banned styles, brand rules, "CTR first", feeds that are out of scope).

**At the end**, write only what qualifies:
- A new batch saved → one `Record` for the batch: prompt names as `prompt:` links, why (which finding or competitor style), the baseline now (scope CTR and ROI) in the body or snapshot, the judge date (in 4–7 days) and `successCriteria`.
- Prompts disabled → a `Record` (or `Journal` for one or two) with names, the numbers that proved them bad and the date.
- A verified conclusion (e.g. "headline-on-object photos beat editorial layouts by 20-40% CTR in Sale") → an `Insight` with the numbers.
- An earlier batch judged → `memory_update` its `Record` with the `outcome`.
- A `Task` only if you are a routine that will come back yourself.

A routine that runs this cycle on a schedule can keep its pool state (prompt, scope, launched, judged, verdict) in its own table (**arbo-agent-databases** skill) instead of rewriting memory entries every run.

## Step 1: Audit (which scopes matter)

1. `get_verticals` (whole division) for the names of verticals and themes.
2. Run the **scope audit** query ([query.md](query.md) #1) for the traffic provider the prompts are for (usually Facebook): impressions share, CTR, ROI and number of named prompts per scope over the last 7 days.
3. `list_image_prompts` with `vertical: "all"` and `kind: "Ad"` (or `Native` for native traffic): names, scopes, enabled state and descriptions. Count enabled prompts per scope, plus the enabled defaults that join every scope.
4. Decide where to work: the scopes with a real share of impressions, low CTR against comparable scopes, or traffic that runs mostly on default prompts. **Themes in use with no own prompt come first**: they never use their vertical's prompts, so they run on defaults only, and that is easy to miss. Small scopes with almost no traffic get prompts only when the user wants them ready ("for all verticals we have, even unused").

Ask, or follow the user's request, for which traffic provider and which scopes. Don't mix providers: CTR on TikTok, Facebook and native are not comparable.

## Step 2: Judge (CTR first)

CTR is the first metric for an image: the image's job is the click. ROI and CPC are the guard rails.

1. Run the **CTR trend** query (#4): is CTR moving in most scopes at once? Then it is the market (season, auction), not the prompts. Say so.
2. Run the **prompt judge** query (#2): each prompt's CTR against **other prompts in the same scope and country** (100 = the same), as `adj` over 14 and 7 days and `med` (the middle adset), with adsets, impressions, the share of the biggest adset and ROI. Never call a loser from the plain scope average: a prompt whose ads sit in low-CTR countries looks bad without being bad.
3. Classify:
   - **Too young**: under ~8k impressions or under 5 adsets in the window. Wait. 8k from one adset is one title, not a prompt result.
   - **Proven loser**: `adj` around 80 or lower over 14 **and** 7 days, **and** a low `med`, with enough data. If one adset holds most of the impressions (`top`), it is not proven. One bad week is not proof: CTR per prompt swings ±20-30 points between weeks.
   - **Winner**: `adj` and `med` both around 115+. Its look is the DNA for new prompts **in the same scope**.
   - **Keep despite low CTR**: CTR clearly under the scope but ROI clearly over it (in some divisions, Finance prompts with low CTR bring much better clicks). Name these to the user; don't retire them on CTR alone.
   - **Default prompts**: judge per scope. Losing in most of the impression-weighted scopes → candidate to retire. Winning in some, losing in others → keep, add strong own prompts to the losing scopes, or ask people whether those scopes should "use only own image prompts".
4. Check earlier batches against their memory `Record`s with the **batch check** query (#3). Prompts with no impressions yet are listed in `notYetUsed` (too young, tiny scope, or a pool too big).
5. **Retiring needs the user's yes.** Show the list (name, scope, `adj` in both windows, `med`, impressions, adsets, ROI) and ask. Then `set_image_prompts_enabled(promptIds, false)`: disable, never delete (deleting only when the user explicitly asks; disabled prompts can come back and stats keep their name).

Present the judgement short: overall CTR and its trend, the 3-6 worst and best prompts per scope that matter, and the retire list. Tables go in a file if the user works with files.

## Step 3: Scout competitors for new styles

Goal: **visual styles** (layout, photo type, where and how the text sits), not titles. Read what the earlier scans found (memory) so you don't bring back styles the division already has.

Sources (read-only; never mark ads as used for this, that flag is for titles):

**Facebook ad library scrape.** `get_facebook_scrape_overview` first: ads per Coinis vertical, language, domain and feed, and how many are not analyzed yet. Then `search_facebook_scrape_ads` with `includeImageUrls: true` and `unusedOnly: false` (being used for titles doesn't matter for images):
- **Scaled now**: `orderBy: "copies"`, `seenInLastDays: 7`, per vertical (`verticals: [...]`, 40-80 results).
- **Keeps paying**: `orderBy: "longest"`, `seenInLastDays: 7`.
- **Many advertisers run it**: `groupSimilar: "sameAngle"` with `orderBy: "mostDomains"` or `"mostAds"`; each group comes back with `groupAds`, `groupPages`, `groupDomains`. Grouping is slow on many ads: narrow by `verticals`, `languages` or `savedInLastDays` first. Groups are by angle (text), not by look: use them to find topics many advertisers pay for, then look at the images of a few `groupAdIds` to see which styles they use.
- **All verticals or markets in one call**: `limitPer: "vertical"` (or `"language"`, `"languageAndVertical"`) with `maxPerSection`. Countries are not known for scraped ads; the language stands in for the market (DE for DE/AT/CH, ES for ES/MX/LATAM).
- If your tool lacks a parameter (older connector), fall back to one call per vertical with `orderBy`.

**AdPlexity.** `get_adplexity_overview`, then `search_adplexity_ads` with `includeImageUrls: true`, `orderBy: "longest"`, `minDaysRunning: 60`, per vertical. Ads are kept 30 days after they were saved. Some page networks store blank placeholder images: skip those.

**Look at the images.** You must see them; text fields alone don't show a style.
- With a shell: download the image URLs and make contact sheets (e.g. 4×4 tiles labelled with copies and days), then view every sheet; open single images to understand a style.
- Without a shell: open the image links you can view, a few per style.
- Many ads: split the verticals over parallel subagents if your client has them, each with the same brief and its own output file, then verify the top styles yourself on a few examples each.

**Sort what you see into styles** and weigh the evidence: ads, **pages and domains** (one network often runs one creative on many pages), max copies (being scaled) and max days (keeps paying). Compare each style with the division's prompt names and descriptions (`list_image_prompts`): new, weakly covered, or already there.

**Do not copy** (common among the most-copied ads):
- fake UI: phone pop-ups, app or social post overlays, search boxes, fake link cards, "See prices / View course" chips and buttons
- official-looking notices: letters with stamps like "APPROVED", government crests, programme grids with ages and amounts
- prices, payments, "no credit check" and other credit or money claims in the image
- retailer, bank, agency or brand names and logos, storefronts, branded packaging
- health claims written on bodies, before/after, glamour or adult imagery, money piles

Write the findings as a ranked shortlist: style, exact look, verticals it fits, evidence, closest existing prompt, risk.

## Step 4: Build new prompts

**Plan the batch** before writing:
- Per scope you work on, usually 2-4 new prompts. More is not better: every new prompt shrinks every other prompt's share (see pool size).
- Prefer, in this order: (1) a variation of what already wins **in the same scope**, (2) a competitor style with strong evidence that fits the scope, (3) a fresh idea. A winning look moved to another vertical usually loses its edge: treat transfers as tests, not as sure things.
- Mark deliberate experiments (e.g. a style that goes against the division's own data) as tests in the plan and the record.
- Names: short camelCase with the scope first (`travelRouteMap`, `financeOfficeBanner`), unique in the division (check `list_image_prompts`).
- Show the plan (name, scope, look in one line, reference title) and get the user's yes before saving, unless the user already told you to save without asking. Save new prompts enabled unless the user wants them disabled for a manual try first.

**Write each prompt** following **arbo-generate-image-prompt**: the required structure, all placeholders, the BRANDS block word for word, the compliance block, and its quality review (no contradictions, topic-agnostic, vibe not blueprint, text load). For a batch:
- Load one enabled prompt **of the same scope** with `get_image_prompt` and reuse its top part (headline rules, CONTEXT, BRANDS, TEXT RULES, CREATIVE DIRECTION) and its COMPLIANCE block unchanged: they already fit that vertical. Write only the design sections for the new look. For a scope with no prompt of its own, start from a default prompt and adapt the CONTEXT line to the scope's topic.
- Check the design section against the compliance block of that scope: e.g. Sale and Cars compliance often forbids anything that looks like a shop listing or classified ad, so describe a "listing photo" style as an ordinary everyday phone photo.
- **A no-text image** (the headline only in the ad text, not on the image) is still an `Ad` prompt with all five placeholders: turn the HEADLINE section into context only ("This is the ad headline in {{LanguageName}}; Facebook shows it next to the image, so it must not appear in the image. Use it only to decide what to photograph.") and forbid all text in the design section. Treat it as a test.
- Every `save_image_prompt` needs `referenceTitle` and `referenceDescription`: a realistic headline and description for the scope.

**Save**: `save_image_prompt` per prompt (`vertical` or `theme` for the scope; omit both only for a default prompt). On a server error, check `list_image_prompts(nameContains)` before retrying, so there are no double copies. Keep the name → id list.

**Check the test images.** Every save queues one test image; it appears in `get_image_prompt` `testImages` within about 5-10 minutes. Look at every one:
- headline complete, spelled right, readable at feed size, placed as the prompt says
- no logos, brand or organisation names, invented prices or numbers, no extra text the prompt forbids (a common failure: the description printed under the headline)
- no fake buttons or UI, nothing the scope's compliance forbids
- for no-text prompts: no text at all

Fix a bad prompt by editing it (`get_image_prompt`, then `save_image_prompt` with its `promptId` and all variations) and check the new test image. Tell the user about small leftovers you accept.

## Step 5: Rotate and follow up

- Retire the proven losers from Step 2 once the user agrees (disable).
- Save the memory `Record` for the batch (see Shared memory) with a judge date in 4-7 days; small scopes need longer.
- **Judging a batch** (next cycle, or when asked): find its `Record`, run the batch check (#3) to see which prompts got traffic, then the prompt judge (#2) with `names` set to the batch, classify each new prompt (too young / loser / normal / winner), update the record's outcome, and feed the result into the next plan: winners become the DNA of the next prompts in that scope, losers are retired.
- Keep the pool lean: when a scope has many enabled prompts and some sit near the bottom for weeks, retire before adding.

## What has held in one division (Dec 2026): test it in yours

These are findings from earlier cycles in one division, not rules. Check them against your own data before relying on them.
- Real photos with the headline **on a real object or person** (handwritten note in hand, cardboard sign, shelf sign, selfie with a sign, key with a tag, fridge note) beat designed or editorial layouts (tabloid page, caption card, collage, brochure, glossy 3D, anatomy guide) by 20-40% CTR within the same vertical.
- A winning look moved to another vertical mostly lost its edge (index ~90-107 instead of 120-150).
- Some low-CTR Finance prompts had a very good ROI (59-94%): check ROI before retiring on CTR.
- **Country mix fooled us once**: against the scope average, a default "scenic poster" prompt looked worst in Finance and Health (about half the average CTR). Against other prompts in the same country it was clearly above average in Finance and only ~10% below in Health. It nearly got disabled for nothing.
- The handwritten note in hand is the steadiest winner: above the other prompts in about 3 of 4 adsets, in most scopes.
- New batches as a whole land around average (97-98): expect a few winners per batch, not a lift from the batch itself.
- Competitors' longest-running ads (up to 800+ days) in Shopping, Home and Real Estate are plain phone photos with no text on the image at all, the opposite of the first point. Worth a test, judged on CTR and ROI together.
- CTR per prompt swings 20-30 index points week to week; only both windows together are proof.

## Finishing

Tell the user, in a few short lines: what the judgement found (overall CTR and trend, the worst and best prompts), what was retired, what was built (count per scope, what looks), anything you accepted with small flaws, and when the batch will be judged. Put long tables in a file when the user works with files, and link it.
