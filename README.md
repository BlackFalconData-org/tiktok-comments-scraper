# TikTok Comments Scraper

Extract structured data from [TikTok](https://tiktok.com) — Collect the comments and replies of TikTok videos, profiles, hashtags and sounds with text, likes, date, language and author. Filter by word or date, add a keyword summary for every video and export as JSON, CSV or Excel.

**[TikTok Comments Scraper on Apify →](https://apify.com/blackfalcondata/tiktok-comments-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Detail enrichment** — Fetch structured metadata for each comment.

**Incremental mode** — Only get new or changed comments since your last run. Content hash per comment — no duplicates, no re-processing.

**Change classification** — Track unchanged across runs. Build audit trails of how comments evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N comments. Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare comments across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured comments from TikTok on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor comments, track trends, and analyze market dynamics with structured, deduplicated data from TikTok.

**Change monitoring**
Use incremental mode to monitor new and changed comments across scheduled runs.

**AI / LLM training data**
Structured JSON per comment is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "startUrls": [
    "https://www.tiktok.com/@tiktok"
  ],
  "maxResults": 100,
  "maxVideosPerSource": 10,
  "maxCommentsPerVideo": 0,
  "includeReplies": false,
  "maxRepliesPerComment": 50,
  "includeCommentKeywords": false,
  "includeDetails": false,
  "compact": false,
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "emitUnchanged": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startUrls` | array | `[]` | TikTok pages to read comments from: a video or photo post (tiktok.com/@username/video/123), a share link (vm.tiktok.com/…), a profile (tiktok.com/@username), a hashtag (tiktok.com/tag/cooking) or a sound (tiktok.com/music/name-123). Unsupported links are skipped; if none is supported the run stops with an input error. |
| `maxResults` | integer | `100` | Maximum number of rows in total for the run, replies included (0 = every comment found). |
| `profiles` | array | `[]` | Usernames, with or without @. Reads the comments of the newest posts of each profile. |
| `hashtags` | array | `[]` | Hashtags, with or without #. TikTok shows about 10 posts per hashtag (and per sound link), so use post or profile links for more. |
| `maxVideosPerSource` | integer | `10` | How many posts to read per profile, hashtag or sound, newest first for profiles (0 = all TikTok shows). |
| `maxCommentsPerVideo` | integer | `0` | How many comments to take from each video, not counting replies (0 = all). |
| `commentsNewerThan` | string | — | Only comments posted on or after this date. A date such as 2026-01-31 or a period such as "30 days". |
| `videosNewerThan` | string | — | For profiles, hashtags and sounds: only read posts published on or after this date. A date or a period such as "30 days". |
| `textContains` | array | `[]` | Only comments that contain at least one of these words or phrases. Upper and lower case count as the same. |
| `includeReplies` | boolean | `false` | Also return the replies below each comment. Every reply is a row of its own and points to its comment with parentCommentId. |
| `maxRepliesPerComment` | integer | `50` | Used when replies are included (0 = all). |
| `includeCommentKeywords` | boolean | `false` | Add one extra row per video with the words and phrases its comments use most, how many comments use each, and sample comments. A video gets no such row when no meaningful word appears in more than one comment. The row counts towards Max Results. |
| `includeDetails` | boolean | `false` | Add caption, hashtags, creator, views, likes, shares, saves, duration and cover of the video to each comment row. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against the previous run and return only new or changed comments. stateKey is optional: by default it is derived from the links, profiles, hashtags and words you enter, so different selections never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked selection. Leave empty to generate it from the input. |
| `emitUnchanged` | boolean | `false` | With incremental mode, also emit comments that have not changed since the last run. |
| `notifyOnlyChanges` | boolean | `false` | With incremental mode, only send notifications for new and updated comments. Has no effect otherwise. |
| `notificationLimit` | integer | `5` | Maximum number of comments included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

The full schema lists 55 fields. Output depends on your settings and the data available for each comment.

- `commentId`
- `text`
- `url`
- `isReply`
- `parentCommentId`
- `repliedToCommentId`
- `postedAt`
- `likeCount`
- `replyCount`
- `language`
- `isPinned`
- `isLikedByCreator`
- `isByCreator`
- `isHighPurchaseIntent`
- `imageUrls`
- `mentions`
- `authorId`
- `authorSecUid`
- `authorUsername`
- `authorDisplayName`
- `authorUrl`
- `authorAvatarUrl`
- `isAuthorVerified`
- `videoId`
- `videoUrl`
- `listingId`
- `id`
- `rowType`
- `finalUrl`
- `portalUrl`
- `inputSource`
- `videoPostedAt`
- `videoCommentCount`
- `videoCaption`
- `videoHashtags`
- `videoAuthorUsername`
- `videoAuthorDisplayName`
- `videoPlayCount`
- `videoLikeCount`
- `videoShareCount`
- `videoSaveCount`
- `videoDurationSeconds`
- `videoCoverUrl`
- `keywordCount`
- `keywords`
- `error`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`

---

## Sample output

One object per comment. Here is a real example from a production run:

```json
{
  "commentId": "7700000000000100000",
  "text": "This made my whole day",
  "url": "https://www.tiktok.com/@tiktok/video/7722257662485875999?cid=7700000000000100000",
  "isReply": false,
  "parentCommentId": null,
  "repliedToCommentId": null,
  "postedAt": "2026-12-23T22:19:39.000Z",
  "likeCount": 129,
  "replyCount": 2,
  "language": "en",
  "isPinned": false,
  "isLikedByCreator": false
}
```

*Truncated — full records contain 55 fields. See Output fields for the complete schema.*

**[Try TikTok Comments Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/tiktok-comments-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor start | $0.001 |
| Result | $0.000045 |

See the [actor on Apify](https://apify.com/blackfalcondata/tiktok-comments-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape TikTok?**
Use this actor on Apify to extract structured data from tiktok.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get TikTok data as JSON, CSV, or Excel?**
The actor writes each comment to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape TikTok?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check TikTok's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each comment gets a content hash. On subsequent runs, only new or changed comments are emitted — saving time, compute, and storage. Expired comments can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [TikTok Comments Scraper](https://apify.com/blackfalcondata/tiktok-comments-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
