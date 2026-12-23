# PSU Tender Digest

An n8n workflow that reads three Indian public-sector tender portals every morning, uses AI to sort and summarise each tender, and sends one digest to Telegram and email.

**Sources:** Coal India, BHEL, NTPC | **Built with:** n8n, JavaScript, Gemini API, Telegram Bot API, Gmail API

## The problem

A company that bids for government work has to keep checking several tender portals. Each check is repetitive, and a missed closing date is a lost chance. This workflow turns those checks into one message.

## How it works

```mermaid
flowchart LR
  A[Daily trigger<br/>9:00 AM IST] --> B[Config]
  B --> C1[Coal India<br/>fetch, parse, keep 3]
  B --> C2[BHEL<br/>fetch, parse, keep 4]
  B --> C3[NTPC<br/>fetch, parse, keep 3]
  C1 --> D[Merge]
  C2 --> D
  C3 --> D
  D --> E[Remove duplicates]
  E --> F[Gemini<br/>sector + summary]
  F --> G[Build digest]
  G --> H[Telegram]
  G --> I[Gmail]
```

## Sample output

Real output from a run on 23 December 2026 (4 of the 10 tenders):

| Source | Tender title | AI sector | AI summary | Closes |
| --- | --- | --- | --- | --- |
| Coal India | Renovation of old car garage and old SBI building including other allied works for accommodation of CISF at Dudhichua Project | Civil Works | Renovation of the old car garage and old SBI building, including allied works for CISF accommodation at the Dudhichua Project. | 08-Jan-2027 11:00 AM |
| BHEL | MACHINING OF ITEMS WITH BHEL MATERIAL | Mechanical | Machining of items using BHEL material. | 02-Jan-2027 01:45 PM |
| BHEL | FFD/SC/26123/202613561 | Unclear | The title does not describe the work. | 12-Jan-2027 01:30 PM |
| NTPC | Procurement of Spares of LP Dosing Pumps for NTPC Bongaigaon | Spares and Supplies | Procurement of spares for low-pressure dosing pumps for NTPC Bongaigaon. | 23-Dec-2026 06:00 PM |

When a title is only a code, the prompt tells the AI to answer "Unclear" instead of guessing.

## Problems solved along the way

- **The old scraping approach no longer worked.** The portals' old pages now show a login form with no tender table. The workflow reads the JSON feed that the new public home pages use.
- **The feed returned error 500 to n8n.** Requests needed the `Referer` and `Origin` headers that a browser sends automatically.
- **Free AI limits are small.** All tenders go to Gemini in one request per run, not one request each.
- **One portal can be down.** The digest names the failed portal and still sends the others.

## Run it yourself

1. In n8n, create a workflow, open the **...** menu, choose **Import from file** and pick [`workflow/psu-tender-digest.json`](workflow/psu-tender-digest.json).
2. In **Config**, set `telegramChatId` and `emailTo`.
3. Add your own credentials for Google Gemini, Telegram and Gmail.
4. Click **Execute**, check both messages, then **Publish**.

Full setup, every node explained, and troubleshooting: [docs/WORKFLOW.md](docs/WORKFLOW.md)

The file contains no keys. Never commit a workflow after typing your own chat ID or email into it.

## Limits

- Reads only the 10 newest tenders per portal and sends 10 in total, so it is not a complete tender list.
- Removes duplicates within one run only. The same tender can appear again the next day.
- Has no filter by industry, location or value yet.
- AI summaries are based on the title only. Always read the official tender document before acting.
- The portal feeds are public but not documented APIs. They can change without notice. Check each portal's terms before commercial use.

## Next steps

- [ ] Remember tenders between days and send only new ones
- [ ] Keyword filter by industry and location
- [ ] Alert when a message fails to send
- [ ] Host on a server so it runs with the laptop off

## Credits

Based on the idea in Rahul Joshi's YouTube tutorial, [This n8n Workflow Checks 3 Tender Portals So You Don't Have To](https://www.youtube.com/watch?v=3FPecxRwdNQ). This version has its own workflow file, data source, AI step and error handling, built with help from Claude.

By [Shivani Whachal](https://shivaniwac.github.io/my-portfolio)
