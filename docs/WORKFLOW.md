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
| Reads per run | Up to 10 newest tenders from each portal |
| Sends | Only tenders it has not delivered before |
| AI | Gemini 3.5 Flash-Lite, one request per run |
| Sends to | Telegram and Gmail |
| Stores | A list of delivered tenders inside n8n, for 180 days |

## Data flow, node by node

### 1. Trigger and settings

| Node | Type | What it does |
| --- | --- | --- |
| Daily Trigger 9 AM | Schedule Trigger | Starts the run with the cron rule `0 9 * * *`. The workflow time zone is `Asia/Kolkata`. |
| Config | Edit Fields | Holds `telegramChatId`, `emailTo`, `keywords`, `maxPerPortal` and `tenderOsUrl` in one place, so other nodes never need editing. |

### 2. Fetch and parse (three parallel branches)

| Portal | Feed address |
| --- | --- |
| Coal India | `https://coalindiatenders.nic.in/nggepnic_home_service/home/get-home-page-active-tenders` |
| BHEL | `https://eprocurebhel.co.in/nggepnic_home_service/home/get-home-page-active-tenders` |
| NTPC | `https://eprocurentpc.nic.in/nggepnic_home_service/home/get-home-page-active-tenders` |

Each branch has the same two nodes:

1. **Fetch (HTTP Request).** Sends a `POST` with the body `{}` and three headers: `Accept: application/json`, `Referer` (portal address ending in `/`) and `Origin` (same address without the `/`). Without `Referer` and `Origin`, the portals answer with error 500. Timeout is 30 seconds, with 3 tries, 5 seconds apart. No login is used.
2. **Parse (Code).** Reads `latestTenders.latestTendersList`, cleans extra spaces, and gives every portal the same field names. If the portal failed, it outputs one marker item with `portalError` instead.

### 3. Merge and keep only new tenders

| Node | Type | What it does |
| --- | --- | --- |
| Combine Sources | Merge (append, 3 inputs) | Joins the three lists. |
| Pick New Tenders | Code | Drops duplicates (same portal, reference number and title), tenders without a chosen keyword, and tenders delivered on earlier days. Keeps up to `maxPerPortal` per portal. |
| Anything New? | IF | If there are new tenders, continues to the AI. If not, goes straight to a short "no new tenders" message, which proves the workflow ran. |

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
| Format for Telegram | Code | Splits long digests into messages of up to 3,900 characters (30 tenders became 3 messages), always between tenders. Telegram's limit is 4,096. |
| Telegram Send Digest | Telegram | Sends to `telegramChatId`. |
| Send Email Digest | Gmail | Sends the HTML table to `emailTo`. |

### 7. Remember and check

| Node | Type | What it does |
| --- | --- | --- |
| Collect Send Results | Merge | Waits for both channels. |
| Remember Sent Tenders | Code | If at least one channel delivered the digest, saves the tenders as sent. Forgets them after 180 days. |
| Check Delivery | Code | Stops with a clear error, which turns the run red, if a message or the AI failed or every portal was down. |

n8n saves this memory only for scheduled runs of a published workflow. Clicking **Execute** reads the memory but never adds to it.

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

| Failure | What you receive | Run |
| --- | --- | --- |
| One portal is down | The digest, naming the failed portal | Green |
| All portals are down | A message saying no portal could be read | Red |
| Gemini fails | The digest with "AI summary unavailable." | Red |
| Telegram fails | The email | Red |
| Gmail fails | The Telegram message | Red |
| Both channels fail | Nothing. The tenders are tried again next run if still in the feed | Red |
| Nothing new | A short "no new tenders" message | Green |

Open **Executions** in n8n to see red runs, then open **Check Delivery** to read the reason. Tenders delivered by one channel are not sent again by the other.

## Setup

### Import
1. Create a new workflow in n8n. The canvas must be empty.
2. Open the **...** menu, choose **Import from file** and pick `workflow/psu-tender-digest.json`.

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
1. Click **Execute** and check both messages. **Check Delivery** should be green.
2. Click **Publish**. The schedule only runs after this. The first scheduled run can send up to 30 tenders, and later runs send only new ones.
3. If n8n runs on your own computer, it must be on, awake and running n8n at 9:00 AM.

## Troubleshooting

| What you see | Cause | Fix |
| --- | --- | --- |
| `Node 'Config' hasn't been executed`, or node names ending in 1 or 2 | The file was imported onto a canvas that already had nodes | Import it again into a new, empty workflow |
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
| The same tenders appear each time you click Execute | Memory is saved only by scheduled runs | Normal. Publish the workflow |
| Always "no new tenders" | A keyword matches nothing, or nothing is new | Clear `keywords` in **Config** |

## Changing it

| To change | Edit |
| --- | --- |
| Time | The cron rule in **Daily Trigger 9 AM** |
| Tenders per portal | `maxPerPortal` in **Config**, up to the 10 each feed returns |
| Topics | `keywords` in **Config**, separated by commas. Leave blank for all |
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

- Reads the 10 newest tenders per portal each run, so a busy day can push some out before the next run.
- Keywords match the title only. Tenders whose title is only a code will be skipped when a keyword is set.
- Does not filter by location or value.
- A red run shows in n8n only. It does not send a separate alert.
- Portals have no direct link per tender. Search the reference number on the portal.
- Summaries come from titles only and can be wrong. The official tender document is the source.
