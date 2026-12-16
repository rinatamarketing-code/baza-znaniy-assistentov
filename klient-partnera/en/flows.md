# Scenarios

## What “Scenarios” are

A scenario replies to customers in WhatsApp and Telegram on its own: it greets them, shows buttons, asks questions, saves answers to the contact card and hands the dialog to an operator or the AI agent. You build it from blocks, like a diagram, without a programmer.

**How to get it.** The “Scenarios” section appears in the cabinet menu when the module is included in your plan. If the section is missing, write to your manager or to “Support”.

**Who works with scenarios.** The cabinet owner creates and edits them. An analyst can only view. Operators don't see the section, but in chats they see the “handled by a scenario” label.

## How to make a scenario

A scenario starts working only after you click “Publish”. Until then you can change it freely: customers won't see anything.

### Step 1. Create a scenario

1. Open **“Scenarios”** in the menu and click **“+ New scenario”**.
2. Enter a name, for example “Taking orders”.
3. Pick a base and click **“Use as a base”**:
   - **“Menu with buttons”** — a greeting and choice buttons;
   - **“Lead capture”** — questions and a handover to a manager;
   - **“From scratch”** — only the “Start” block, you build the flow yourself.

### Step 2. Build the flow

1. On the **“Flow”** tab, click a block — its settings open on the right.
2. To add a block, pick it in the list on the left: it connects after the selected block right away.
3. In text you can use `{name}` for the customer's name and `{Field name}` for a contact field value. For example: “Hello, {name}!”.
4. Changes are saved automatically, but customers see them only after publishing.

**How to draw an arrow.** Arrows aren't drawn with the mouse: the flow builds them from the block settings.

1. Click the block the arrow should start from.
2. In the list on the right, choose where to go next:
   - for a button — the list next to its label;
   - for a message without buttons and “Tag and field” — “Next”;
   - for a question — “Answer accepted” and “Didn't fit twice”;
   - for a condition — “Yes” and “No”;
   - for a message with buttons, also “Replied without a button”.
3. The list has all blocks of the flow, “— end of scenario —” and the “New block” group: pick an item there and a new block is created with the arrow already in place.

Even simpler: select a block in the flow and click a new block in the list on the left — the arrow to it appears by itself. To remove an arrow, choose “— end of scenario —”.

| Block | What it does |
| --- | --- |
| Message | Text and up to 3 buttons in WhatsApp (label up to 20 characters). Each button leads to its own block. |
| Question | Asks a question and saves the answer to a contact field. It can check the answer: number, phone number, email. If it doesn't fit, it asks once more. |
| Condition | Splits the path into “yes” and “no”: by a contact field or tag, number, working hours, message text. |
| Tag and field | Adds or removes tags and writes a value to a field. |
| AI agent | The AI agent from the “AI agents” section replies from here on. |
| To operator | Sends a last message and moves the dialog to “New”. You can leave a note for the operator. |
| End | A last message; you can close the dialog right away. |

Blocks marked “Coming soon” don't work yet, they will appear later.

### Step 3. Set up the start

1. Open the **“Start and rules”** tab and choose when to start:
   - **“First message in a dialog”** — the customer wrote for the first time or after a closed dialog;
   - **“Keywords”** — words separated by commas (order, delivery, price);
   - **“Any message”** — when the dialog is with neither an operator nor the AI agent.
2. In **“Numbers & bots”**, tick where the scenario works.
3. **“Priority”** matters if you have several scenarios: the one with the lower number starts.
4. Click **“Save”** at the bottom of the card.

### Step 4. Publish

1. Click **“Publish”**. You'll see “Version 1 published: the scenario is live”.
2. If the button is pale, the flow has errors: the list above the flow and the red frame show what to fix.
3. To pause a scenario, click **“Turn off”**; to resume, click **“Turn on”**.
4. After edits, the list shows “on · has changes”: click “Publish” again.

### Step 5. Track the results

- **“Statistics”** — how many runs there were in 30 days, how many reached the end, went to an operator or the AI agent, and how many customers reached each block.
- **“Versions”** — all publishes. **“Restore this version”** publishes the old flow again.
- In chats, a dialog handled by a scenario is labelled “handled by a scenario”. An operator can click “Take over from the scenario” or just write — the scenario stops.

## Cost and limits

The top of the “Scenarios” section shows how many runs are used and how many scenarios are on. The exact numbers depend on your plan, which you can see in “Balance & plan”.

### Billing

- **A run** is one customer going through the scenario from the start. Your plan includes a number of runs per calendar month.
- **Above the limit**, either each run is charged at the plan price, or new runs are paused until the 1st of the month. In the details and the invoice this is the “Scenario runs above the plan” line.
- **Messages and AI replies** inside the scenario are charged as usual, separately from runs.
- If the balance doesn't cover a paid run, a new run won't start.

### Limits

- How many scenarios can be on at once depends on the plan (“Scenarios on: 1 of 3”).
- Buttons in WhatsApp: no more than 3 per message, label up to 20 characters.
- A scenario starts for one customer no more than once per 24 hours.
- If the customer doesn't reply for a long time, the scenario ends and the dialog goes to an operator.
- While a scenario runs, the AI agent and auto-reply stay silent and the dialog is not in “New”.
- In WhatsApp, a scenario replies only to the customer's messages, within the open 24-hour window.

## If something doesn't work

| What you see | What to do |
| --- | --- |
| There is no “Scenarios” section in the menu | The module isn't included, or you have the operator role. Write to your manager or sign in as the cabinet owner |
| The section is visible, but there are no buttons | An analyst can only view. Sign in as the cabinet owner |
| “Publish” is pale | The flow has errors: see the list above the flow and the red blocks |
| “your plan allows no more than N active scenarios” | Turn off another scenario or write to your manager |
| The scenario is published but doesn't reply | Check “Start and rules”: is the number ticked, does the start condition match. The dialog must not be with an operator; the same customer goes through the scenario once per 24 hours |
| Runs stopped in the middle of the month | The runs in your plan ran out or the balance is too low. Top up the balance or write to your manager |
| Edits don't work | The status is “has changes”: click “Publish” |
