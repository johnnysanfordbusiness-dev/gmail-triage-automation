# Sanford's Performance — Gmail Triage Automation

An n8n workflow that watches a Gmail inbox, uses Google Gemini to score and summarize incoming
emails, automatically drafts a reply for high-importance messages, and labels everything else for
later review.

## What It Does

Every new email that arrives in the connected inbox is read by Google Gemini, which scores it on
a 1–5 importance scale and writes a short summary. If the email is important (score ≥ 4), Gemini
also drafts a professional, performance-oriented, customer-focused reply, which is saved as a
Gmail draft for a human to review and send. If the email is not urgent (score < 4), it is simply
labeled "Review Later" so it doesn't get lost in the inbox but also doesn't demand immediate
attention.

The goal is to cut down the time Sanford's Performance staff spend triaging email by surfacing
what matters and pre-writing the first draft of the response.

## Workflow Architecture

```
Gmail Trigger
     │
     ▼
Analyze Email with Gemini (Basic LLM Chain)
     │            ▲
     │            │ ai_languageModel
     │   Google Gemini Chat Model
     ▼
Parse Gemini Output (Code)
     │
     ▼
Check Importance (Switch)
     ├── importance >= 4 ──▶ Create Gmail Draft
     └── importance <  4 ──▶ Add "Review Later" Label
```

- **Gmail Trigger** polls the inbox for new messages.
- **Google Gemini Chat Model** is the LLM credential/connection that powers the analysis step. In
  n8n, chat model nodes attach to a chain node via the `ai_languageModel` connection rather than
  running standalone — here it feeds **Analyze Email with Gemini**, a Basic LLM Chain node that
  holds the system prompt and sends each email's subject/from/body as the user message. The model
  is instructed to return only JSON: `{ importance, summary, draft_body }`.
- **Parse Gemini Output** (Code node) strips markdown code fences if present, parses the JSON,
  falls back to a safe default if parsing fails, and merges in the original message's
  `threadId`, `messageId`, `subject`, and `from` for use downstream.
- **Check Importance** (Switch node) routes on `importance >= 4` vs `< 4`.
- **Create Gmail Draft** fires for important emails — creates a draft reply in the same thread
  using `draft_body` from Gemini's output.
- **Add "Review Later" Label** fires for everything else — applies the Gmail label so the message
  stays visible but doesn't trigger a draft.

## Tech Stack

- **n8n** — workflow orchestration (Gmail Trigger, Code, Switch, and Gmail nodes are all built-in)
- **Google Gemini** (`gemini-1.5-pro`) via the `@n8n/n8n-nodes-langchain` LangChain integration
- **Gmail API** via OAuth2, for both reading mail and creating drafts/labels

## Setup Instructions

1. **Import the workflow**
   - In n8n, go to *Workflows → Import from File* and select `workflow.json`.

2. **Connect Gmail OAuth2 credentials**
   - Open the **Gmail Trigger**, **Create Gmail Draft**, and **Add "Review Later" Label** nodes.
   - Create or select a Gmail OAuth2 credential authorized for the Sanford's Performance inbox
     (replace the `GMAIL_OAUTH2_CREDENTIAL_ID` placeholder).
   - Required scopes: `gmail.readonly` (or `gmail.modify`), `gmail.compose`, and
     `gmail.labels`/`gmail.modify` for labeling.

3. **Connect the Google Gemini credential**
   - Open the **Google Gemini Chat Model** node.
   - Add a Google AI / Gemini API key credential (replace `GEMINI_API_CREDENTIAL_ID`).

4. **Create the Gmail label**
   - In Gmail, create a label named exactly `Review Later` (or update the `labelIds` value in the
     **Add "Review Later" Label** node to match an existing label's ID).

5. **Review the trigger filter**
   - The Gmail Trigger polls `in:inbox -in:chats` every minute by default. Adjust the `filters.q`
     query or poll interval to match desired volume/cost.

6. **Test before activating**
   - Send yourself a test email, run the workflow manually once, and confirm: a draft appears for
     important mail, and a label is applied for everything else.
   - Activate the workflow once verified.

## Business Context

Sanford's Performance is a customer-facing business where inbound email often includes service
requests, parts inquiries, and time-sensitive customer questions mixed in with low-priority
notifications and newsletters. This workflow lets the team:

- Respond faster to high-value customer emails by having a draft ready to review and send.
- Avoid losing track of lower-priority messages by labeling them instead of letting them sit
  unread.
- Keep a consistent, professional, performance-oriented tone in customer replies, since Gemini's
  system prompt anchors every draft to that voice.

No emails are ever sent automatically — drafts always require human review and send, keeping a
person in the loop for anything customer-facing.
