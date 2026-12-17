# API & webhooks

Everything you do in the cabinet can also be done through the API: send messages and templates, manage contacts and campaigns, receive statuses and the message log.

## Create an API key

1. Open **"API & webhooks"** (available to the owner).
2. On the **"API keys"** tab, click **"+ Create key"**.
3. Set a **name** (for example, "Website" or "Accounting"), the **permissions** and, optionally, a **"Valid until"** date. Key permissions match a role: owner, operator, accountant or analyst. What each role can do is in the «Roles» table of [«Users»](users.md); the key window uses the same descriptions. Give a key only the permissions the system needs.
4. Click **"Create"** and **copy the key right away**: it is shown only once.
5. Send the key in the request header: `Authorization: Bearer wa_…`.

All methods are described, with examples, under the **"📘 API reference"** button at the top of the page. You can try requests there: click **Authorize**, paste your key, then **Try it out** on a method.

Messages sent via the API appear in **Message log** under **API**, with status and price. They do not appear in Chats. If the customer replies, the conversation opens in Chats in the New folder, and your message is shown in its history.

## Send a template via the API

A template is specified by its **name**, as in the «Templates» section. A `POST /api/messages` request always has four fields:

- `channel` — the channel: `whatsapp`;
- `from` — your sender number in any format, for example `+7 701 *** ** **`;
- `template_name` — the template name, for example `kod_na_saite`;
- `language` — the template language, for example `ru`.

```json
{ "channel": "whatsapp", "from": "+7 701 *** ** **", "phone": "+77011234567", "template_name": "kod_na_saite", "language": "ru", "params": ["4821"] }
```

If a field is missing, the API tells you which one. If the number has no template with this name or language, the response lists the languages that exist. Broadcasts via the API (`POST /api/broadcasts`) specify the template the same way.

## Send a file by link

You don't have to upload an image, document, video or audio in advance: you can give a link to it. The platform downloads the file, checks it and sends it. A copy of the file is kept in the message history.

1. Turn on **«Files by link»** for the key: the checkbox in the new key window or the **«turn on»** link in the «Where it works from» column. It is off for keys by default. If «but not yet enabled on the platform» is shown next to «yes», files by link are not turned on on our side yet: contact your manager, and until then upload the file via `POST /api/media` and pass `media_id`.
2. In the `POST /api/messages` request, pass `media_url` instead of `media_id` — a direct `https://` link to a file that opens without signing in. Specify the channel and the sender number: `channel` and `from` (or `channel_id`).
3. The caption under the file is the optional `caption` field. The document name is taken from the link; you can pass your own name in `filename` and the file type in `mime`.

```json
{ "channel": "whatsapp", "from": "+7 701 *** ** **", "phone": "+77011234567", "media_url": "https://shop.kz/files/check-1024.pdf", "caption": "Your receipt" }
```

If the file could not be downloaded, the message is not sent and not charged, and the response has a clear reason with its code in the `code` field:

| Code | What happened |
| --- | --- |
| `media_url_invalid` | the link is not `https://`, has a login and password or points to a closed address |
| `media_url_unreachable` | the site answered with an error, the file did not open or did not download in time |
| `media_too_large` | the file is larger than allowed (WhatsApp: image 5 MB, video and audio 16 MB, document 100 MB) |
| `media_type_unsupported` | such a file cannot be sent to the channel, or a web page opened at the link |
| `media_blocked` | the file did not pass the virus check |
| `media_url_busy` | you already have many files downloading at once: retry a bit later |
| `media_url_key_off` | «Files by link» is turned off for the key |
| `media_url_off` | files by link are not yet turned on on the platform: contact your manager |

Channel rules do not change: in WhatsApp a regular message with a file goes out only within 24 hours after the person's last message; outside this window — only a template. For a template with an image in the header, the file link is passed in `header_media.link`, as before.

## Department keys and webhooks

If the Departments module is on, for a new API key and a new webhook you can choose **«For whom»**: the whole company or a department. A department key works only with the department's numbers: their conversations, templates and campaigns. A department webhook receives events only from the department's numbers. The numbers are taken from the department at the time of each request: a number added to the department is available to the key and webhook right away. If the department is archived, its key and webhook have no numbers. You cannot tick numbers manually for a department key or webhook.

## Managing keys

At the top of the page are the **"API keys · N"** and **"Webhooks · N"** tabs. The "Your keys" table shows the name and who created the key, the start of the key, **what it can do** (role permissions), **where it works from** (allowed addresses and numbers), the **last request** (when and what was done), and the status with its term: "active", "expired" or "revoked".

Click **"Revoke"** if a key is no longer needed or may have leaked. Requests with this key stop working at once.

## Security

- Don't send the key in e-mails or chats, and don't keep it in your website code.
- Create a separate key for each system (website, CRM, accounting), so you can revoke one without touching the others.

## SMS protection and the “Protection log”

SMS via the API are protected against pumping fraud, when an attacker uses a form on your site to send thousands of SMS to other people’s numbers.

- **A key for SMS needs an address list.** Enter your server’s address in the key’s “Allowed addresses”. If the key often gets requests from foreign addresses, the platform blocks it temporarily.
- **Limits.** SMS per number, pause between SMS to a number, number of different numbers per hour, day, week and month, allowed countries. A new key has lower limits for the first days. At 80% of a limit you get a “Security” notification. Your manager can raise the limits.
- **The number is checked before sending.** A number without a country code, a +7 number that is not 11 digits and a number starting with 8 are not sent.
- **Block a key** yourself, for example if you suspect a leak: the **“Block”** button next to the key. You can lift your own block there too. The block is temporary; the key is not revoked. A block by the platform or your manager is lifted by your manager.
- **The “Protection log”** tab on this page shows what was triggered, what the platform did and what was lifted. If the traffic is yours, press **“Traffic is legitimate”**: the rule will not trigger for a day. An SMS stopped by protection is marked “Not sent by protection” in “Details”.

