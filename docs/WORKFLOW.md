# Workflow, end to end

Every step of the PSU Tender Digest: what goes in, what happens, what comes out, and what to do when it breaks.

- [Summary](#summary)
- [Data flow, node by node](#data-flow-node-by-node)
- [Data at each stage](#data-at-each-stage)
- [What happens when something fails](#what-happens-when-something-fails)
- [Setup](#setup)
- [Troubleshooting](#troubleshooting)
- [Changing it](#changing-it)
- [Security and privacy](#security-and-privacy)
- [Known limits](#known-limits)

## Summary

| Item | Value |
| --- | --- |
| Runs | Every day at 9:00 AM, Asia/Kolkata |
| Reads | Coal India, BHEL and NTPC eProcurement portals |
| Keeps | 3 + 4 + 3 = up to 10 tenders per run |
| AI | Gemini 3.5 Flash-Lite, one request per run |
| Sends to | Telegram and Gmail |
| Stores | Nothing outside n8n's own execution history |

## Data flow, node by node

### 1. Trigger and settings

| Node | Type | What it does |
| --- | --- | --- |
| Daily Trigger 9 AM | Schedule Trigger | Starts the run with the cron rule `0 9 * * *`. The workflow time zone is `Asia/Kolkata`. |
| Config | Edit Fields | Holds `telegramChatId`, `emailTo` and `tenderOsUrl` in one place, so other nodes never need editing. |

### 2. Fetch, parse and limit (three parallel branches)

| Portal | Feed address | Kept |
| --- | --- | --- |
| Coal India | `https://coalindiatenders.nic.in/nggepnic_home_service/home/get-home-page-active-tenders` | 3 |
| BHEL | `https://eprocurebhel.co.in/nggepnic_home_service/home/get-home-page-active-tenders` | 4 |
| NTPC | `https://eprocurentpc.nic.in/nggepnic_home_service/home/get-home-page-active-tenders` | 3 |

Each branch has the same three nodes:

1. **Fetch (HTTP Request).** Sends a `POST` with the body `{}` and three headers: `Accept: application/json`, `Referer` (portal address ending in `/`) and `Origin` (same address without the `/`). Without `Referer` and `Origin`, the portals answer with error 500. Timeout is 30 seconds, with 3 tries, 5 seconds apart. No login is used.
2. **Parse (Code).** Reads `latestTenders.latestTendersList`, cleans extra spaces, and gives every portal the same field names. If the portal failed, it outputs one marker item with `portalError` instead.
3. **Limit.** Keeps the first 3, 4 or 3 tenders in the order the portal lists them.

### 3. Merge and clean

| Node | Type | What it does |
| --- | --- | --- |
| Combine Sources | Merge (append, 3 inputs) | Joins the three lists. |
| Dedupe This Run | Code | Removes failure markers, then keeps one copy of each reference number + title. If no portal gave any tender, it stops the run with a clear error. |

### 4. Optional: Tender OS

| Node | Type | What it does |
| --- | --- | --- |
| Shape for Tender OS | Code | Renames fields and converts dates such as `04-Jan-2027 11:00 AM` to `2027-01-04T11:00:00+05:30`. |
| Send to Tender OS | HTTP Request, switched off | Can post each tender to another system. Set `tenderOsUrl` in Config, then activate the node. |

This side branch does not affect the digest.

### 5. AI sector and summary

| Node | Type | What it does |
| --- | --- | --- |
| Summarize with Gemini | HTTP Request | Sends all tenders as one numbered list to `gemini-3.5-flash-lite` and asks for a JSON array. Runs once per workflow run. Timeout is 90 seconds, with 3 tries. |
| Parse Gemini Output | Code | Matches each answer to its tender by number. A tender with no answer keeps "Unclear" and "AI summary unavailable." |

Allowed sectors: Civil Works, Mechanical, Electrical, Mining, IT and Software, Manpower and Services, Spares and Supplies, Transport, Other, Unclear.

The prompt also tells the AI to use only the title, never guess value, eligibility or quantity, and answer "Unclear" when the title is only a code.

### 6. Build and send

| Node | Type | What it does |
| --- | --- | --- |
| Build Digest Message | Code | Creates the subject, the Telegram text and the HTML email table. Adds a warning line for each failed portal. |
| Format for Telegram | Code | Splits long digests into messages of about 3,900 characters, always between tenders. Telegram's limit is 4,096. |
| Telegram Send Digest | Telegram | Sends to `telegramChatId`. |
| Send Email Digest | Gmail | Sends the HTML table to `emailTo`. |

## Data at each stage

**From a portal:**

```json
{ "tenderTitle": "MACHINING OF ITEMS WITH BHEL MATERIAL", "referenceNo": "X/6610/2026/1344/U/1", "closingDate": "02-Jan-2027 01:45 PM", "BidOpeningDate": "02-Jan-2027 02:30 PM" }
```

**After parsing:**

```json
{ "source": "BHEL", "title": "MACHINING OF ITEMS WITH BHEL MATERIAL", "referenceNo": "X/6610/2026/1344/U/1", "closingDate": "02-Jan-2027 01:45 PM", "bidOpeningDate": "02-Jan-2027 02:30 PM", "portalUrl": "https://eprocurebhel.co.in/" }
```

**After the AI step, two fields are added:**

```json
{ "sector": "Mechanical", "summary": "Machining of items using BHEL material." }
```

## What happens when something fails

| Failure | Result |
| --- | --- |
| One portal is down | The digest still goes out and names the failed portal |
| All portals are down | The run stops with an error and no digest is sent |
| Gemini fails | The digest goes out with "AI summary unavailable." |
| Telegram fails | The email still goes out |
| Gmail fails | The Telegram message still goes out |

**Watch out:** the send nodes continue after an error, so n8n shows a green tick even if a message failed. Open the node's **Output** to be sure. Telegram success shows a `message_id`, and Gmail success shows a `threadId`.

## Setup

### Gemini
1. Create a key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. In **Summarize with Gemini**, create a Google Gemini credential and paste the key.

### Telegram
1. Message [@BotFather](https://t.me/BotFather), send `/newbot` and copy the token.
2. Open your new bot's chat, press **Start** and send any message.
3. In a browser, open `https://api.telegram.org/bot<TOKEN>/getUpdates` with your token in place of `<TOKEN>`.
4. Copy the number after `"chat":{"id":` into `telegramChatId` in **Config**.
5. Add the token as a Telegram credential in n8n.

### Gmail
1. In Google Cloud, create a project and enable the **Gmail API**.
2. Set up the OAuth consent screen with the audience **External**.
3. Create an OAuth client of type **Web application**. Paste n8n's **OAuth Redirect URL** under **Authorized redirect URIs**.
4. Either add your address under **Audience > Test users** (the login expires after 7 days) or complete **Branding** and publish the app.
5. Paste the Client ID and Secret into a Gmail OAuth2 credential in n8n, then click **Sign in with Google**.
6. Set `emailTo` in **Config**.

### Go live
1. Click **Execute** and check both messages.
2. Click **Publish**. The schedule only runs after this.
3. If n8n runs on your own computer, it must be on, awake and running n8n at 9:00 AM.

## Troubleshooting

| What you see | Cause | Fix |
| --- | --- | --- |
| `500` from a portal | Missing `Referer` or `Origin`, or the portal is down | Check both headers in the Fetch node |
| `unexpected response format` | The portal changed its feed | Update the Parse node |
| `chat not found` | Wrong chat ID, or you never messaged the bot | Repeat Telegram steps 2 to 4 |
| `Unauthorized` in Telegram | Wrong or revoked token | Paste the current token |
| `redirect_uri_mismatch` | Google does not have n8n's exact redirect URL | Copy it from n8n into the OAuth client |
| `403 access_denied` from Google | App is in Testing and you are not a test user | Add yourself as a test user, or publish |
| `Unable to sign without access token` | Google sign-in was never completed | Click **Sign in with Google** in the credential |
| `429` from Gemini | Free limit reached | Wait, then run again |
| "AI summary unavailable." on every tender | The Gemini call failed | Read the error in its **Output** |
| Nothing arrives at 9:00 AM | Not published, or the computer was off | Check **Executions** in n8n |

## Changing it

| To change | Edit |
| --- | --- |
| Time | The cron rule in **Daily Trigger 9 AM** |
| Tenders per portal | **Limit** nodes, up to the 10 each feed returns |
| Sectors or summary style | The prompt in **Summarize with Gemini** |
| AI model | The model name in that node's URL |
| Add a portal | Copy one branch, change its addresses and name, and add an input to **Combine Sources** |
| Turn a channel off | Right-click its send node and choose **Deactivate** |

## Security and privacy

- Keys and tokens live in n8n credentials, not in this repository.
- Your chat ID and email address are stored in **Config**. Replace them with placeholders before sharing an export.
- Only tender titles, sources and reference numbers go to Gemini. On its free tier, Google may use that data to improve its products, so do not add private data.
- The `getUpdates` address contains your bot token. Never share a screenshot of it. If a token leaks, send `/revoke` to BotFather.

## Known limits

- Covers the 10 newest tenders per portal and sends up to 10, so it is not complete coverage.
- Does not remember tenders from earlier days.
- Does not filter by industry, location or value.
- Portals have no direct link per tender. Search the reference number on the portal.
- Summaries come from titles only and can be wrong. The official tender document is the source.
