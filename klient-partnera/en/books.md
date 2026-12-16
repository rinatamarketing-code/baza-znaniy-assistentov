# Contacts

All your contacts are on one page, «Contacts», in one full-width table. This is the **«Address book»** module: the basic package is included in the plan. At the top there are four tiles: **All contacts**, **Agreed to campaigns**, **Without consent** and **Stop list**. Click a tile to see that list.

Below the tiles is the **«Books:»** row: **All contacts**, your books and subscriber books (**WhatsApp subscribers**, **Subscribers @bot**), each with the number of contacts. Click a book to see only it. On the right is the **«+ Book»** button. Subscribers fill themselves: consent in WhatsApp or «Start» in the bot. The stop list is a separate menu item, see [Stop list](stop.md).

For each person the table shows: name, channel (WhatsApp, Telegram or Aitu icon), number or username, status (**consented**, **no consent**, **unsubscribed**) with where they came from below it, tags, books and **last contact** — the date of the last message in the chat. Above the table there is a search (by name, number, username and tag) and the **Channel**, **Consent** and **Tag** filters.

## Contact card

Click a name in the table to open the contact card. It shows:

- **Data:** number, Telegram, country, tags, books, since when the contact is in the base;
- **Consents and opt-outs by channel:** whether there is WhatsApp consent and who gave it, bot subscription, stop list entries (where it applies, what it stops, reason, when). The cabinet owner can take a contact off the stop list with **«Restore»** and a reason;
- **Note.**

Buttons at the top: **«Open conversation»** (if the person has written before), **«Edit»** (name, tags, note) and **«To stop list»** (with a reason). All changes go to the log.

## Tags and actions on selected contacts

Tags are short labels like «vip» or «debtor». A contact can have up to 20 tags. Filter the table by tag or find a tag with the search.

Tick contacts: the **«Selected N»** bar appears with actions:

- **«To book…»** — add to one of your books; **«Remove from book»** — when a book is open;
- **«+ Tag»** — add a tag; **«Remove tag»** — when the tag filter is on;
- **«Mark consent»** and **«Ask for consent»** — as before;
- **«To stop list»** — with a reason; they stop receiving advertising in all channels;
- **«Clear selection».**

Each action on selected contacts is one log entry: what was done, how many contacts and with which book or tag.

## Extended package

Connected separately, by plan. Without it everything works as described above.

- **Conditions and segments.** Below the filters there is the **«Conditions:»** row and the **«+ Condition»** button: tag, advertising (allowed, no consent, on the stop list), channel, country, book, last message (within or long ago, in days), date added and any field (equals, contains, greater, less, empty). Conditions apply together. Press **«Save as segment»**: the segment appears in the «Books» row marked «segment». It updates itself: a new matching contact gets into it without manual work. Members are collected again on save and before every campaign, and it can be chosen as recipients. You cannot add or remove contacts in a segment by hand. All segments are in the **«Segments»** menu item: there you can edit conditions, update members or delete a segment.
- **Views.** The **«Views:»** row above the books. Choose filters and conditions and press **«Save as…»**: the set is saved under its own name for all company staff.
- **Fields and tags.** The **«Fields and tags»** menu item. A typed field (text, number, date, list) checks the value. A field from a file with the same name is picked up automatically. A field can be renamed (values are kept) or archived. Company tags can be renamed or deleted for all contacts at once. The **«Columns»** button shows fields in the table, **«Field…»** in the selection bar writes one value to all selected.
- **Duplicates.** The **«Duplicates»** button at the top. These are contacts with the same name that do not have two different numbers or two accounts in one channel: for example, a person wrote both in WhatsApp and in Telegram. **«Merge»** — choose the main contact. Chats, books, tags, fields, consent and the stop list move to it, the second one is deleted.
- **The contact card** gets a **«Fields»** block (with «Edit fields») and **«Contact history»**: when, channel, incoming, outgoing or campaign, the number's department, status. The chat text is only in «Chats».
- **Upload from Excel.** In «Upload from file» you can choose an .xlsx file. The first sheet is taken, then everything works as with CSV.

All actions are logged: segments, views, fields, tags, merging and segment updates by the platform.

## Create a book and upload contacts

