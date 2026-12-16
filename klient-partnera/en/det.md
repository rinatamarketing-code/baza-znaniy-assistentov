# Message log

The message log shows every outgoing message: to whom, when, which template, which campaign, the status, the error, the category and how much was charged.

If an outgoing WhatsApp message stays “queued” for a long time (more than 10 minutes by default), you will see “no status received” instead of the status. It means WhatsApp has not yet reported whether the message was delivered. Nothing is charged for such a message; if “delivered” arrives later, it is charged at that moment. Telegram has no delivery statuses.

Under the message type you see its **text** in full, as it was sent: for a template with the values filled in, for a message with buttons with the buttons in [brackets]. The text is visible to the account owner and everyone with access to Chats; in the CSV export it is a separate “Message text” column. Only the account owner sees codes in verification templates in full; other employees see `****` instead of the code.


## How to use it

1. Choose a period: Today, 7 days, This month, Last month or your own dates (as 01.11.2026).
2. If needed, filter by campaign, status or category. In the search you can enter a number, a name or an ID: message (`msg_…`), conversation (`cnv_…`) or broadcast (`bcs_…`).
3. **"Export CSV"** — a window opens where you choose what goes into the file (see below). The file opens in Excel.

<a id="vygruzka-csv"></a>
## CSV export: only the fields you need

In the "Export CSV" window:

- **Fields** — tick the ones you need: time, recipient, status, campaign, price and others. Fields not available to your role are shown with a lock 🔒 and will not get into the file.
- **Status and category** in the file are words in the export language: “accepted”, “delivered”, “read”, “not delivered”, “Marketing”, “Utility”. **Price** is filled in once the message is charged: for WhatsApp, after “delivered”. An accepted or sent message that is not yet delivered has an empty price.
- **Order and names** — change the column order with the arrows; you can rename a column to match your accounting system (for example "Price" → "Amount").
- **Optional fields** (off by default): **Channel** (WhatsApp or Telegram), **Sent by** (operator, broadcast, AI agent, API, auto-reply, incoming) and **Message text**, what the person received; for a template it is the main text with the values filled in, without the header and buttons. Text is available only to those with chat access, and exports with texts are recorded in the log.
- **IDs for support** (on by default): **Message ID**, **Conversation ID**, **Broadcast ID**, in the same form as on screen.
- **Full verification codes**: for the account owner only. For the owner the box is ticked by default and can be unticked; then codes in verification templates are replaced with `****`. Exports with codes are recorded in the log. Other employees do not have this box, and codes are always `****`.
- **Format** — Excel or Google Sheets, comma or dot for decimals, date format, header language.
- **Template** — save the set under a name to pick it in one click next time. "Only me" — for yourself; "The whole company" — the owner can save it. There may also be ready-made templates from the platform.

The file contains the rows matching the filters on the page. The window shows how many rows fit into one file; if there are more, export in parts, for example by month. Your last choice is remembered.

Via API: add `cols=at,to,status` or `preset=template number` to `GET /api/reports/detail.csv`. See the API documentation for details.

<a id="id-dlya-podderzhki"></a>
## IDs for support

Every message has an **"ID"** button. It shows the message ID, the conversation ID and the broadcast ID (if the message came from a broadcast). You can copy each one, and **"Copy all"** copies the IDs, time and status as one text. If something is wrong with a message, paste this text into your support request: with the IDs we will find the message and work out what happened. **"Open conversation"** takes you to the chat with this person.

The same IDs are in Chats (the "ID" button on a message and "For support" in the contact card) and in the CSV export.

## Statuses

Sent → Delivered → Read. "Error" means Meta did not deliver the message; the reason is written in plain language. Common errors are explained in the [FAQ](faq.md#oshibki-dostavki).

## Who sees numbers

The full number is shown to the owner and to operators with "See customer numbers" ticked (see [Users and roles](users.md#nomera-klientov)). Accountants, analysts and operators without this tick see a masked number, for example `+7 701 *** 40`.

 While a broadcast is still running, the reserved amount is shown at the top: it is charged for delivered messages, and the rest returns to your balance.

## Telegram

If you have a bot, a **"Telegram"** tab appears at the top. Choose a month.

- At the top are the totals: operator messages, broadcasts, AI, incoming and total charged. If the price changed during the month, the formula shows each price: “3 × ₸1,081 + 1 × ₸2.7025 = ₸3,245.70”. For SMS the quantity in the formula is parts: a long SMS of 3 parts at ₸1.0810 is “3 × ₸1.0810”.
- Below is the **list of messages**, as for WhatsApp: who, when, text, status, sent by (operator, broadcast, AI agent, incoming), the price actually charged and the "ID" button. Incoming messages are listed too, because your plan may have a price for them. Filter "All / Operators / Broadcasts / AI agent / Incoming", search by username, name or ID, and "Export CSV".
- **"By day and prices"**: the counter by day (click a day to see each broadcast, each operator and the AI), **what is paid in Telegram** on your plan, **"How it was calculated"** and **"Download Excel"** with the month by day.

## By department

If the Departments module is on, a department choice appears above the table: «All departments», «Company numbers» or a department. The table then shows messages of those numbers only. In the export you can add the «Department» column. The department is taken from the number: if a number is moved to another department, its earlier messages appear in the new department's report.
