# Campaigns

A campaign sends an approved template to all contacts in an address book. Before launch the platform checks the "danger zones" and shows a "traffic light".

## Create a campaign

1. Open the **"Create campaign"** tab and give it a name, for example "Winter sale".
2. If you have several channels connected, choose the one you need in the **"Channel"** row at the top: WhatsApp, Telegram or Aitu. The row shows only connected channels. Then choose an approved template and an address book.
3. Fill in the variables («Variable 1», «Variable 2» and so on): with text or with a field from the book (for example, «Variable 1» = contact name). If the template header has an image, video or document, click **«Choose file»** or paste an https:// link.
4. Set the start: type the date and time as `25.11.2026, 10:00` or click **«Choose date and time»**. Empty — the campaign goes out right away. The time is in your company's time zone, shown under the field (your computer's clock does not matter). A time in the past is not accepted. Speed is messages per second; it cannot be set above the channel limit.
5. On the right you see a **preview**: the message as the recipient will see it, with data from the book (use the arrows to switch recipients). Below it, the **forecast** shows the number of recipients, how many are excluded, the cost and how much will be reserved. If something blocks the launch, a **«Left to do before launch»** block appears under the buttons, one item per task (fill in a variable, add an image, top up the balance — with a «Top up» button).
6. Click **"Launch"** or **"Schedule"**.

A campaign goes out at about 40 messages per second from one number: 10,000 messages take about 4 minutes. You can follow its progress on the campaign card.

## Traffic light

Before launch the platform checks:

- the template is active and the number works;
- the balance is enough (or the credit limit on postpayment);
- the number's quality and Meta's 24-hour limit. If there are more recipients than today's remaining limit, the “Sending time” line shows how many go out today and over how many days the rest will go;
- unsubscribes over the last 7 days: above 2% is yellow;
- a send to the whole base without a test part;
- allowed hours for marketing;
- variables are filled in for every recipient.

Green means all good. Yellow means you can launch, but there is a risk. Red means launch is blocked until you fix the cause.

The campaign automatically excludes the stop list (for marketing), contacts without consent and contacts missing data for variables. The stop list itself cannot be chosen as recipients.

## Test part

The message first goes to a small part of the base. The platform waits and watches unsubscribes. If they are below 2%, the campaign continues by itself. If higher, it pauses with a reason, and you decide whether to continue.

## Large marketing campaign

If a marketing campaign goes to more than 1,000 recipients, you have to type the company name to launch it. This protects against an accidental click.

## Money

At launch the estimated cost is **reserved** on the balance. Only delivered messages are charged. 24 hours after the campaign ends, the unused reserve returns to your balance and you get a notification with the results.

If a message could not be sent, its reserve returns to the balance right away. In the campaign report the **"Money"** block shows how much has already **returned to balance** and how much is still **reserved**: for a running campaign the rest returns after delivery, for a paused one it waits until you resume or cancel it. The **"Stopped"** time in the "Sending" block is when the campaign was paused. If the pause says "no access to the number", contact support and we will check the number connection.

## Managing a campaign

- **Pause** and **Resume** — at any time.
- **Cancel campaign** — unsent messages won't go out, the reserve returns to the balance.
- If Meta pauses the template, every campaign using it pauses by itself.

## Broadcast list

Above the list are a channel switch (**"All channels · WhatsApp · Telegram"**, when there is more than one channel) and a status switch (**all, paused, scheduled, running, sent, drafts, cancelled**) with counts, a search by name and the **"Export"** button (the filtered list as CSV for Excel). The channel is shown as an icon. **Delivered, read and replied** are percentages of recipients. For Telegram, button taps marked with an asterisk are shown instead of "read": Telegram does not report reads.

Each row has one main button: **"Continue"** for a draft, **"Edit"** for a scheduled one, **"Pause"** for a running one, **"Top up"** for one paused because of the balance, **"Report"** for a finished one. Everything else is under **"⋯"**: "Open report", "Pause", "Continue", "Cancel".

## Broadcast report

The heading shows the channel icon and status. Below are 5 figures: **recipients** (and the book), **delivered** (for Telegram, sent), **read** (for Telegram, tapped a button), **replied**, **not delivered** (and how many unsubscribed). The **"Sending"** block: template or bot with text and buttons, start, finish or stop, speed, control buttons. The **"Money"** block: reserve, charged, reserve balance. The **"Not delivered and unsubscribes"** block lists the reasons in plain words with the number of recipients. If the broadcast is paused, a banner on top shows the reason and how many were sent; when the balance is short, there is a **"Top up"** button.

**Resend to non-readers** (WhatsApp only, after the broadcast has finished): the button in the "Sending" block shows how many people received the message but haven't read it. It creates a draft "… — повтор" with the same template and parameters for them only. Check it and press "Launch": as always, the stop list, unsubscribed people and the WhatsApp marketing limit are applied at launch. A resend is a new broadcast and is charged per delivered message.

## Broadcasts in Telegram

If you have a bot connected, choose the "Telegram" button in the "Channel" row at the top. No template is needed:

