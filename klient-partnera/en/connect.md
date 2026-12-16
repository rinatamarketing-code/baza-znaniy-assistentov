# Channels

The section has two parts.

- **Your channels.** All WhatsApp numbers and Telegram bots in one table: number or bot, state, limits (for a number, the daily sending limit and complaints over 7 days; for a bot, subscribers and how many blocked it), subscription fee and the buttons "Chats", "Templates" or "Link & QR", "Configure". While a number is being set up, you see "Connection progress" instead.
- **Confirming the extra charge.** If a new number or bot is paid (beyond those included in the tariff), the platform shows the monthly amount and asks you to tick a box confirming the extra charge. Without it the connection does not start. Who confirmed and when is written to the log.
- **+ Connect.** Channel tiles. The WhatsApp tile shows how many numbers your plan includes and the price of a number beyond the plan; the Telegram tile shows the bot price. Click "+ WhatsApp number" or "+ Telegram bot" to open the connection steps. "← All channels" takes you back to the table. The Aitu channel is connected by your manager: write to "Support". SMS is connected by your manager on request: "+ Connect SMS".

You connect a number in one window, right from the cabinet. You don't need to sign up with other services or copy any keys.

Only the cabinet **owner** can connect a number. The contract must be approved first (section "Documents").

## Before you start

Tick the four items. The "Connect WhatsApp" button becomes active when all are ticked.

1. Your business is allowed by WhatsApp rules (no prohibited goods or services).
2. The number can receive an SMS or a call: the verification code is sent there.
3. Your company has a working website.
4. You are an admin of a Meta business portfolio or can create one.

## Steps

1. Click **"Connect WhatsApp"**. A WhatsApp connection window opens over the cabinet. If your browser blocks pop-ups, allow them for our site.
2. Log in to Facebook.
3. Choose a business portfolio or create a new one.
4. Enter the number and the code from the SMS or call.
5. The window closes by itself. "Connection progress" shows how the number is being set up: access key → number details → webhook → templates. A platform employee issues the access key: until then you see "the number is connected to WhatsApp and is waiting for an access key". The platform does the rest on its own.
6. When the number shows **"working"**, you can reply in chats and submit templates for review.

After the key is issued, setup usually takes a few minutes. If WhatsApp is still preparing the number, the platform waits and continues on its own. While it waits, the page shows "The number was sent to WhatsApp…, waiting for confirmation". If the window does not open, turn off your ad blocker for our site.

## If something goes wrong

- **"The window was closed before the end".** You closed the window too early. Click "Connect" again.
- **The number stays "setting up" for a long time.** Click "Retry". If that doesn't help, write to your manager: they can see why setup stopped.
- **There is no "Connect" button.** You are not the cabinet owner, or the contract is not approved yet. The reason is shown instead of the button.

To add another number, do the same: "+ WhatsApp number", then "Connect another number".

## Telegram

In Telegram you use a bot instead of a number. Click **"+ Telegram bot"** on the Telegram tile.

- **Create a Telegram bot.** Enter the bot's address (Latin letters ending in _bot, for example shop_kz_bot) and the name your customers will see. The platform checks the address right away; whether it is free in Telegram itself becomes clear when the bot is created. On the right you see how the bot will look. Press "Create a bot in Telegram": Telegram opens with the fields already filled in, tap "Create" there and the bot connects by itself. The bot is yours, you can manage it in @BotFather. If creating a bot from the account is not set up, enter the name and address and click **"Leave a request"**: a manager will create and connect the bot.
- **Connect an existing bot.** Leave a request: a manager will call you and you dictate the bot token over the phone. Never send the token to anyone by email or messenger.

A connected bot is shown as a green card with a link to it.

**Links with a source tag.** In the "How customers will find the bot" card, add a link with a tag (for example, site or instagram) to see where a person came from. Each link has a QR code (you can download it) and the number of people who came through it. The tag is saved in the contact card.

How Telegram differs from WhatsApp: there is no 24-hour window and no templates, you can write at any time unless the person has blocked the bot. A bot can only write to people who wrote to it first. If a person blocks the bot, they go to the stop list.

How many messages were sent and how much was charged per bot is in [Detailed report](det.md), "Telegram" tab. Whether the AI answers in the bot is set in [AI agents](ai.md).

A chat in the bot closes by itself if there are no messages for a long time. If the person writes again, the chat opens in "New". If a person shares their number in the bot and you already have that number as a WhatsApp contact, it becomes one card with the history of both channels.

## Aitu

The Aitu business chat is connected by your manager: write to "Support". Once the chat is connected, messages people send you in Aitu arrive in "Chats", and operators reply there.

How Aitu differs from WhatsApp: there is no 24-hour window; you can write at any time if the person has already written to you in Aitu and has not blocked the chat. There is no "delivered" status, only "sent" and "read". You can send photos, video, audio and documents (png, jpg, mp4, mp3, wav, pdf, docx, xlsx) up to 50 MB; voice messages cannot be sent. If a person blocks the chat, they go to the stop list for Aitu, but you can still write to them in WhatsApp and Telegram.

Broadcasts in Aitu use templates approved by Aitu. Your manager adds a template to the platform, after which it appears in "Broadcasts". More in "Broadcasts" → "Broadcasts in Aitu".

Everything about working with Aitu is in one article: [Aitu](aitu.md).

## SMS

We forward your SMS through your own SMS platform: you pay for the SMS themselves there, and with us only for forwarding. There are no incoming SMS: people cannot reply to an SMS.

1. "Channels" → "+ Connect" → **"+ Connect SMS"**.
2. Enter the sender names (alpha names) as they are approved on your SMS platform. You can add as many as you need; the first one is the default. "+ Another name" adds a row.
3. Say which SMS platform you use and add a comment if needed. Click "Send request".

Do not put the login and password of your SMS platform in the request: your manager will contact you and enter them securely. You can cancel the request until it is processed. A new sender name is added by your manager: write to "Support".

If your manager has given you access, "Channels" → SMS shows the block "Sign-in to your SMS platform": there you can change the login and password or API key and view the password with "Show". The password is stored encrypted, and each view is recorded in the log.

### Connect UMC yourself

If you use UMC, connect it yourself, without a request:

1. "Channels" → "+ Connect" → "+ Connect SMS" → **"UMC — I will connect it myself by URL"**.
2. Paste the SMS sending URL (`https://` only) and the sender names. Click "Next: test SMS".
3. Send a test SMS to your own number. Once UMC has accepted it, click **"Connect"**.

UMC needs no login or password. UMC sends the status of each SMS to our URL, which goes with every request. You can see it with "Show" or "Copy" — you only need it if UMC does not take the URL from the request. Each view is recorded in the log.

After that you change the URL yourself ("Change": a test SMS goes to the new URL first, and the URL is saved only if UMC accepted it), add and turn off sender names, and turn SMS off and on. The number of test SMS per day is limited; we do not charge for them.

SMS are sent only by broadcast: "Broadcasts" → "Create broadcast" → "SMS". See "Broadcasts" → "SMS broadcasts".
