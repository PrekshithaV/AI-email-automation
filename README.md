# AI-Powered Email Triage and Reply Assistant (n8n + Gemini)

An n8n automation that reads incoming Gmail messages, classifies and summarises them with an AI model, logs them in Google Sheets, labels them in Gmail, alerts me about urgent emails on Telegram, and drafts replies that are sent only after my explicit approval.

> Status: built and tested by the author with sample emails. Demo/test data only. Not tested with real customer inboxes.

## Problem

Shared and personal inboxes mix urgent requests, job applications, enquiries, follow-ups and spam. Sorting them by hand is repetitive, urgent emails can be missed, and there is usually no record of what came in or what was answered.

## Solution

Every new email goes through an automated pipeline:

1. Gmail Trigger detects the new email.
2. Gemini classifies it (Job Application, Important, General Enquiry, Follow-up, Spam), rates urgency, writes a short summary and says whether a reply is needed.
3. The result is logged in Google Sheets (one row per email, no duplicates).
4. A Gmail label is applied automatically.
5. High-urgency emails trigger a Telegram alert.
6. If a reply is needed, Gemini drafts one.
7. The draft is emailed to me with Approve / Disapprove buttons. Nothing is sent without approval.
8. The Sheet records the outcome (`Sent` or `Rejected`).

## Architecture

```mermaid
flowchart LR
  A["Incoming Gmail"] --> B["n8n Gmail Trigger"]
  B --> C["Gemini: classify and summarise"]
  C --> D["Code node: parse JSON"]
  D --> E["Google Sheets: log email"]
  D --> F{"Switch by category"}
  F --> G["Gmail: apply label"]
  D --> H{"Urgency is High?"}
  H -->|Yes| I["Telegram alert"]
  D --> J{"Needs reply?"}
  J -->|Yes| K["Gemini: draft reply"]
  K --> L["Email approval request"]
  L --> M{"Approved?"}
  M -->|Yes| N["Send reply, Sheet status Sent"]
  M -->|No| O["Sheet status Rejected"]
```

## Workflow summary

| Step | n8n node | Purpose |
|---|---|---|
| 1 | Gmail Trigger | Detect new emails (polling) |
| 2 | Google Gemini: Message a model | Classify, rate urgency, summarise (JSON output) |
| 3 | Code (JavaScript) | Parse the AI JSON safely, with a fallback if parsing fails |
| 4 | Google Sheets: Append or Update Row | Log each email, matched on `messageId` to avoid duplicates |
| 5 | Switch + Gmail: Add Label | Route by category and label the email |
| 6 | If + Telegram | Alert when urgency is High |
| 7 | If + Gemini | Draft a reply only when a reply is needed |
| 8 | Gmail: Send and Wait for Response | Human approval before sending |
| 9 | Gmail: Reply + Sheets update | Send approved reply, record status |
| 10 | Error Trigger workflow + Telegram | Alert on workflow failures |

## Data captured in Google Sheets

`messageId`, `threadId`, `date`, `from`, `subject`, `category`, `urgency`, `summary`, `needs_reply`, `confidence`, `reply_status`

## Tools and technologies

- n8n (workflow automation)
- Google Gemini API (AI classification and drafting)
- Gmail (trigger, labels, replies)
- Google Sheets (data store)
- Telegram Bot API (alerts)
- JavaScript (one Code node)
- JSON, APIs, OAuth credentials

## Design decisions

- Human in the loop: AI drafts are never sent automatically.
- Safe failure: if the AI returns unreadable JSON, the email is marked `Important` with `Low` confidence for manual review instead of being dropped.
- Duplicate protection: Sheets rows are matched on `messageId`.
- Prompt guardrails: the reply prompt forbids inventing facts and promising refunds, discounts or deadlines.
- Fail-visible: retries on AI nodes, plus a separate error workflow that alerts me on Telegram.

## Testing performed

Sample emails covering each category (Important, Job Application, Spam, General Enquiry, Follow-up), an empty-body email, a duplicate run, Approve and Disapprove paths, automatic (published) execution, and a deliberate error to test the alert.

| Test | Result |
|---|---|
| Category routing (5 categories) | Passed per author testing |
| Empty-body email | Passed per author testing |
| Duplicate run, single Sheet row | Passed per author testing |
| Approve sends reply, Disapprove sends nothing | Passed per author testing |
| Error alert on Telegram | Passed per author testing |

Screenshots are in `screenshots/`.

## Limitations

- AI classification can be wrong, especially for borderline emails. Confidence is recorded, and humans approve replies.
- Free Gemini tier has a daily request limit, so it suits demos and low volume only.
- Polling trigger means emails are processed within the poll interval, not instantly.
- Tested with sample data only.

## Cost

Gmail, Google Sheets and Telegram are free. Gemini has a free tier with daily limits. n8n Cloud is free during its trial and paid afterwards; self-hosting with Docker is an alternative.

## Security

- No API keys, tokens or credentials are stored in this repository.
- Credentials live inside n8n's credential store.
- The exported workflow JSON has been checked so personal email addresses and Telegram chat IDs are replaced with placeholders.

## Setup (summary)

1. Create an n8n account and import `workflow/email-automation.json`.
2. Create credentials: Gmail (OAuth), Google Sheets (OAuth), Gemini (API key), Telegram (bot token).
3. Create the Google Sheet using the headers in `docs/sheet-structure.md`.
4. Create the Gmail labels: `AI-Job Application`, `AI-Important`, `AI-General Enquiry`, `AI-Spam`, `AI-Follow-up`.
5. Replace placeholder email and chat ID values.
6. Publish the workflow.

## Repository structure

```
ai-email-automation/
├── README.md
├── workflow/
│   ├── email-automation.json        (sanitised export)
│   └── error-alert.json
├── prompts/
│   ├── classification-prompt.txt
│   └── reply-draft-prompt.txt
├── docs/
│   ├── architecture.md
│   ├── sheet-structure.md
│   └── test-results.md
└── screenshots/
```

## Possible improvements

- Use a Gmail push trigger or shorter polling for faster processing.
- Add a knowledge base so drafts can answer from approved company information.
- Add a dashboard on top of the Google Sheet.

## Author

[Your Name] · [LinkedIn URL] · [GitHub URL]