- **Text** of up to 4096 characters (up to 1024 with an image or file). The **«+ client name»** button inserts `{имя}`, which is replaced with the recipient's name.
- **Image or file** — one attachment.
- **Buttons** — a link to a website or a reply button (a tap arrives in the chat as a message). The form shows how many buttons are allowed.
- **Type: advertising or service.** One person receives advertising no more often than shown in the form (3 times in 7 days by default) and only during advertising hours; it is not sent to those who have reached the limit. Service messages (about an order, a booking) have no such limit.
- **Send to myself.** Enter your Telegram @username and receive the message as a customer would. Write to the bot yourself first (press "Start"), otherwise the bot cannot write to you. The test is charged as one message.

Only people who wrote to the bot themselves receive it; the rest appear in the forecast as "Never wrote to the bot". Telegram has no "delivered" status, so a message is charged as soon as it is sent. The broadcast report shows how many people blocked the bot after it, how many tapped a reply button and how many wrote to the bot. Telegram does not report taps on link buttons.

## Broadcasts in Aitu

Aitu templates are created and approved by Aitu itself, and your manager adds them to the platform. To make a broadcast in Aitu, choose the **"Aitu"** button in the "Channel" row at the top. If you have several business chats, choose the business chat first. The "Aitu template" list shows only that chat's Aitu templates, and on the right is "Preview in Aitu". If there are no Aitu templates yet, the platform suggests writing to your manager. After that, a broadcast is created the same way as in WhatsApp:

- **Recipients** — an address book. The template is sent to an 11-digit phone number, even if the person has never written to the business chat. Contacts without a number show in the forecast as "No phone number".
- **Variables** are named as in the Aitu template, for example number in double curly braces. In Aitu a variable value can be no longer than 20 characters; contacts with a longer value are skipped.
- **Marketing** goes only to those who gave consent, no more often than the marketing limit and only during marketing hours. **Service** messages (codes, orders) go to everyone who has a number.

Aitu has no "delivered" status, so a message is charged as soon as it is sent. If a person is not in Aitu or has blocked the chat, the message is not sent and not charged, and the reserve for it returns to your balance. Those who blocked the chat go to the stop list for Aitu. Aitu has no Meta daily limit and no number quality.

## SMS broadcasts

SMS are sent only by broadcast. When SMS is connected ("Channels" section), choose **"SMS"** in the "Channel" row at the top:

- **SMS platform**, if you have several, and the **sender name**, from those your manager connected.
- **Recipients**: an address book. The SMS goes to the phone number; contacts without a number are skipped.
- **SMS text.** Below the field you see the number of characters and parts. A long SMS is sent in parts: up to 160 Latin characters per part, up to 70 Cyrillic. The platform will not send text that is too long. "+ client name" inserts `{имя}`.
- **Type: marketing or service.** Marketing goes only to those who gave consent, and only during marketing hours.
- **Who gets the SMS (optional) → "Everyone except the stop list".** With this ticked, marketing goes to everyone with a phone number except the stop list. You are responsible for marketing consent.
- **Send to myself.** The SMS reaches your number the same way as recipients; forwarding is paid as one SMS.

You pay for the SMS themselves on your SMS platform, and with us only for forwarding. People cannot reply to an SMS: there are no incoming SMS. The report shows how many SMS the SMS platform accepted, how many were delivered and not delivered. "Not delivered" means the SMS platform did not accept the SMS, sent such a status, or the status did not arrive in time; if "delivered" comes later, the status changes.

## “If not delivered” cascade

If a campaign message is not delivered, the platform itself sends it to the next channel: for example, WhatsApp → Aitu → SMS. The cascade works in campaigns with a WhatsApp or Aitu template and for API messages. There is no cascade in “Write” or in chats.

**Chains.** “Campaigns” → **“Cascade”** tab. You can have several chains:

- **Channel order.** The first step is WhatsApp or Aitu (the campaign template), then Aitu and SMS, connected ones only. For SMS, choose a sender name.
- **When to move on:** the channel refused right away (no WhatsApp or Aitu on the number, the person blocked you), no “delivered” within N minutes, no “read” within N minutes. Before moving on, the platform checks the status again: if “delivered” has arrived, we do not send further.
- **Where it works:** campaigns, API messages or both.
- **Who gets the SMS (optional) → “Everyone except the stop list”.** Without the tick, an advertising SMS goes only to those who gave consent.

**In a campaign.** The “Create campaign” form has a **“4. If not delivered”** block: tick it, choose a chain and set what is sent at the next steps: an Aitu template and variable values, the SMS text (`{имя}` is the recipient's name).

The stop list is checked at every step. Each channel is charged at its own price: WhatsApp — if delivered, SMS — forwarding. The reserve is calculated for the most expensive path, as if all recipients reached the last step; the excess returns after the cascade ends. In the campaign report, the **“Cascade”** block shows how many were delivered at each step. In “Details”, cascade messages are labelled “cascade К-… · step N”, and searching for “К-…” shows all its steps.
