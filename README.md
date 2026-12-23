# PSU Tender Digest

An n8n workflow that reads three Indian public-sector tender portals every morning, uses AI to sort and summarise each tender, and sends one digest to Telegram and email.

**Sources:** Coal India, BHEL, NTPC | **Built with:** n8n, JavaScript, Gemini API, Telegram Bot API, Gmail API

## The problem

A company that bids for government work has to keep checking several tender portals. Each check is repetitive, and a missed closing date is a lost chance. This workflow turns those checks into one message.

## How it works

```mermaid
flowchart LR
  A[Daily trigger<br/>9:00 AM IST] --> B[Config]
  B --> C1[Coal India<br/>fetch, parse]
  B --> C2[BHEL<br/>fetch, parse]
  B --> C3[NTPC<br/>fetch, parse]
  C1 --> D[Merge]
  C2 --> D
  C3 --> D
  D --> E[Keep only<br/>new tenders]
  E --> F[Gemini<br/>sector + summary]
  E -->|nothing new| G[Build digest]
  F --> G
  G --> H[Telegram]
  G --> I[Gmail]
  H --> J[Remember sent tenders<br/>and check delivery]
  I --> J
```

![The n8n workflow after a successful run](docs/images/workflow.png)

## Sample output

Real output from a full run on 23 December 2026. It read 30 tenders and delivered them to Telegram and email.

![Email digest with sector and summary for each tender](docs/images/email-digest.png)

<details>
<summary>The same digest on Telegram</summary>

<img src="docs/images/telegram-digest.png" alt="Telegram digest" width="420">

</details>

When a title is only a code, the prompt tells the AI to answer "Unclear" instead of guessing.

## Problems solved along the way

- **The old scraping approach no longer worked.** The portals' old pages now show a login form with no tender table. The workflow reads the JSON feed that the new public home pages use.
- **The feed returned error 500 to n8n.** Requests needed the `Referer` and `Origin` headers that a browser sends automatically.
- **Free AI limits are small.** All tenders go to Gemini in one request per run, not one request each.
- **One portal can be down.** The digest names the failed portal and still sends the others.
- **The same tenders came back every day.** The workflow now remembers what it delivered and sends only new tenders.
- **Green ticks hid failed messages.** A final check turns the run red if Telegram, email or the AI failed, after trying both channels.

## Run it yourself

1. In n8n, create a **new, empty** workflow, open the **...** menu, choose **Import from file** and pick [`workflow/psu-tender-digest.json`](workflow/psu-tender-digest.json).
2. In **Config**, set `telegramChatId` and `emailTo`. Optionally add `keywords`, such as `pump, road, civil`.
3. Add your own credentials for Google Gemini, Telegram and Gmail.
4. Click **Execute**, check both messages, then **Publish**.

Full setup, every node explained, and troubleshooting: [docs/WORKFLOW.md](docs/WORKFLOW.md)

The file contains no keys. Never commit a workflow after typing your own chat ID or email into it.

## Limits

- Reads only the 10 newest tenders per portal each run, so it can miss tenders on a busy day.
- Filters by words in the title only, not by location or value. Titles that are only codes will not match a keyword.
- AI summaries are based on the title only. Always read the official tender document before acting.
- The portal feeds are public but not documented APIs. They can change without notice. Check each portal's terms before commercial use.

## Next steps

- [x] Remember tenders between days and send only new ones
- [x] Keyword filter on titles
- [x] Turn the run red when a message fails
- [ ] Read more than the 10 newest tenders per portal
- [ ] Filter by location and value
- [ ] Host on a server so it runs with the laptop off

## Credits

Based on the idea in Rahul Joshi's YouTube tutorial, [This n8n Workflow Checks 3 Tender Portals So You Don't Have To](https://www.youtube.com/watch?v=3FPecxRwdNQ). This version has its own workflow file, data source, AI step and error handling, built with help from Claude.

By [Shivani Whachal](https://shivaniwac.github.io/my-portfolio)
