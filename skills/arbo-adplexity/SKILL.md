---
name: arbo-adplexity
description: Use AdPlexity ads as inspiration for new titles. AdPlexity is an ad intelligence service; CK pulls from it, every day (and when someone captures searches in the browser), Facebook image ads of other advertisers that send traffic to arbitrage (search feed / RSOC) networks such as Tonic, System1, Sedo or Predicto, so they are competitors running the same business. Also covers CK's own Facebook ad library scrape: image ads of competitor Facebook pages we follow. Explains what the data is and its filters, then finds the angles those advertisers keep running, checks them against this division and writes new titles (get_adplexity_overview, search_adplexity_ads, list_adplexity_pages, mark_adplexity_ads_used, inspire_titles_from_adplexity_ads, get_facebook_scrape_overview, search_facebook_scrape_ads, list_facebook_scrape_pages, mark_facebook_scrape_ads_used, inspire_titles_from_facebook_scrape_ads, find_similar_titles). Also groups scraped ads by angle, checks whether this division already ran an ad's angle lately, and schedules Imagine titles from chosen ads. Use when the user mentions AdPlexity, the Facebook ad library scrape or followed competitor pages, asks what arbitrage competitors or RSOC advertisers are running, wants title ideas or inspiration from AdPlexity or from other arbitrage advertisers, or asks which Facebook pages or sites are scaling arbitrage traffic.
---

# AdPlexity title inspiration

