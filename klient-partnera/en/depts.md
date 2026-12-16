# Departments

This section is for a company where several departments work separately, for example marketing, collections and customer service. It is still one company: the balance, plan, contract, invoice, closing documents and contacts are shared. Each department has its own staff and its own numbers. The section is available if the "Departments" module is included in your plan. The cabinet owner manages departments.

## How to create a department

Click **"New department"** and enter a name. Then click **"Edit"** on the department: tick the department's staff and choose who the opt-out from this department's ads applies to, **"Whole company"** or **"This department only"**. One employee can work in several departments.

## Department numbers

In the **"Numbers and departments"** table, choose a department for each number. A **"Whole company"** number is shared.

## Who sees what

- A department operator sees only chats of their department's numbers.
- The owner, accountant and analyst see all departments.
- An operator without a department sees everything, as before.
- A new chat on a department's number is assigned only to that department's operators. It cannot be handed over to an employee of another department.

## Archive

A department cannot be deleted, but it can be archived with **"Archive"**. Its numbers become shared, history and reports are kept. You can restore a department on the **"Archive"** tab with **"Restore from archive"**.

## Stop list by department

In the stop list the **«For whom»** column shows whether an entry applies to the whole company or to one department only. More: «Stop list» help.

## Own AI agents, API keys and webhooks

A department can have its own AI agent, API keys and webhooks: when creating them choose the department under **«For whom»**. Templates are the department's own: a template belongs to a number, and a department operator sees only the templates of their department's numbers. More: «AI agents» and «API and webhooks» help.

## Department reports

In «Detail» and «Statistics» you can choose a department. Each message belongs to the department that handled it at the time of sending or receiving: if a number moves to another department or a shared-number conversation is passed to another department, past messages stay with the previous one. A reply to a campaign belongs to the campaign's department. The invoice and closing documents stay shared for the company.

## Control: limits and heads

If the **“Departments · Control”** package is included in your plan, the department's **“Edit”** window also has:

- **Department spending limit** and **period**: per day, per week or per month. You choose the period. An empty field means no limit.
- **Share of the Meta daily limit, %**: how much of the WhatsApp daily limit the department may use. The shares of all departments together cannot exceed 100%.
- **Department heads**. The **“can change department limits”** checkbox lets a head change the limit and share of their department.

When the spending limit is used up, this department's campaigns, templates and API sending stop until the next period: a day starts at 00:00, a week on Monday, a month on the 1st. Chat replies still go out. The owner gets a notification. Department spending includes messages from the department's numbers and the reserve of its running campaigns. AI, subscription and seats count as company-wide spending.

If the Meta share is used up, the department's campaigns do not stop: the remaining messages go later, when the share renews.

## Departments summary

The **“Departments summary”** section under “Reports” shows spending, remaining limit, Meta share and today's messages for each department. The owner sees all departments, a head sees only their own. Messages and spending belong to the department the number was in at the time of sending or receiving: if a number moves to another department, its past history stays with the previous one.

## Shared number

If the **“Departments · Shared number”** package is included in your plan, one company-wide number can serve several departments. In **“Numbers and departments”** tick **“department queues”** for the number (it must be a company-wide number, not a department's).

- Each department has its own queue: a department employee sees in “Chats” only their department's conversations on this number.
- A reply to a campaign goes to the department that sent the campaign. If the person wrote to a department before, the conversation goes back there.
- Other new conversations go to the **“No department”** tab. Those on duty handle them.
- To pass a conversation to another department: **“Transfer” → “To department”**. The person on duty, the owner or an employee of the department handling the conversation can do it.

## On duty for the shared number

In the **“On duty for the shared number”** card the owner marks who may be on duty. An employee turns on the **“On shift · on duty”** status in “Chats” themselves. Those on duty see the “No department” tab and get new conversations without a department; with several on duty, conversations go in turn. A break or going off shift ends the duty.
