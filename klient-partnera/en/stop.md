# Stop list

The stop list holds people who don't want to receive **marketing** from you. Utility messages (order status, codes) still reach them. The stop list opens from the menu «Contacts» → «Stop list». It works for every client, even if the «Campaigns» module is not connected: it is a condition of campaigns and the law.

## How someone gets on the stop list

- **By themselves, automatically:**
  - sent a one-word message: «стоп», «отписаться», «stop», «unsubscribe», «тоқтату», «жазылымнан шығу», «abmelden» or your own words (see below);
  - tapped the «Unsubscribe» button in a template or answered «No» to the consent question;
  - blocked your Telegram bot.
- **By hand:** an employee clicked «+ Number» in the stop list or «Add to stop list» in the contact card in a chat.
- **From a file:** «Upload a stop list»: your own list, for example «Do not disturb» or «CRM opt-outs». Enter a name, where it applies and a CSV file with numbers.

## Stop words

The **"Stop words"** button in the stop list. Grey words are the defaults and always work. You can add your own (e.g. "enough" or "don't write") and delete them. A person is added to the stop list only if they send one such word with no other text; case and the characters "." "!" don't matter.

The **"Reply with a confirmation"** checkbox sends the person a short reply, e.g. "You have been unsubscribed from {company} messages." ({company} is your company name). The reply is sent within the 24 h window and costs the same as an in-window reply under your tariff. If the person is already in the stop list, we don't reply again. Who changed the words is shown in the activity log.

## Where it applies

The stop list is shared: the number is checked before every send in all channels where the entry applies, including SMS. Each entry shows **«Applies to»**: «all channels», «WhatsApp only», «Telegram only» or «SMS only». An unsubscribe applies to all channels or only to the one it came from (see «Unsubscribe rule»), blocking the bot applies only in Telegram. You choose where a number applies with «+ Number» and when uploading a stop list.

The table shows the name, number or username, where the ban applies, the reason, when and who added it. Above the table:

- **«Source»**: «Unsubscribed themselves», «Added manually» and each uploaded list with its date and number count. Click to show only those entries, click again to clear;
- a search and an «All channels / WhatsApp / Telegram / SMS» switch;
- **«Export»**: a CSV file with all entries currently on screen.

## For whom (with the Departments module)

If the Departments module is on, the stop list gets a **«For whom»** column:

- **whole company** — no department sends advertising to this person;
- **a department name** — only that department stops advertising, other departments still may.

When someone unsubscribes, the entry gets the department of the number they wrote to, if that department has «This department only» selected (Departments section). Otherwise the unsubscribe applies to the whole company. With «+ Number» you can choose whom the entry applies to. The «For whom:» switch above the table shows all entries, only company-wide entries, or one department's entries together with company-wide ones.

If a department is archived, its entries start to apply to the whole company.

## What it stops

Each entry has a **«What it stops»** column:

- **advertising** is the default. Marketing campaigns and templates do not reach the person, while utility messages (order, delivery, codes) and chat replies still go out;
- **all messages**: nothing reaches the person, no marketing, no utility messages, no chat replies. Use it only for a serious reason, for example a complaint or a lawyer's demand. It can be chosen only manually with «+ Number», and a comment with the reason is required. If the number is already on the stop list for advertising, that entry becomes stricter, no second entry appears.

The **«All messages · N»** tile above the table shows only such entries.

## Unsubscribe rule

The **«Unsubscribe rule»** card below the table decides where an unsubscribe applies when a person writes a stop word, presses the unsubscribe button or answers «No»:

- **in all channels** is the default and how it worked before;
- **only in the channel the unsubscribe came from**: for example, the person unsubscribed in Telegram, and advertising in WhatsApp still reaches them.

The rule applies to new unsubscribes. It does not change those already on the stop list. An unsubscribe always stops only advertising. Staff with stop list rights can change the rule, every change is logged.

## Campaigns

Marketing campaigns automatically skip everyone on the stop list. You can see this in the forecast before launch: «stop list will exclude: N».

## Remove from the stop list

Only the **owner** can remove someone, with the «Remove from stop list» button and only with a reason, e.g. «the customer subscribed again on the website». The reason is written to the log. Do this only if the person asked to receive campaigns again.
