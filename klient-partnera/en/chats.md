# Chats

Operators talk to customers here. New messages appear immediately; there is no need to refresh the page.

On a phone you first see the list of conversations with folders. Tap a conversation to open it; the **←** arrow at the top takes you back to the list. On a narrow screen the contact card (consent, tags, notes) opens with the **“Contact”** button in the conversation header.

## Folders

- **New** — conversations nobody has taken yet.
- **Mine** — conversations you handle.
- **All** — all open conversations in the cabinet.
- **AI** — conversations an AI agent is answering now.
- **Closed** — finished conversations.

Search works by name, number and message text. If the owner has hidden customer numbers from you, the list shows them masked and a customer can be found only by the full number. The unread count is shown next to "Chats" in the menu. The same number appears as a red badge on the browser tab icon and in the tab title, for example "(3)", so you notice new messages even when another tab is open.

The badge on the avatar shows the channel: green for WhatsApp, light blue for Telegram. If you have several channels connected, the "Chats" header has an **"All channels / WhatsApp / Telegram"** switch with the number of open conversations in each channel: it keeps only that channel's conversations in the list and folder counters. You can also search by Telegram @username.

If your company has a **shared number** with department queues, you see only your department's conversations on it. Those on duty also see the **“No department”** tab and turn on the **“On shift · on duty”** status themselves. To pass a conversation to another department: **“Transfer” → “To department”**. More: «Departments» help.

The conversation list loads in portions of 50: the next ones appear by themselves when you scroll to the end of the list, or with the **"Show more"** button. An open conversation shows the latest messages; earlier ones load as you scroll up.

## Distributing conversations

New conversations are handed out to operators automatically.

An **operator** chooses their status in the "Chats" header: **"On shift"**, **"Break"** or **"Off shift"**. Only operators who are "On shift", currently in the cabinet, within working hours and below their limit receive conversations. If everyone is busy, the conversation waits in "New".

The **"⚙ Settings"** button in the "Chats" header opens the **"Chat settings"** page with four tabs. Operators see only "Quick replies"; the owner changes the rest.

