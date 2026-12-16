# AI agents

An AI agent can answer customers in chats instead of operators, or suggest replies to operators. AI is paid **separately** from messages.

Terms: an **AI agent** answers using AI. An **auto-reply** is a fixed text you write, without AI; it is sent when AI is off.

## Who answers customers

Choose one of three options:

| Option | How it works |
|---|---|
| **Operators only** | AI doesn't answer. If operators are busy or it's outside working hours, the auto-reply is sent. |
| **Platform AI agent** | Your agent with instructions, a knowledge base and CRM data. It answers in all channels, hands difficult cases to an operator and can suggest replies to operators. |
| **Meta AI** | Meta Business AI agent on your WhatsApp number. It learns from your website and catalogue in Meta Business Suite and hands the conversation to an operator by itself. |

The owner can switch the option. The choice applies to all numbers in the cabinet.

## What the page shows

- **Agent card** (with "Platform AI agent"): name, status, the start of the instructions, what is in the knowledge base, the words on which the agent hands over to an operator 🧑‍💻, and when it answers. **"Set up agent"** opens its settings, **"Test in a chat with the agent"** opens the test chat.
- **Channels**: for each number and bot, how many replies the AI gave this month, how many conversations were handed to an operator 🧑‍💻, and the **"AI replies"** switch.
- **Month totals**: AI replies (by channel), handed to operators and the share of such conversations, how much was charged for replies and at what price, and whether the "AI agents" module is on. The price per reply is shown exactly, with decimals; if AI replies are included in your plan, it says "included in the plan" instead of a price.

## When the AI agent answers

The mode is set in "Chats" → "⚙ Settings" → "AI and auto-reply" (the agent card links there in the "When it answers" row):

- **always**;
- **first** — the AI agent keeps the customer engaged until an operator accepts the conversation;
- **when operators are busy or the customer waits longer than N minutes**;
- **only outside working hours**.

While the AI agent holds the customer, the conversation stays in "New" marked "AI". The agent answers simple questions, collects the gist and tells the customer their place in the queue. When an operator accepts the conversation, the AI agent goes silent and the operator sees a **conversation summary**. Conversations the agent handled overnight are distributed to operators in the morning.

**Auto-reply.** If AI is off, the customer gets the text you set. You can use `{queue}` (place in the queue) and `{wait}` (estimated wait). The auto-reply is sent at most once every 12 hours per conversation.

## Meta AI

1. Choose **"Meta AI"**.
2. Write what the agent tells the customer when it hands over to an operator, and click "Save".
3. The Meta agent's knowledge, tone and forbidden topics are set up only in Meta Business Suite → Business AI.

To answer yourself, just write to the customer in the chat: the agent steps aside.

## Platform AI: reply settings

1. Choose **"Platform AI agent"** and click **"+ Agent"** (or "Set up agent" on an existing one).
2. Choose what the agent does: **"Answers customers"** or **"Suggests replies to operators"**. One agent of each type works at a time.
3. At the top of the agent page are its name, the **"Replies to customers"** switch and "Save". Below are four blocks:
   - **1. How it replies:** name; tone — friendly, neutral or formal; style in your own words, for example "Short, 1–3 sentences, no emoji"; greeting in the first reply; reply languages. The agent answers in the customer's language; if the customer writes in another language, in the first one ticked.
   - **2. Instructions** — what the agent does and how it runs the conversation.
   - **3. Knowledge base** — facts about the company, prices, terms. **"+ File"** uploads a PDF, Word (.docx), Excel (.xlsx), TXT or CSV file: the agent knows its text from the next reply, the file itself is not stored. Files are listed below the field: **"Replace"** uploads a new version, **×** deletes it. A scanned PDF without text won't work: paste the text via **"+ Text"**, which adds a new paragraph. The platform sets limits on file size, text per file and number of files; if a file is larger, split it into parts. Here are also **frequent questions** ("+ Question") and **links the agent may give customers**: the agent gives only these links and doesn't read the pages, so move anything important into the knowledge base.
   - **4. When it hands over to an operator 🧑‍💻** — words on which the conversation goes straight to an operator (add with "+", remove with the cross), the **"The agent is not sure of the answer"** tick box and **forbidden topics**: the agent doesn't discuss them and hands the question to an operator.
4. In the **"Test the agent"** window on the right, ask questions as a customer would. The test uses the settings on the left, even unsaved ones. Replies are not sent anywhere and are not charged. "Start over" clears the test chat.
5. Click **"Save"**.

**AI level.** Platform AI replies at one of the levels: ★ Basic, ★★ Standard or ★★★ Maximum — the more stars, the smarter the replies. Your level is shown in “Balance & plan”; you can change it through your manager. The agent does not say which technology it runs on: to such a question it replies that it is your company's AI assistant.

## Department AI agent

If the Departments module is on, when you create an agent you can choose **«For whom»**: the whole company or a department. A department agent replies (or suggests) only in conversations of that department's numbers. Conversations of other numbers are handled by the company agent. The company and each department can each have their own active agent of each kind. If the department is archived or the module is off, the company agent replies.

## When the AI agent hands over to an operator

- the customer wrote a word from the list or touched a forbidden topic;
- the agent is unsure about the answer;
- the customer asks for a person, complains, or the question needs a staff decision;
- the balance is too low or the daily AI limit is reached.

While all operators are busy, the agent keeps the customer and doesn't hand over on keywords: the conversation is already waiting for an operator. Once an operator takes a conversation, the AI stays silent until someone clicks "Return to AI".

The AI agent answers only inside the 24-hour window after the customer's message.

## AI by channel

There is one AI agent for all channels. The "Channels" card shows for each channel how many replies the AI gave this month, how many conversations were handed to an operator, and the "AI replies" switch. Turn it off for a bot if only operators should answer there. The out-of-hours auto-reply keeps working.

AI from Meta works only in WhatsApp. For the AI to answer in Telegram, choose "Platform AI agent".

## Payment

The billing unit is set in your tariff: **an AI conversation per 24 hours** or **an AI reply**. Suggestions to operators count; the test chat does not. Your tariff may include a package of units per period; beyond it, each unit is charged from the balance. When 10% of the package is left, you get a notification. Usage and charges are shown at the bottom of the section.