**The Shield module** (your manager turns it on) adds fraud signs (sequential numbers, the same text, spikes, low delivery, repeat codes), risky destination checks, manual confirmation of suspicious SMS, planned campaigns (spikes in those hours are not suspicious), CSV export of the log and the “SMS protection” webhook. With Shield you also see unreachable numbers: a mark in “Contacts” and the “Remove unreachable numbers” checkbox in an SMS broadcast. How much was caught this month is shown in the “Protection log”. Without Shield, the log and the SMS broadcast form show how many SMS went or will go to unreachable numbers and how much you could save.

## Telegram via the API

A Telegram bot works through the same API as a WhatsApp number. The bot has its own channel ID (`chn_…`), shown in the channel list (`GET /api/channels`, field `kind: telegram`).

- **Send a message:** the same send method, with the bot ID and the contact ID. A phone number does not work for Telegram: the person may not share it with the bot.
- **The person writes first.** Until the person taps "Start" in the bot or writes to it, you cannot message them in Telegram.
- **No 24-hour window and no templates.** You can write at any time, as long as the person has not blocked the bot.
- **Statuses:** only "sent" or "error". Telegram does not report delivery or reading.
- **Price** comes from your plan and is charged right after sending. Incoming messages are included in your plan. The message counter per bot is also available in the API.
- **The bot token** is never sent through the API: a new bot is created via a link, and the token of an existing bot is entered by your manager.

Details and examples are in the **Telegram** section of the API description (the **Swagger** link).

## Aitu and SMS via the API

**Aitu.** An Aitu business chat has its own channel ID (`chn_…`, `kind: aitu` in the channel list). An Aitu template is sent with the same method as a WhatsApp template: `channel` — `aitu`, `from` — the business chat name, `template_name`, `language` and the variable values. The template is sent by phone number, so you can write first. Plain text goes only into an open dialog: the person must write to the business chat first. Your manager adds Aitu templates.

**SMS.** A single SMS cannot be sent with the send-message method. Via the API, SMS goes out as a broadcast (with the SMS channel ID, the text and the sender name) or as a cascade step (see below). SMS connection and sender names are in “Channels” → SMS.

Details with examples are in the **Aitu**, **SMS** and **Cascade** sections of the API description (the **Swagger** link).

## Cascade via the API

A template message sent via the API can have a cascade: if WhatsApp is not delivered, the platform itself sends the next step of the chain (Aitu, SMS). Chains are set up in “Campaigns” → “Cascade”, and the chain must have “API messages” ticked. Add to the `POST /api/messages` request:

- `cascade` — the chain name, for example `"Акции"`, or `true` for the default chain;
- `sms_text` — the text of the SMS step, `{имя}` is the recipient's name;
- `aitu_template` and `aitu_params` — the Aitu template name and variable values, if the chain has Aitu.

```json
{ "channel": "whatsapp", "from": "+7 701 *** ** **", "phone": "+77011234567", "template_name": "sale_weekend", "language": "ru", "cascade": "Акции", "sms_text": "{имя}, скидка 20% до воскресенья!" }
```

The response contains `cascade.id`, the cascade number. To see which step it is on: `GET /api/cascade-runs/{id}`. The result arrives with the “Cascade finished” webhook (`cascade.finished`): at which step and in which channel it was or was not delivered. If nothing is set for a step (no `sms_text`), the step is skipped.

## Webhooks: events to your server

A webhook is a URL of your system (CRM, accounting, analytics) where the platform immediately sends events: a message arrived, a status changed, a conversation was opened or closed, and so on. You can add several URLs, each with its own set of events.

1. Open **"API & webhooks"** → the **"Webhooks"** tab.
2. Click **"+ Add URL"**, enter a **name** and the **URL** — `https://` only. Internal addresses are not accepted: `localhost`, `10.x`, `192.168.x` and names that point to such addresses.
3. Select the **events**. If you have several numbers or bots, you can choose **channels**; empty means all.
4. Click **"Save"** and **store the secret** `whsec_…`: every event is signed with it. To see it again, use **"Show"** in the URL settings.
5. Click **"Send a test event"** and check that your server replied with a 2xx code.

**Available events.** Messages: incoming, outgoing status, outgoing from the cabinet, voice transcript, cascade finished. Conversations: new, assigned or handed over, closed, 24 h window closing soon. Contacts: new, reply to the consent request, unsubscribed, removed from the stop list. Campaigns and templates: campaign status change with results, template status. Number, bot, money: number quality and limit, number or bot connected or disconnected, low balance, top-up credited. The contents of each event are in the API description (Swagger). The `channel.name` field is the channel name: for a WhatsApp number it is the name customers see in WhatsApp (approved by Meta) or a label set by your manager; for a Telegram bot it is the bot's name.

**How to verify the signature.** The `X-Webhook-Signature` header contains `t=<time>,v1=<signature>`. Compute HMAC-SHA256 with the secret over the string `<time>.<request body>` and compare it with `v1`. The `X-Webhook-Event-Id` header is the event ID: use it to drop duplicates. The old `X-Devino-Signature` and `X-Devino-Event-Id` headers still arrive with the same values, so an existing check keeps working. The webhook secret cannot be shown or changed with an API key: only here, in the cabinet.

**If your server does not respond.** We retry with growing pauses, several times over a day. The **"Log"** button shows what was sent, what your server answered and how many attempts there were; a failed event can be **"Retried"**. If a URL does not accept events for a long time, we turn it off and notify the owner; you can turn it back on in the URL settings.

The tab is part of the "API" module. If you don't see it, contact your manager.
