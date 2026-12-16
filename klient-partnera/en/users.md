# Users & roles

Here the owner invites colleagues and gives them roles.

## Add a user

1. Click **"+ Add"**. The "New user" window opens.
2. Enter the name, e-mail, phone (verification codes are sent there) and role. The phone number is checked: a number with letters will not be saved.
3. If the role takes an operator licence, the platform shows the amount. Confirm the charge.
4. Click "Add". Your colleague gets an email with a link.
5. They open the link and set their own password. The link is valid for 3 days.

## Roles

| Role | Can do |
|---|---|
| Account owner | everything, including money, users, number connection and dangerous actions |
| Operator | chats, contacts, templates; customer numbers if “See customer numbers” is ticked |
| Accountant | balance and invoices, message details, statistics, documents, support |
| Analyst | view campaigns, scenarios and templates, message details, statistics, support; sends nothing |
| Technical specialist | integrations: numbers and channels, API keys, webhooks, website chat, outage notices; no money and no conversations |
| Campaign manager | campaigns (SMS included), templates, address books and the stop list; without «Chats»; takes its own seat |

A cabinet must always keep at least one owner.

## Operator licences

Everyone who works in chats (the owner and operators) takes a **licence**. Accountants, analysts and technical specialists don't take a licence.

- Licences are paid by calendar month, in full on the 1st, with no per-day recalculation.
- A licence above the paid ones is charged for the full month, even if you add the operator mid-month.
- The "Operator licences" block shows how many of the seats included in your plan are taken and what the next seat costs, for example: "3 of 3 seats included in the tariff are taken. The next seat is a licence at 5,000 ₸ per month."
- An archived user frees the seat. To stop paying for a licence, file a cancellation request ("Balance & plan" → "Active services") by the 15th: it ends from the 1st of the next month. More: [FAQ](faq.md#otklyuchit-uslugu).

## Campaign manager licences

A campaign manager takes **its own seat**, separate from an operator seat: it has its own price in the tariff and its own number of seats included in the subscription. The «Campaign manager licences» block shows how many seats are taken and what the next one costs.

- The licence is paid like an operator licence: for the calendar month in advance, renewed on the 1st.
- If the tariff sets no price for such a seat, no campaign manager can be added beyond those included: the platform says there is a problem, and the platform manager gets an alert.
- Changing an operator into a campaign manager is a new seat of the other kind: the platform shows the amount.

## Other actions

- **"Edit"** — name, role and phone, and for an operator also "See customer numbers" (see [below](users.md#nomera-klientov)).
- **"To archive"** — when a colleague no longer works with you. They can't sign in, and open sessions close. A user can't be deleted, and nothing is deleted: their name stays in the journal, chats, broadcasts and reports. You can't archive yourself or the last owner.
- **"Password reset link"** — the user gets an email with a link and sets a new password themselves. You never see the password. Until they change it, the old one keeps working.
- **"Change email"** — the sign-in email. Enter the new one: it gets an email with a link, the previous address gets a notice. Until the link is opened, sign-in stays with the previous email. After confirmation the password stays the same, the user is signed out on all devices and the previous address gets an email. You change your own email yourself, with your current password. While the change awaits confirmation, you can cancel it in the same window. Every action is logged.

<a id="nomera-klientov"></a>
## Customer numbers: hide them from an operator

If an operator does not need to see your customers' numbers, open **"Edit"** for the operator and clear **"See customer numbers"**. It is ticked by default.

Without the tick the operator sees numbers masked, for example `+7 701 *** 40`, in every channel: the chat list, the contact card, contact books, the stop list and notifications. They still reply in chats and can write first to a number they were given. In search a customer can be found only by the full number. Message text is not hidden: if a person typed a number in a message, the operator will see it.

The owner always sees numbers; the accountant and the analyst see the mask anyway. If you change the operator's role, the tick returns to its default. Every change is written to the log.

<a id="arhiv"></a>
## Archive

The list has two tabs: **"Active"** and **"Archive"**. "Active" opens first, so former colleagues don't get in the way. Both tabs have search by name, email or phone and a role filter. A long list pages by 50.

The "Archive" tab shows when and by whom a user was archived. "platform" means the platform or its staff did it. **"Restore from archive"** opens sign-in again with the previous password. If the password is forgotten, send a "Password reset link". If it's an owner or operator and no licence is free, the platform shows the amount before restoring.

An archived user is not offered when passing a chat. Archiving and restoring are recorded in the journal.

<a id="chasovoy-poyas-kompanii"></a>
## Company time zone

The owner sees the “Company time zone” block at the bottom of the page. Quiet hours for notifications, marketing broadcast hours, chat and AI agent working hours, statistics and reports follow this zone. All users who have not chosen their own zone under “Password and sign-in” also see times in it.

Invoices, the calendar month and the exchange rate use the contract's time zone, which the same block shows. Changing the company zone does not change them. The change is recorded in the log.
