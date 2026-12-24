---
name: arbo-own-media
description: Launch CK ads with the user's own finished image or video from their computer instead of an AI generated image. Uploads the file to CK over HTTP (get_media_upload_info gives the address), gets a mediaId, and uses it for a new title (submit_titles_for_generation, MediaId per title) or for a new adset of an offer that already runs (submit_adset_replicates_with_media, same or another account, optional budget and cost cap). Use when the user has a video or image file and wants to run it, asks for a video ad, says "use this video/image/creative", "upload this file", or wants an existing adset tried again with their own creative. Also explains how to tell video adsets from image adsets in the stats.
---

# Ads with your own image or video

CK normally generates the ad image itself. With this flow the user's own finished file is the ad: CK skips image generation, uploads the file to the traffic network and publishes the adset.

Always the same three steps:

1. **Upload the file** to CK over HTTP. The reply has a `mediaId`.
2. **Use the `mediaId`** for a new title or for a new adset of an existing title.
3. CK does the rest: upload to the network, wait until a video is processed, publish.

This skill needs the CK MCP tools, plus a way to send a file over HTTP (a shell with `curl`). The MCP connection determines the division; never work across divisions. The tool prefix differs per person, so refer to tools by their function name.

## What a file must be

- `jpg`, `png`, `mp4` or `mov`, up to 100 MB, one file per upload.
- **Finished.** CK uses it exactly as it is: no text is written on it, and it is not cropped, resized or translated. Image prompts and the separate primary text don't change it.
- Vertical 9:16 fits video on both networks. Tiktok sets its own limits on video length, size and shape and refuses files outside them.
- **Video runs on Facebook and Tiktok only.** Own images run on every network.
- One file per adset.

Look at the file with the user before launching when you can. The text in it must be in the language of the title and country, and it must match the title: a file made for another topic or language wastes the spend. The rules for ads also hold for what is shown in the file: we publish independent articles and sell nothing, so no seller voice ("we", "our offer"), no free delivery, financing or promo codes, no guaranteed results, prices or savings, and no "buy now" or "order now". If the file breaks this, tell the user before uploading.

## Step 1: upload

Call `get_media_upload_info`. It returns the exact address for this division and a ready command:

```bash
curl -sS -X POST -F "file=@/path/to/video.mp4" "<upload URL from get_media_upload_info>"
```

The address already contains the division, so nothing else is needed. Never build it yourself and never reuse one from another division or conversation. The file itself can't be sent through an MCP tool.

A good reply:

```json
{ "mediaId": "…", "type": "Video", "url": "https://…", "deletedIfUnusedAfterUtc": "…" }
```

A failed one has `error` with the reason (unknown file type, too large, unknown division).

- **An upload that is not used within 24 hours is deleted.** Upload right before launching. When a submit says the media does not exist, upload the file again and use the new id.
- One `mediaId` can be used for several titles and adsets. Every ad gets its own copy, so don't upload the same file twice.

**When you can't upload yourself.** Some chats (for example Claude on the web) can't reach the address or can't read the user's file. Don't keep retrying: give the user the ready command with their file name in it, ask them to run it in a terminal, and continue with the `mediaId` they paste back.

## Step 2a: a new title with the file

Use `submit_titles_for_generation` and set `MediaId` on the title. Everything else works as for any other title (the **arbo-title-creator** skill has the full rules for titles, affiliates, tags, budgets and start times).

```json
{
  "titles": [
    { "Vertical": "Travel", "CountryCode": "DE", "LanguageCode": "de", "Title": "<native title>", "TitleInEnglish": "<english>", "AffiliateName": "<exact affiliate name>", "MediaId": "<mediaId>" }
  ],
  "tagName": "t:ownVideoTravelDe"
}
```

- Without `AccountName` the title launches on Facebook. For Tiktok the user names a Tiktok account.
- A title with a video for a Taboola or AdsPopin account is rejected.
- `MediaId` can't be combined with `generationType` `PrepareArticle`, which makes no ads.
- Titles in one batch can mix own files and generated images: only those with a `MediaId` use a file.
- If the title waits for review, the file is kept with it and used when the user submits it.

## Step 2b: a new adset for an existing title

Use `submit_adset_replicates_with_media`. It makes a new adset for the same article and country as the given adset, with the user's file. The original adset is not changed.

| Field | Meaning |
|---|---|
| `adsetId` | The adset to take the offer from. |
| `accountName` | Account of the new adset, exactly as in `get_traffic_accounts`. **It may be the account the adset already runs in**, or another account of the same type, also on another network the affiliate supports. |
| `mediaId` | From the upload. |
| `budgetUsd` | Optional daily budget in **USD**, 1.5 to 300. Empty = the division's default launch budget. Tiktok adsets get at least 20 USD. |
| `costCap` | Optional cost cap in **cents**, 2 to 350. Empty = no cap. |
| `startAtNewDay` | Optional, default false. Only when the user asks for it. |
| `comment` | Short reason, for example "own video against the generated image on a proven offer". |

`tagName` is required and `forceAdditionalReview` is optional, as in all adset actions. The **arbo-adset-actions** skill has the rules for accounts, tags, comments and pending actions; they apply here too. One adset can be used once per call, and only when it has no pending action. To try two files on the same offer, submit the second after the first was executed, or start it from another adset of that offer.

## Before you submit

Both ways create **real adsets that spend money**. Show the user the exact list: file name and type, title or adset, country, account and network, daily budget, cap if any, tag, and the total new daily budget. Submit only after a clear yes to that list. Upload first or after the yes, but remember the 24 hours.

Both submits are all or nothing: one invalid row rejects the whole list, and nothing is created.

## After the launch

The new adset shows up in the stats only after the file is uploaded and published. A video takes longer than an image, because the network has to process it first. The network also reviews the ad as usual.

**Image or video in the stats.** Every adset has `CreativeType`, `Image` or `Video`. Adsets are `Image` unless they were launched with an own video. An own image is `Image` too, so use the tag to find those. In queries: `adsets.Where(x => x.CreativeType == AdsetCreativeType.Video)`. In presets: `creativeTypes`. On the Stats page there is a filter "Image or video" and a badge that is switched on under Indicators.

**Copies.** A duplicate or a clone of a video adset in the same account keeps the video. A normal replicate or a transfer to another account does **not**: CK makes a new generated image there, because it can't make videos. To move a video to another account, use `submit_adset_replicates_with_media` with the file (upload it again if the id is gone).

**Judging.** Compare a video with image adsets of the same offer, country and network over the same days, not with the division average. One adset says little; wait for enough spend before calling it.

## Common mistakes

- Putting the file or its public link into a tool. Tools only take the `mediaId`.
- Uploading a day early. Unused files are gone after 24 hours.
- Sending a video to a Taboola or AdsPopin account.
- `costCap` in dollars. It is cents in `submit_adset_replicates_with_media`, but `CostCap` in `submit_titles_for_generation` is dollars.
- Using a plain replicate and expecting the video to come along.
- Launching without a clear yes.