1. **Distribution**: how new conversations reach operators (**"Manually"**, **"To the least busy"** or **"Round robin"**), how many open conversations one operator can have (10 by default), and each operator's status and own limit.
2. **AI and auto-reply**: who replies to the customer until operators answer: **nobody**, **auto-reply** (one preset text, charged at your plan's price like a normal reply, no more than once every 12 hours per conversation) or the **AI agent** (paid, per reply; turned on in [AI agents](ai.md)). Here you also choose when to reply and write the auto-reply text. Buttons insert the place in queue `{queue}`, waiting time `{wait}` and the customer's name `{name}`; below you see what the customer will get.
3. **Quick replies**: search, edit, delete and add replies. The **"+ client name"** button inserts `{имя}`, which is replaced with the name in the chat. **"Who sees it"**: "All operators" or "Only me". A personal reply is seen, edited and deleted only by the person who created it. The "Visible to" column shows who sees each reply.
4. **Working hours**: **"24/7"** or **"On schedule"** (check the working days and set the hours for each day, for example Mon–Fri 09:00–19:00 and Sat 10:00–15:00; an unchecked day shows "day off"; "Copy Monday to all weekdays" puts Monday's hours into Tuesday–Friday), the company time zone and operators' own hours. Outside their own hours an operator gets no new conversations, even when "On shift".

If a CRM is connected, the responsible manager from the CRM gets the conversation first. Whoever returned a conversation to the queue won't get it back automatically.

## Handling a conversation

1. A new conversation usually comes to you by itself (see below). If it is waiting in "New", open it and click **"Take"**. It moves to "Mine".
2. Type your reply and click "Send".
3. To hand the conversation to a colleague, click **"Transfer"** and choose the colleague. You can only pass it to someone on shift. The colleague gets a notification, opens the dialog and clicks **"Accept"** or **"Decline"**. Until they accept, the dialog stays with you; changed your mind? Click **"Cancel transfer"**. Dialogs being passed to you appear in "Mine" marked "passed to you".
4. **"Return to the New queue"** — if you can't continue yourself.
5. When the question is solved, click **"Close"**. If the customer writes again, the same conversation reopens with all previous messages kept.

A conversation taken by an operator belongs to that operator only: only they can reply to the customer, transfer, return or close it until they hand it over. Others see the history and can leave notes for colleagues. If you reply to a free conversation from "New", it moves to you. The account owner can click **"Take over dialog"** (for example, if the operator has left): the conversation moves to the owner and the operator gets a notification.

## The person's channels

In the card on the right, the **"Channels"** block shows where the person is: WhatsApp, Aitu, Telegram. The **"Write"** button on a row opens a chat with them in that channel. If such a chat already exists, it simply opens.

- WhatsApp and Aitu: the person's number is needed. Until they have written to you in that channel, the first message can only be a template, and the template picker opens by itself.
- Telegram: only if the person has opened your bot.
- If there are several numbers or business chats, choose which one to write from.

## 24-hour window

You can reply with normal messages while less than 24 hours have passed since the customer's last message. After that the reply box is replaced by a **"Send template"** button: choose an approved template, fill in the variables and check the preview. When the customer replies, the window opens again. More in the [FAQ](faq.md#okno-24-chasa).

To message a customer first, click **"+ Write"**, choose the channel, enter the number and send a template. The section you have open, WhatsApp or Aitu, is chosen automatically. If there are several numbers or business chats, choose which one to write from. In Aitu the first message is also only a template agreed with Aitu. In Telegram you cannot write first by phone number: the bot cannot write first, and the chat appears when the person opens the bot and taps "Start".

## Files and voice messages

- Attach a file with the paper clip or drag it into the chat. WhatsApp limits: photos up to 5 MB, video and audio up to 16 MB, documents up to 100 MB.
- Voice messages can be played at 1×, 1.5× and 2× speed.
- The **"Transcribe"** button turns a voice message into text. Transcription is paid: per minute from your balance, separately from messages. If the balance is too low, it won't start.

## Notes and quick replies

- **Note for colleagues** (Alt+Enter) is visible only to staff and is never sent to the customer.
- **Quick replies** insert a prepared text into the reply box:
  1. Click **⚡** next to 📎 or type **"/"** in the reply box. A list opens above the box; the replies used most often are at the top.
  2. Keep typing after "/", for example "/deliv", or type a word into the search: it searches reply titles and texts.
  3. Choose a reply with the ↑ ↓ arrows and press **Enter** (or click it). **Esc** closes the list.
  4. The reply is inserted where the cursor is; text you have already typed stays. `{имя}` is replaced with the client's name. Check the text and send.
- Add, edit and delete quick replies in "⚙ Settings" → "Quick replies" (the "Edit list →" link at the bottom of the list). A reply cannot be deleted from the chat, so it is not removed by accident.

## Contact card

On the right: name, tags, a note about the customer, marketing consent and stop list. If a CRM is connected, its data and a "Refresh from CRM" button are there too. For Telegram it also shows the username or user ID, "active" or "blocked the bot", and the source: the bot link the person came through. If one person writes both in WhatsApp and in Telegram, both channels are shown in the same card. Telegram has no 24-hour window, so the conversation header says "You can write any time".

<a id="id-dlya-podderzhki"></a>
**IDs for support.** At the bottom of the contact card there is a "For support" block with the conversation ID (`cnv_…`) and a "Copy conversation ID" button. Each message has an "ID" button next to the time (on a computer it appears when you hover): it shows the message ID and the broadcast ID if the message came from a broadcast. If something is wrong with a message, copy the ID and paste it into your support request; we will find the message by it. Only the account owner sees codes in verification templates in full; other employees see `****` instead of the code.

Every action in the card is a clear button:

- **"Edit"** next to the name: your own name for the contact instead of the messenger profile name.
- **"Ask for consent"** opens a window with the exact question and two buttons as the customer will see them, in this chat's channel (WhatsApp or Telegram). The question is sent only after **"Send question"**; the answer is saved to the card automatically. It is charged at your plan's price like a normal reply. The button is there while there is no consent and you can write to the customer (in WhatsApp, while the 24-hour window is open). Change the question text in Contacts → Without consent → Configure; `{channel}` in the text is replaced with the chat's channel.
- **"+ Tag"** opens your company's tags: click a tag to add or remove it, or type a new one.
- **"+ Note"**: a note about the customer that only your staff see.

## AI in chats

If AI is enabled in "AI agents", the conversation shows "AI agent is replying" or "Meta AI is replying".

- When you accept a conversation from the AI agent, a **conversation summary** is shown at the top.
- **"Take from AI"** — the conversation moves to you and the AI stays silent in it.
- **"Return to AI"** — the AI answers again.
- The **✨ "AI suggestion"** button proposes a reply that you can edit before sending.

As soon as an operator writes in a conversation, the AI no longer answers in it.

## Export conversations

The **"Export"** button in the conversation header downloads a ZIP: the message table `messages.csv` plus all photos, videos, documents and voice messages. The archive contains the whole conversation with this contact on this number, including closed conversations. In the table, statuses, directions and message types are written as words in your account language, times are in your time zone, and columns are separated by semicolons.

To export by period, number, operator or contact, open **"Balance & plan" → "Data storage" → "Export conversations…"**.

The owner and the accountant can export: the archive holds all of the company's conversations. Only what has not yet been deleted under the retention period is included.