1. Click **«+ Book»** and give it a name.
2. Click **«Load from file»**, choose the book and the file. An export from Excel or Google Sheets works.
3. The platform detects the separator and matches the columns (number, name, extra fields). Check the matching.
4. Look at the preview: how many contacts will be added and updated, how many errors, duplicates and stop-list numbers. If numbers from the file are already in your contacts under a different name, the platform shows how many and asks: **keep the current names** or **replace with the names from the file**. When you add a single contact and the number already exists, the platform asks: "This number already exists as "Aigul". Replace the name?"
5. Confirm that **you have consent** from these people to receive messages. The import won't run without this tick.
6. Click «Upload».

**If the number is hidden.** A WhatsApp user can hide their number. In that case, put their username in the file instead (the “Username” column, e.g. `@aidana`) or a BSUID from your own database. The platform finds a person by username itself if they have already written to you. BSUIDs you uploaded are shown in the book and in the export. Other BSUIDs are not shown.

Numbers are converted to international format: for example, `8 701 …` for Kazakhstan and Russia becomes `+7 701 …`.

## Other actions

- **«+ Contact»** — one contact by hand, into the chosen book.
- **«Export»** — exports the list currently on screen: the whole book, all contacts, or only those with consent, without consent, or of one channel. Choose the fields (number, name, channel as a word — WhatsApp or Telegram, consent, stop list, book fields such as city or amount), their order and names, and save the set as a template. The file opens correctly in Excel. More in [Detailed report](det.md#vygruzka-csv).
- **«Create campaign»** — go to a new campaign.
- **«Rename»**, the cross in a row — remove from the book.
- **«Delete book»** — owner only, confirmed with the company name and a code.

## WhatsApp subscribers and the stop list

Every account has these books, and they fill themselves. They cannot be renamed or deleted.

- **WhatsApp subscribers** — everyone with consent to campaigns. A person gets here after pressing «Yes» on the consent question, or when you mark consent manually or on import.
- **Stop list** — everyone who unsubscribed: wrote «STOP», answered «No», pressed «Unsubscribe», blocked the bot. Anyone who unsubscribes leaves the subscribers automatically.

Under the «consented» status the table shows **who gave consent**: «confirmed themselves» (the «Yes» button) or «marked by the business» with the employee's name. The same is shown in the contact card, in the export and in the API.

You can add people to «WhatsApp subscribers» by hand, stating where the consent comes from. The cross in this book withdraws consent.

## Telegram subscribers

Every Telegram bot has its own book **«Subscribers @bot»**, kept by the bot itself: everyone who pressed «Start» or wrote to the bot gets here. Choose them for a Telegram campaign: it goes only to those who wrote to the bot. Anyone who blocks the bot or unsubscribes goes to the stop list marked «blocked the bot». If the person unblocks the bot and writes again, they return to the subscribers.

You cannot add or remove people in this book by hand. You can export it.

## Contacts without consent

The **«Without consent»** tile shows how many contacts don't receive marketing campaigns. These are people who wrote to you in WhatsApp themselves, and contacts from files without the consent tick. Click the tile to open the list with numbers and where each contact came from.

If these people did give consent, tick them or click «Select all», then «Mark consent». State where the consent comes from and confirm. You can also mark consent for one contact in the chat, in the card on the right. Contacts on the stop list are not in this list: they unsubscribed themselves.

## How to ask for consent

**Auto-reply with a question.** In the «Without consent» list, click «Configure» and turn on the auto-reply. When a person without consent writes to you first, they immediately get a question with «Yes, send them» and «No, thanks» buttons. It is charged at your plan's price like a normal reply. You can change the text and the button labels. A «No» does not affect the conversation: the person gets an answer to their question as usual. You can also ask one person from the chat: «Ask for consent with buttons» in the card on the right, while the 24-hour window is open.

**By template.** People who have not written to you recently get the question as a template. Select contacts and click «Ask for consent». You need a Meta-approved marketing template with two buttons: the first is consent, the second is decline. A ready-made text is provided and can be changed. It is a paid marketing message. You can ask a limited number of people per day, and the same person no more than once every 30 days.

Only ask people who know you by template: customers and buyers. If strangers tap «Block» or «Report», Meta lowers the number quality.

**What you see after the answer.** «Yes» — consent is marked automatically, with the source «reply to consent request» and the date. «No» or «STOP» — the contact goes to the marketing stop list. The tapped button is visible in the chat, and the answer in the contact card, the list and the export.

## Why consent matters

People who never agreed to receive messages complain, and Meta lowers the number's quality, cuts its limit or blocks it. Upload only people who gave consent: on your website, in store, in a contract.
