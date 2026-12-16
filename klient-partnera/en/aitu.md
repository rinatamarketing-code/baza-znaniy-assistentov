# Aitu

Aitu is one more channel, like WhatsApp and Telegram. People write to your business chat in Aitu, and your operators reply in the shared "Chats". You can send campaigns using Aitu templates, and you can make Aitu a step of a cascade: if WhatsApp is not delivered, the message goes to Aitu.

## How to connect

The business chat in Aitu is connected by your manager; you do not connect it yourself.

1. Write to "Support" that you want to connect Aitu.
2. Your manager connects your business chat and adds your Aitu templates.
3. Once the chat is connected, it appears in "Channels" in the "Your channels" table, and Aitu appears in "Chats" and "Campaigns".

The name people see in Aitu and the texts of the templates are approved by Aitu itself. To change something, write to your manager.

## Aitu chats

Messages from Aitu arrive in "Chats" together with WhatsApp and Telegram. The chat has an Aitu icon. You can reply, hand the chat over to a colleague, close it, and use an AI agent and flows the same way as in WhatsApp.

- **There is no 24-hour window.** If the person has already written to you in Aitu and has not blocked the chat, you can reply at any time.
- **Statuses:** "sent" and "read". Aitu has no "delivered" status.
- **Files:** photos, video, audio and documents (png, jpg, mp4, mp3, wav, pdf, docx, xlsx) up to 50 MB. Voice messages cannot be sent.
- **Buttons:** up to 10 per message. There are no link buttons; a link goes as a line of text.
- If the person edits their message in Aitu, the chat shows the new text.
- Aitu does not always send the phone number. Then the contact is marked "Aitu, no number". When the number arrives and you already have it in your contacts, the conversation ends up in one card.

## Writing first

The first message to a person in Aitu can only be an Aitu template.

1. In "Chats", click **"+ Write"**.
2. In the "Channel" row, choose **Aitu**. If you have several business chats, choose which one to write from.
3. Enter the phone number, click **"Open chat and choose a template"**, then choose the template.

If the person has no Aitu on this number, the template is not sent, and you see the reason right away. When the person replies, the conversation continues in the same chat.

From an open WhatsApp chat, the **"Write"** button on the Aitu row in the "Channels" block on the right does the same. Until the person has written to you in Aitu, there is a "Send template" button at the bottom of the chat instead of the reply field.

## Aitu templates

Aitu templates are approved by Aitu and added to the platform by your manager. You cannot create an Aitu template in your account: to add, change or remove one, write to your manager.

Your Aitu templates are in "Templates" on the **"Aitu"** tab: name, business chat, language and the campaign price under your plan. You can send yourself a test of a template by phone number. More in [Templates](tpl.md).

## Campaign in Aitu

1. Open "Campaigns" → "Create campaign".
2. In the "Channel" row at the top, click **"Aitu"**. If you have several business chats, choose the chat.
3. Choose an Aitu template and an address book. On the right you see the "Preview in Aitu".
4. Fill in the variables and send the campaign now or on a schedule.

Good to know:

- The template goes by phone number, even if the person has never written to you in Aitu. Contacts without a number are skipped.
- A variable value can be at most 20 characters. A contact with a longer value is skipped.
- Marketing goes only to people who gave consent, and only during marketing hours. Service messages (codes, orders) go to everyone with a number.
- The campaign report shows "Sent" instead of "Delivered". "Resend to non-readers" is not available in Aitu.

More in [Campaigns](camp.md).

## Cascade with Aitu

A cascade sends the message to the next channel by itself if it was not delivered in the first one. For example, WhatsApp → Aitu → SMS.

- Set up the chain in "Campaigns" → the **"Cascade"** tab. Aitu can be the first step or a later one.
- In "Create campaign", in the **"4. If not delivered"** block, choose the chain, the Aitu template for the Aitu step and its variable values.
- The Aitu step counts as delivered when Aitu has accepted the message. If the chain uses "no "read" within N minutes", the platform waits for "read".
- The cascade works in campaigns and in API messages. There is no cascade in "Chats" or in "+ Write".

More in [Campaigns](camp.md), section "Cascade "if not delivered"".

## Prices and charges

- Aitu prices are in "Balance & plan" → the "Plan" tab, the **Aitu** block. If it says "included in the plan" instead of a price, you do not pay separately for these messages.
- Aitu has no "delivered" status, so a message is charged right after it is sent, not after delivery as in WhatsApp.
- If the person is not in Aitu or has blocked the chat, the campaign message is not sent to them and nothing is charged. The money reserved for them returns to your balance.
- A campaign with a cascade reserves money for the most expensive path. The excess returns when the cascade ends.
- AI agent replies are paid as AI replies, not as Aitu messages.
- Charges are shown in "Balance & plan" → "Transactions" as a line for Aitu messages, and each message is in "Message details".

## Limits

- The first message can only be an Aitu template.
- Voice messages cannot be sent; files up to 50 MB.
- Campaign templates are text only; a variable value is up to 20 characters.
- Aitu has no daily limit or quality rating like a WhatsApp number.
- A person who blocked your business chat goes to the stop list for Aitu. You can still write to them in WhatsApp and Telegram. If the person writes to you in Aitu again, the stop list entry is removed automatically.

Still have questions? Write to "Support".