You read the competitor ads that CK has saved (from AdPlexity and from CK's own Facebook ad library scrape), find the angles other arbitrage advertisers keep paying for, and turn them into new titles for this division.

**Needs:** the CK MCP tools. Nothing else: the tools read data CK has already saved, so they never call AdPlexity or Facebook and cost no AdPlexity credits. The "tested" check (`checkTested`, `find_similar_titles`) makes a tiny embedding call.

## What AdPlexity is

AdPlexity is a paid ad intelligence service. It crawls ads, follows them to their landing pages and detects which arbitrage network the landing page monetises with (search feed / RSOC partners like Tonic, System1, Sedo, DomainActive, Yahoo, Media.net, Codefuel, AFS, Predicto, Aporia, Inuvo, Compado...). Advertisers on these networks run the same model as us: an informational article whose revenue comes from search ad clicks. Their long-running ads are a free signal of which topics and hooks pay.

## What CK saves

Ads come in two ways:
1. A daily CK task pulls from AdPlexity:
   - only **Facebook image ads** (no videos);
   - only ads on a **known arbitrage network** (ads AdPlexity could not attribute to a network are skipped);
   - only ads that had already been **running at least 3 days** when pulled;
   - **newest first**, stopping at the first ad already saved, within a **monthly AdPlexity credit budget** (about 1 credit per ad). `get_adplexity_overview` shows the budget and what was spent.
2. People browsing AdPlexity search with a browser extension that captures every search result they see and sends it to CK. These ads follow the searches people ran (any filters), cost no credits, and have no landing page link of their own (their Facebook page's link is used when known).

Ads whose caption (display link) is just facebook.com are skipped in both ways and deleted if already saved: they have no real destination to learn from.

So the store is a sample of qualifying ads, not every ad on the market. Only image ads are kept. An ad already saved is never updated. **Ads are deleted 30 days after they were saved.**

Shortly after an ad is saved, CK analyzes it: it reads the text written on the image (OCR), detects the language from all of the ad's text, and classifies its vertical from all of the ad's text. Until then `imageText`, `language` and `vertical` are empty; `get_adplexity_overview` shows how many ads still wait (`notAnalyzedAds`).

Each saved ad has:

| Field | Meaning |
|---|---|
| `adId` | AdPlexity id of the ad |
| `title` | the ad headline |
| `description` | the ad primary text |
| `caption` | the display link / domain shown on the ad |
| `imageText` | the text written on the ad image, read by OCR. Usually the strongest inspiration of all fields (see below). Empty when the image has no text |
| `language` | ISO 639-1 code (`EN`, `DE`) detected from the headline, primary text and image text together, not from the countries the ad runs in |
| `vertical` | the topic, classified from all of the ad's text, as an exact **Coinis vertical name**: Auto, Beauty, Education, Employment, Finance, Health, Home Improvement, Law, Lifestyle, Miscellaneous, Real Estate, Services, Shopping, Technology, Travel. `Unknown` when the classifier was not sure |
| `countries` | country codes where AdPlexity saw it |
| `networks` | arbitrage networks detected on its landing page |
| `daysRunning`, `firstSeen` | how long it had run when saved, and when AdPlexity first saw it |
| `isActive` | whether the Facebook ad was still active when saved |
| `facebookPageId`, `facebookPageName` | the page that runs it |
| `landingPageUrl` | the advertiser's article. Its path and query (slug, `adtitle=`) usually spell out the article title. Looked up once per Facebook page, so most ads carry their page's link (`linkFromPage: true`); a few have none yet |
| `imageUrl` | link of the ad image, only when the search passes `includeImageUrls: true` (our stored copy once the ad is analyzed, AdPlexity's link before that) |
| `usedForTitles` | this division already used it (see step 6). Other divisions track their own |

`daysRunning` and `isActive` are a snapshot from the day the ad was saved; ads are not refreshed later.

**Image text is the most important field, and it is not reliable.**
- On arbitrage ads the text on the image is practically the title of the article the ad sends to: the headline and primary text are often short or generic, while the image carries the real hook. Weigh it above the headline and primary text when you look for angles and write titles.
- It is machine-read (OCR), so it can be wrong: misread letters and words, words that are not on the image at all, random text picked from the background (signs, logos, product labels, watermarks), lines in the wrong order or cut in half.
- It holds everything written on the image, not only the hook. Find the main message (usually the biggest text, the first line or a question, e.g. `ROOF REPLACEMENT COST`) and treat the rest as decoration: lists of states, cities or brands, button text ("See Prices", "Learn More", "Click Here"), prices, arrows and labels. For example `ROOF REPLACEMENT COST Texas See Prices Florida See Prices California See Prices` is the topic "roof replacement cost"; the states and "See Prices" are layout, not the angle (the list of places only tells you the ad targets several regions).
- Use it for the idea, never as exact wording. Trust it when it reads as a coherent sentence and agrees with the headline, primary text or landing page slug; ignore fragments that make no sense with the rest of the ad.

The ad `vertical` is a Coinis vertical name, a fixed list shared by every division. It is **not** this division's vertical or theme (see below): use it to narrow the ads to a topic, then map each angle to this division's own vertical or theme yourself.

### The ad verticals (both sources)

Every ad of both sources gets one of these, picked by an AI classifier from all of the ad's text (headline, primary text, caption, image text) by what the person who clicks ultimately wants: an ad about SUV models is Auto, about a trip is Travel, about dental implants is Health.

| Vertical | Covers |
|---|---|
| Auto | cars and vehicles: new or used cars, SUVs, trucks, EVs, motorcycles, models, prices, leasing, parts, maintenance |
| Beauty | beauty and fashion: cosmetics, skincare, hair, makeup, clothes, shoes, fashion trends, beauty treatments |
| Education | schools, universities, degrees, online courses, certifications, scholarships, studying abroad, language learning |
| Employment | jobs, careers, wages and salaries, hiring, job types, where to apply, work abroad |
| Finance | loans, credit cards, banking, insurance, investing, crypto, mortgages as a financial product, debt, taxes, pensions |
| Health | medical treatments, hospitals, clinics, doctors, dental, medications, therapies, conditions, senior care, hearing, vision |
| Home Improvement | renovation, solar panels, roofing, windows, heating, DIY, furniture, appliances, gardening, contractors |
| Law | laws and regulations, legal rights, lawyers, lawsuits, claims, compensation, immigration law |
| Lifestyle | fitness, yoga, coaching, hobbies, food, dating, pets, wellness, leisure activities |
| Real Estate | homes and apartments for sale or rent, property prices, neighbourhoods, housing markets |
| Services | local or online services: cleaning, moving, repairs, internet and phone plans, delivery, storage, pest control |
| Shopping | products to buy, consumer goods, electronics as purchases, online shopping, product comparisons, marketplaces |
| Technology | software, apps, gadgets, phones, computers, AI tools, internet, cybersecurity, tech how-tos |
| Travel | destinations, trips, holidays, cruises, flights, hotels, tours, tickets, travel packages |
| Miscellaneous | nothing else clearly fits |
| Unknown | the classifier's top pick was too weak to trust |

How to use them:
- Neighbours overlap (Services / Home Improvement, Finance / Real Estate for mortgages, Shopping / Technology for gadgets). When a topic sits on a border, filter with both verticals, or use `text` instead.
- `Unknown` and `Miscellaneous` ads are not junk: search them with `text` when a topic doesn't fit the list.
- An ad is classified once, shortly after it is saved, and never re-classified.
- Map to this division: a division vertical or theme (`get_verticals`, for example `Sale` or `Jobs`) is the division's own topic and has no Coinis name in the tool output. Pick the one or two ad verticals that cover it by the table above (e.g. a `Jobs` vertical ⇒ `Employment`; a `Solar` theme ⇒ `Home Improvement`), and narrow further with `text` when the theme is a small part of the vertical.

## Second source: the Facebook ad library scrape

CK also scrapes the public Facebook ad library itself, for the competitor pages it follows.
- Pages come in by hand, from AdPlexity pages and from a probe: a page or domain is looked at once in the ad library, dismissed when it has no active image ads, otherwise the pages running them are followed (a probed page also gets its landing domains probed once).
- Each followed page is scraped about once a day at most, a few screens of its active ads, most-shown first. Pages whose last scrape found no new ads are scraped less often. A page with no active ads is paused (not scraped) and its saved ads are deleted.
- People can also scrape a landing domain by hand: its ads come in, and unknown pages running them are followed.
- Only **image ads** are kept (carousels keep the first card's image); video ads and product-catalog ads are skipped.
- Only ads that have been **running at least a minimum number of days** (admin setting, 5 by default) are saved; younger ones are saved by a later scrape once they are old enough. Ads without a start date are saved anyway.
- An ad is saved once, the first time it is seen; its content is never updated. Ads that stopped running are deleted when a scrape reads the page's whole active list and they are not in it, so every saved ad was running when its page was last fully read. Big pages are rarely read in full, so some of their saved ads may have stopped. Otherwise ads are kept until their page is disabled; there is no 30-day limit.
- The image is copied when the ad is saved, then the same analysis as for AdPlexity runs: `imageText` (OCR), `language`, `vertical` (Coinis name). The image text rules above apply the same way.

Differences from AdPlexity:
- **No countries** and no arbitrage network per ad: use `language` for the market and the Facebook page or landing `domain` for the competitor.
- `startDate` / `daysRunning` come from Facebook (when the ad started), `copies` is how many copies of the same ad Facebook groups together (many copies = the advertiser is scaling it).
- `landingPageUrl` and `domain` are the ad's own link.

Fields of a scraped ad: `adId` (Facebook ad library id), `title`, `body`, `caption`, `imageText`, `language`, `vertical`, `startDate`, `daysRunning`, `copies`, `savedDate`, `lastSeenDate` (last scrape that saw the ad running; an ad not seen for a while has likely stopped), `facebookPageId`, `facebookPageName`, `landingPageUrl`, `domain`, `feedType`, `imageUrl` (only with `includeImageUrls: true`, our stored copy), `usedForTitles`.

`feedType` is the search feed of the ad's landing domain, found by CK opening it in a browser (rechecked every week) or set by a person when the check got it wrong: `Google` (Google AFS / RSOC related searches), `Yahoo`, `Bing`, or `Unknown` (the page opened but no known feed showed, often because the site hides it from visits that are not real ad clicks). It is empty when the domain is not tested yet. Use it to compare advertisers on the same feed as this division.

## Tools

- `get_adplexity_overview`: totals, ads not yet used by this division, first-seen date range, ads per network, per country, per vertical and per language, ads not analyzed yet, credit budget. Call it first.
- `search_adplexity_ads`: the ads. Filters (all optional, combined with AND):
  - `countries`: any of the codes, e.g. `["US","GB"]`;
  - `networks`: any of the names, partial and case insensitive, e.g. `["Tonic"]`;
  - `text`: searched in title, description, image text, caption and page name;
  - `languages`: any of the language codes, e.g. `["DE"]` (the ad's own language, a stronger signal than `countries` for which market the copy is written for);
  - `verticals`: any of the Coinis vertical names, exact, e.g. `["Home Improvement", "Finance"]`;
  - `facebookPageId`: one page's ads;
  - `minDaysRunning`: only ads that ran at least N days;
  - `firstSeenInLastDays`: only recent ads;
  - `unusedOnly`: **default `true`**, leaves out ads this division already used; `false` returns them too, flagged `usedForTitles`;
  - `orderBy`: `newest` (default) or `longest`;
  - `maxResults` (default 50, max 200) and `skip` for paging;
  - `includeImageUrls`: `true` adds `imageUrl` to every ad. Off by default to keep results small; turn it on only when the images will be looked at (for example as references for an image prompt);
  - `checkTested`, `testedDays`, `testedMinSimilarity`, `testedMaxMatches`: see "Was the angle tested?" below.
- `inspire_titles_from_adplexity_ads`: schedules Imagine titles from chosen ads, see "Imagine route" below.
- `list_adplexity_pages`: Facebook pages by number of saved ads, with the site they send to. Filters: `text` (page name or site), `minAds`.
- `mark_adplexity_ads_used`: marks ads as used by this division, with a note (reference or tag).

Facebook ad library scrape:
- `get_facebook_scrape_overview`: totals, ads not yet used by this division, saved date range, active and paused page counts, ads per vertical, per language, per landing domain and per domain feed (`adsPerFeedType`, only tested domains), ads not analyzed yet. Call it first.
- `search_facebook_scrape_ads`: the ads. Filters (all optional, combined with AND):
  - `text`: searched in title, body, image text, caption and page name;
  - `languages`, `verticals`: as for AdPlexity;
  - `facebookPageId`: one page's ads; `domain`: one landing domain;
  - `feedTypes`: any of `Google`, `Yahoo`, `Bing`, `Unknown` (feed of the landing domain; ads of untested domains never match);
  - `minDaysRunning`: only ads running at least N days (from their start date);
  - `startedInLastDays`: only ads that started running on Facebook in the last N days;
  - `savedInLastDays`: only recently saved ads (`1` = saved in the last 24 hours, "yesterday's ads");
  - `seenInLastDays`: only ads our scrape saw running in the last N days;
  - `unusedOnly`: **default `true`**, leaves out ads this division already used (with `groupSimilar`, a group with any used ad is left out as a whole); `false` returns them too, flagged `usedForTitles`;
  - `groupSimilar`: groups ads with a similar headline + body, same language only, and returns one ad per group with `groupAds` (ads in the group), `groupDomains`, `groupPages` and `groupAdIds` (the other ads of the group, newest first, at most 50). Levels: `sameAngle` (0.85), `rewordedCopy` (0.90, the same ad reworded), `sameTopic` (0.80). A group with many ads on many domains and pages is an angle the market scales: the strongest signal this source has. Grouping is slow on many ads (50,000 ads take about 90 seconds, and only the newest 50,000 of the filters are grouped): narrow with `savedInLastDays`, `languages` or `verticals` first;
  - `orderBy`: without grouping `newest` (default), `longest` (earliest start first) or `copies` (most copies first); with `groupSimilar` `newest` (default), `oldest`, `mostAds` (biggest groups first) or `mostDomains`;
  - `limitPer`: `language`, `vertical` or `languageAndVertical`: up to `maxPerSection` ads or groups (default 4, as on the CK page, max 50) for each language, vertical or pair, sections with most ads first, so one call covers every market and topic. `maxResults` still caps the total;
  - `maxResults` (default 50, max 200) and `skip` for paging (with `limitPer`, skipped in every section);
  - `includeImageUrls`: as for AdPlexity;
  - `checkTested`, `testedDays`, `testedMinSimilarity`, `testedMaxMatches`: see "Was the angle tested?" below.
- `inspire_titles_from_facebook_scrape_ads`: schedules Imagine titles from chosen ads, see "Imagine route" below.
- `list_facebook_scrape_pages`: followed pages, most recently scraped first, with saved ads count, status, last scrape and new ads found by it. Filters: `text`, `minAds`, `includeInactive`.
- `mark_facebook_scrape_ads_used`: marks scraped ads as used by this division, with a note. Ad ids of the two sources are different: mark each ad with the tool of its own source.

Titles:
- `find_similar_titles`: checks titles (each with its `language`) against this division's titles, see below.

All these tools only read, except the two mark tools (they only record usage) and the two inspire tools (they schedule Imagine titles for review; nothing is generated, published or spent). Adding pages, probes or one-off domain scrapes is done by people in CK. The scrape picks on its own which followed pages and landing domains to search next (only landing domains whose search feed is known: Google, Yahoo or Bing), favouring the ones that brought the most new ads recently.

Pull in pages of 50 to 100 and summarise; never dump hundreds of ads into the chat.

### Was the angle tested?

`checkTested: true` on either search adds `testedMatches` to every ad; `find_similar_titles` does the same for any titles you pass (your own candidates, image texts, slugs). A match is one of **this division's** titles that:
- is in the **same language** as the ad or title (titles are never compared across languages);
- **spent within the last `testedDays` / `days` days** (default 7, max 365), today included;
- is at least `testedMinSimilarity` / `minSimilarity` close in meaning. Levels: 0.90 same title (reworded or other numbers), **0.85 same angle (default)**, 0.80 same topic, 0.75 same theme.

Each match gives its similarity, title and English title, spend / profit / ROI in that window in total and per feed and traffic network, the date, country and feed it last ran on, and its lifetime spend / profit / ROI, article count and countries. Matches are listed most recently run first; at most `testedMaxMatches` / `maxMatches` (default 3, max 20) per ad.

Reading it:
- **No matches**: nothing like it spent in that window. Untested or not run lately, a candidate for a test. Raise `days` (30, 90, 365) when you need to know whether it ever ran.
- **Matches that lose** in the window: we tested it lately and it didn't pay; skip unless the ad brings a clearly different hook.
- **Matches that win**: the angle works for us; it is already running, so it is not a new test. Look for a new hook or a new country on the same angle instead.
- The ad's headline is compared (its image text first line when it has no headline). Headlines of arbitrage ads are often generic; when the image text carries the hook, check it with `find_similar_titles` too.
- Choose the window and threshold for the question: `days: 7` answers "did we run this lately", a lower `minSimilarity` (0.80) catches the same topic with another hook.

### Imagine route

`inspire_titles_from_facebook_scrape_ads` and `inspire_titles_from_adplexity_ads` do what "use as inspiration" does on the CK spy ads pages: an AI writes new titles from the angles of the given ads, and they land on this division's **Imagine page** under `referenceName` (the user title) for people to review. Nothing is generated, published or spent. Parameters:
- `adIds` (max 500; with `groupSimilar` pick the leader and, if useful, some `groupAdIds`) and `referenceName` (required, e.g. `fbs DE 2026-12-11`);
- titles are always in the language of each ad (one request per ad language, `titleCount` is the total, split by the number of ads per language);
- `countries`: optional, used per ad language: ads in a language these countries speak get their titles spread evenly over them, e.g. `["MX","CO","AR","GB","CA"]` sends ES ads to MX/CO/AR and EN ads to GB/CA. An ad goes to another country of the same language only when it is obviously for readers there (their programs, institutions, laws or currency); a country that is only the destination or topic (a Portuguese ad about scholarships in Germany) never changes the country or the language. Ads in other languages, and every ad when `countries` is empty, get a country that speaks the ad's language, picked from the ad;
- `titleCount` (default = number of ads), `rephraseCount` (default 0), `separatePrimaryText` (title from the ad headline, image text from the ad's image text);
- `ignoreUsedAds`: **default `true`**, ads this division already used are left out and returned in `skippedUsed`;
- `markAsUsed`: default `true`, the ads used are marked as used for this division (like the UI), so don't mark them again.

Use the Imagine route when the user wants titles to review in CK; write titles yourself (steps 4 and 5) when the user wants them here in the chat or submitted directly. Never submit or schedule without the user's go, unless you run as a routine whose instructions say so.

### Example: yesterday's scraped ads, untested angles

1. `search_facebook_scrape_ads` with `savedInLastDays: 1`, `groupSimilar: "sameAngle"`, `orderBy: "mostAds"`, `limitPer: "languageAndVertical"`, `maxPerSection` as needed, `checkTested: true` (default `testedDays: 7`, `testedMinSimilarity: 0.85`). Add `languages` or `verticals` when the scope is narrower, or when grouping is slow.
2. Keep groups with no `testedMatches` (or only old or small matches), favouring big groups on several domains and pages. Map each to this division's vertical or theme.
3. Show the list per language and vertical; on the user's go call `inspire_titles_from_facebook_scrape_ads` once per batch, with `countries` when the user names markets for a language (they only steer ads in the languages those countries speak).

## Shared memory

If the `memory_*` tools are available (see the **arbo-memory** skill): at the start call `memory_briefing` with your agent name and `scopeLinks` for the verticals/countries you will touch, follow active objectives (new titles fall under `new-titles`), and read the journal so you don't repeat another agent's titles. At the end, after a submit for generation, write one `Record` (count, verticals, countries, tag, sources, what you expect after about 3 days); as recommendations only, a `Journal` line. A review `Task` only if you are a routine that will judge the batch yourself. Before a new batch, search the records of earlier AdPlexity batches and judge the ones past their test window (add the `outcome`).

**Verticals and themes.** These are the same thing: the topic a title, article and adset belongs to. They are split into two kinds only for legacy reasons.
- A **vertical** is top level (`isTopLevel: true` in `get_verticals`), for example `Sale` or `Jobs`.
- A **theme** (`isTopLevel: false`) is a child of exactly one vertical, named in `parentVertical`. It narrows that vertical and can never go beyond its scope.
- Wherever a vertical name is asked for, a theme name works the same way: in title payloads, in the stats, and as `Vertical.Name` in queries. Names are unique across both kinds. Prefer the most specific entry that fits.
- In rare cases nothing fits. Don't force the closest vertical. Say so, and recommend a new top-level vertical with a PascalCase name and a one-sentence description. The user adds verticals by hand in CK. New themes are created with `create_theme`, only when the user explicitly asks.

## 1. Scope

Ask (or take from the request) which countries, languages, verticals or networks to look at. Default: the countries this division spends in (one stats query, see step 3) and `unusedOnly: true`.

## 2. Find the angles

1. `get_adplexity_overview` to see which networks and countries have data, and `get_facebook_scrape_overview` to see which languages, verticals and domains have data. Use both sources unless the user names one.
2. `search_adplexity_ads` for the scope, `minDaysRunning: 5` or more and `orderBy: "longest"` first: ads that keep running are the ones paying. Then a `newest` pass for fresh angles. For a topic, filter with `verticals` (Coinis names); for a market, combine `countries` with `languages`.
3. Signals, strongest first:
   - **the same article or angle run as many ads, by several pages or in several countries;**
   - a page with many saved ads (`list_adplexity_pages`) is scaling: look at its ads;
   - high `daysRunning`, still `isActive`;
   - in the Facebook scrape: many `copies`, a long `daysRunning`, the same angle across pages sending to one domain (`orderBy: "copies"` or `"longest"`).
4. For each angle note: the topic, the hook (what's replacing X, warning signs, how much it costs, what it may look like in 2027, a named city or public programme...), the markets, and what makes it concrete. Start from the `imageText`: it is usually the article title behind the ad, so it weighs more than the headline (skip it when it is garbled or random, see above). The landing page slug confirms it.
5. Map each angle to the most specific vertical or theme of this division (`get_verticals`). Note angles that fit no vertical, and sub-topics that are being scaled inside a vertical but that none of its themes covers. Propose those separately (parent vertical, PascalCase name, one or two sentence description, evidence); create a theme only when the user explicitly asks.

## 3. Check against the division

Only bring angles we don't already run. First use `checkTested: true` on the searches (or `find_similar_titles` on the image text hooks), see "Was the angle tested?". Then:
- Where it spends: one stats query (arbo-stat-queries skill) grouping 14 days by `Vertical.Name` and `Country` with spend and ROI. Place titles in verticals × countries that perform.
- Overlap: one query over 30 days matching each candidate angle as a regex on `Title` (all verticals), returning count, spend, ROI and two sample titles per angle. Skip angles already well covered; treat an angle that clearly lost for us as weak evidence when it only spent a few dollars.

## 4. Write titles

Follow **all** rules of the **arbo-title-creator** skill (hard rules, intellectual property, production-ready language, years, self-check). These rules are absolute, even when the AdPlexity ad breaks them:
- **Neutral third-party voice: no seller offers, no promises.** Every title is the headline of an independent informational article. We do not sell, ship, finance, book or provide anything. In any language, never:
  - speak as the seller or provider: "we", "our", "us", "my", "shop our", "we offer", "buy from us", "official sale";
  - mention a condition only a seller can give: free delivery or shipping, 0% financing, free returns, a warranty, promo codes, "in stock", free trial, "purchase conditions";
  - promise anything: guaranteed results or approval, savings, a price or availability the reader will get;
  - tell the reader to buy: "buy", "order", "shop", "book now", "apply now".

  Something free or covered by a public service or insurance ("Free eye tests on the NHS") is fine.
- **Finance topics, never loan offers.** Loans and credit are allowed as informational articles, never with an amount, duration, repayment term or rate.
- **Never name** a bank or other financial institution, a store, retailer or marketplace, a fashion or cosmetics brand, or a service chain. Use the generic subject.
- **No demographic targeting** ("over 60", "for seniors", ...), even though arbitrage ads use it constantly. Keep the subject, drop the audience.
- No prescription drugs, no emojis, no exclamation marks, no ALL-CAPS words.

AdPlexity copy is evidence of the angle, never text to copy. Rewrite every title in your own words, localise it to the target country and language with real local values, and spread the set across verticals and countries.

**Separate primary text (only when the user asks for it).** Then each title gets a `PrimaryText` (with `PrimaryTextInEnglish`) for the ad image. Follow the "Primary text" section of arbo-title-creator. These are hard rules:
- **Both from one ad.** The title is written from that ad's headline, `title` (from its `description`/`body` only when it has no headline), the primary text from the text on the same ad's image, `imageText`. Never combine texts of different ads. Keep the source ad id with every pair.
- **They must never differ in subject**: same topic, product or service, and place. The primary text never mentions anything the article named by the title would not cover. Read the primary text and then the title: one ad leading to one article.
- The ad has no text on its image, or the image hook doesn't fit the title: leave the primary text empty (the title then goes on the image). Never invent a hook.
- Image texts are full of seller offers, prices and calls to buy: keep only the hook, under the same hard rules as the title. Never copy it word for word.

Add a primary text column (native and English) to the table.

Show a table: #, vertical, country, title, English, source (AdPlexity or Facebook scrape, adIds, page, days running). Let the user drop or change rows.

## 5. Submit (only on the user's explicit go)

- **Default: recommendations.** `set_new_article_titles` with `referenceName: "claude-adplexity"`, unless the user names another reference. No money is spent; the automatic pipeline picks them up when the country × vertical performs.
- **Generation only when the user explicitly asks** to launch / generate ads: `submit_titles_for_generation`. It creates real articles and adsets that spend budget: say so once, and follow arbo-title-creator step 7 (affiliate for every title from `get_affiliate_providers`, never guessed; tag suggested as `t:adplexity-YYYYMMDD`; budget, cap, account, image prompt and search query only if the user gives them). Show the final list with affiliate and tag and get a clear yes.
- With a separate primary text, pass `PrimaryText` and `PrimaryTextInEnglish` on each title in either tool (both or neither).
- One invalid row rejects the whole batch: validate vertical names, country and language codes first. Titles failing the banned-word, brand or length checks are inserted and listed with a reason: the article keeps the title, and the ad image and ad texts get a compliant rewrite on import. Still write compliant titles yourself.

## 6. Mark the source ads

The inspire tools mark their ads themselves (`markAsUsed`, default true). After titles written here, right after a successful submit, call `mark_adplexity_ads_used` (AdPlexity ads) and `mark_facebook_scrape_ads_used` (scraped ads) with the adIds behind the accepted titles (leave out skipped ones) and a note with the reference or tag. Later runs with `unusedOnly: true` then bring only new material. Marking is per division; it never hides ads from other divisions.
