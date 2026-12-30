# Instinct Chat

A single dark page for talking to Instinct: one tab per topic, a `+` to start a new one, message history per tab, and a visible "waiting" state while a reply is on its way.

There is no API into Instinct. The page never talks to Instinct directly. It talks to a Google Sheet that lives on your own Google account, through a small Apps Script web app; Instinct reads the sheet on a check every few minutes and writes its replies back into the same sheet. That is why a reply can take a few minutes: it is a mailbox, not a live socket.

```
page (GitHub Pages)  ->  Apps Script web app  ->  Google Sheet  <-  Instinct (polling)
```

## What runs where

| Part | Where |
| --- | --- |
| Page | `index.html` in this repo, served by GitHub Pages |
| Endpoint | Apps Script web app `Code.gs` (see `appsscript/Code.gs`) |
| Data | Google Sheet "Instinct Chat" |
| Auth | Google Identity Services ID token, verified in the script against the allowed email |

The page is public but useless to anyone else: the script refuses every request whose ID token is not a verified Google token for the allowed account.

## Sheet schema

Spreadsheet: **Instinct Chat** (private to the account).

### `conversations`

| Col | Field | Notes |
| --- | --- | --- |
| A | `id` | `c-xxxxxxxx` |
| B | `title` | set from the first message, or "New chat" |
| C | `created_at` | ISO 8601 UTC |
| D | `updated_at` | ISO 8601 UTC |

### `messages`

| Col | Field | Notes |
| --- | --- | --- |
| A | `id` | `m-xxxxxxxx` |
| B | `conversation_id` | matches `conversations.id` |
| C | `role` | `user` or `assistant` |
| D | `body` | plain text, newlines kept |
| E | `created_at` | ISO 8601 UTC |
| F | `answered` | `FALSE` while a user message is unanswered; `TRUE` once replied to |

## The contract for the reply side (Instinct)

Instinct owns every row with `role = assistant`. The page only ever appends `role = user` rows.

1. Read `messages!A2:F` and keep rows where `C = user` and `F` is not `TRUE`.
2. For each, write the reply as a new row: `[m-<new id>, <conversation_id>, assistant, <body>, <ISO now>, TRUE]` — the `answered` cell of an assistant row is irrelevant but keep it `TRUE`.
3. Set the matching user row's `F` cell to `TRUE` (same row index in the sheet).
4. Optionally update `conversations!D` for that conversation to the reply time.

Nothing else needs to happen: the page polls the endpoint and shows any new assistant row in the right tab.

## The doorbell (instant wake instead of waiting for a poll)

Every message the page sends also emails the account owner, so a watcher can wake in seconds instead of polling:

- from: akramshahin006@gmail.com (the script runs as him, so the mail comes from his own address)
- subject: `[instinct-chat] <conversation id> <message id>`, for example `[instinct-chat] c-c7a1636b m-4f0ab3f5`
- body: the conversation id, its title, the message id and the message text

Filter on the subject prefix `[instinct-chat]`. Measured delay from pressing Send to the mail landing in his inbox: 2 seconds.

If the doorbell is ever missing, the fallback is a poll of `messages!A2:F` every 20-30 seconds.

## Running it yourself

1. Open the page, sign in with the Google account that owns the sheet.
2. `+` creates a tab. Type, Enter sends.
3. A message sits under a "waiting" line until Instinct writes its reply into the sheet.

## Deploying changes

- Page: commit to `main` in this repo; GitHub Pages serves it.
- Script: Apps Script editor → paste `appsscript/Code.gs` → Deploy → Manage deployments → edit → new version → Deploy. The `/exec` URL stays the same.
