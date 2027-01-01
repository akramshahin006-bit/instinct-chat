# Instinct Chat: setup

One page you open in a browser and type into. One Google Sheet holds the conversation. One Apps Script file serves the page and writes to the sheet. Nothing here talks to a model: your assistant reads the sheet and writes replies back into it.

Setup takes about ten minutes, once.

---

## 1. Copy the template

Open the template sheet and choose **Make a copy**:

https://docs.google.com/spreadsheets/d/1jW6-TBpFaTX8D7c0SiCTRd8Q_VhJmmwO1gxYCj1N3Uk/copy

The copy brings the script with it (Google copies a bound script along with the sheet). Keep "Copy comments and suggestions" unchecked; it does not matter either way.

You now own a sheet with two tabs:

- `conversations`: one row per tab on the page.
- `messages`: one row per message.

Leave the header rows alone. Do not rename the tabs.

## 2. Open the script

In your new sheet: **Extensions > Apps Script**. A project opens with two files:

- `Code.gs`: the server side.
- `Index.html`: the page.

If both files are there, you are done with this step. If the project is empty, the copy did not carry the script; copy the two files from the template's script project by hand.

Optional, one click: in **Project Settings**, tick **Show "appsscript.json" manifest file in editor**. The manifest is already set up. You do not need to edit it.

## 3. Deploy it as a web app

1. Top right: **Deploy > New deployment**.
2. Gear icon next to "Select type": choose **Web app**.
3. **Execute as**: `User accessing the web app`.
4. **Who has access**: `Anyone with a Google account`.
5. **Deploy**.

Google asks you to authorize the script the first time. Read the list, then **Allow**. It asks for four things:

- See your primary Google Account email address (the doorbell needs your address).
- Sheets: read and write this spreadsheet.
- Drive: create files and folders (the app puts attachments in its own folder).
- Gmail: send email as you (this is the doorbell, step 6).

If you have approved an older version of this app before and the permission screen does not appear, remove the app at https://myaccount.google.com/permissions and open the URL again. Google only shows the screen when it needs a permission the account has not granted yet.

## 4. Open your page

The deployment dialog shows a **Web app URL** ending in `/exec`. That is your page. Bookmark it, or add it to your phone's home screen.

The first time you open it, Google asks you to allow the app for your account: tap **Review permissions**, then **Allow**. If it also asks you to confirm it is you, use the prompt on your phone. After that the URL opens straight into the chat.

If you open the page and it says "Could not reach the chat service", the app is missing a permission: repeat the approval above.

That URL is the whole app. Anyone with a Google account can open it, but it runs as them against their own Drive and their own copy of the sheet, so it is not a door into yours.

## 5. Send something

Type in the box and press **Send**, or press the paperclip to attach a file. The message appears immediately and lands in the `messages` tab within a few seconds.

- `+` in the tab bar starts a new topic.
- A new topic takes its name from your first message.
- Attachments go to a Drive folder called **Instinct Chat attachments**, created next to your files. The message row keeps the file name, type, size, link and Drive file id.
- The page holds one file per message, up to 20 MB. Bigger files are refused before anything is sent, because the file travels through the page to the script.

## 6. The doorbell

Every message you send also sends you an email:

- Subject: `[instinct-chat] <conversation id> <message id>`
- From and to: you.
- Body: the conversation id, the message id, the attachment name and link if there is one, and the first 400 characters.

That mail exists so an assistant can wake up within seconds instead of polling. If the mail fails, the message is still saved: the doorbell never blocks a send.

## 7. How replies work

This is the whole contract. It is deliberately small so any assistant can follow it.

1. Read the `messages` tab.
2. Find rows where `role` is `user` and `answered` is not `TRUE`.
3. Write a reply as a new row:

| column | value |
| --- | --- |
| `id` | any unique id, for example `m-` plus 8 random characters |
| `conversation_id` | the same value as the row you are answering |
| `role` | `assistant` |
| `body` | your reply text |
| `created_at` | a timestamp, for example `2027-01-01T17:00:00Z` |
| `answered` | leave empty |
| attachment columns | leave empty |

4. Set `answered` to `TRUE` on the user row you just answered.

The page picks the reply up within about three seconds while a message is waiting, and within 45 seconds otherwise. No deploy, no refresh, nothing else to touch.

## 8. After you change the code

Edits in the editor are not live until you deploy them:

**Deploy > Manage deployments > pencil icon > Version: New version > Deploy.**

The URL stays the same.

## 9. What this does not do

- It does not call a model. Whatever answers you is your assistant reading the sheet.
- It does not share anything between people. Each person who copies the template gets their own sheet, their own Drive folder and their own URL.
- It does not store anything outside your Google account.
