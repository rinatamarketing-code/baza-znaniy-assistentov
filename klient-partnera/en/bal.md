# Balance & plan

Here you see how much money you have, what it is spent on, and top up the balance.

## What's on the screen

The page has four tabs.

- **Balance and transactions.** Four figures: balance, reserve for campaigns (returned if a message is not delivered), spending this month and the next subscription fee with its date. Below: **spending this month by channel** (Telegram shows "included in the plan" if its messages are not charged), subscription, AI and the total; **"How to top up"** (invoice, card) and **transactions** with an "all / top-ups / charges" filter, a channel icon and an **"Export"** button (CSV for Excel: all transactions; “Amount” is rounded to cents as on screen, “Amount without rounding” is exact, as in the balance log). Data storage, the Telegram bot fee and Telegram messages are listed separately. “Spending this month” on the Home page and here is the same figure: refunds and the exchange-rate adjustment are included, manual adjustments are not. If the balance runs out, a red bar appears at the top with the amount needed for the subscription and a "Top up" button. On a phone each transaction is a separate row: name and amount on top, channel and date below, and the **"?"** button ("How it was calculated") on the right.
  Campaign reserve returns are shown as one row per hour, for example “…, 09:00–10:00, messages: 8”. The row time is the first return in that hour. While the hour is in progress the row is marked “hour still in progress” and may grow; after the hour ends the row never changes, and new returns appear as new rows. The **“▸”** button expands the row: recipient number, message ID, reserve and why it was returned. The export has the same rows as the screen.
  The subscription and other monthly services are labelled with the month and dates, for example “Subscription for December 2026 (01.12 – 31.12)”. The first month after connection runs from the connection day to the end of the month, for example “for November 2026 (20.11 – 30.11)”.
- **Plan.** Plan name and the date it applies from, subscription fee, payment method. The **"What is included and what it costs"** table: how many numbers, bots, SMS connections and operators are included and how many you have connected; prices beyond the plan ("+ number", "+ bot", "+ SMS connection", "+ operator"); WhatsApp prices per delivered message for your country and a **"Prices by country"** link; message prices for the other channels in your plan (Aitu has separate service and marketing prices: the type depends on the template); beyond the included amount it may say "included in the plan" or "no more allowed" — then you can connect more only through your manager. Only the channels in your plan are shown; extra modules with an "Enable" or "Request" button. Below: **connected services**. If you have your own prices under your contract, "individual terms" is shown next to the plan name. "Included in the plan" is shown only where the plan says so. For a "by contract" channel you have not connected yet, prices are replaced with "by contract, your manager will confirm". "Price being confirmed, we are on it" means the price is still being set: such messages are not sent yet, and your manager already knows.
- **Data storage.** Space used and what takes it up (photos and videos, documents, voice messages, message text), how many months are kept in the plan, whether extended storage is on, and the chat archive by month. In the "Choose an option" card, choose how to pay for storage: by volume (per started GB) or in packs. Until you choose, we charge by the cheaper option. If storage is already on, the new option applies from the next charge on the 1st. The archive is a ZIP with messages.csv, an exact copy of the conversations. Do not open it by double-clicking in Excel: a customer message like “=HYPERLINK(…)” will run as a formula. Open it via Excel → “Data” → “From Text/CSV” and set the column type to “Text”.
- **Invoices.** Invoices and acts in one list with an "all / invoices / acts" filter. An act is stored and signed in "Documents"; here its row opens the same file.

## Top up the balance

1. Click **"Top up"**. The window already has a suggested amount, with more options next to it: the subscription, the subscription plus spending like this month, and an amount with a margin. You can type your own.
2. Choose how to pay: **invoice** or **card** (until card payment is connected it is marked "coming soon").
3. The platform creates an invoice with {PARTNER_NAME}'s bank details. VAT is included in the amount. The invoice opens in a new tab; you can print it or save it as PDF.
4. Pay the invoice by bank transfer from your company account.
5. The money is credited as soon as it reaches our account. You will get a notification.

Companies outside Kazakhstan receive an Invoice in English and Russian, with bank details for an international transfer (IBAN, SWIFT, correspondent bank) and a note that the service period is confirmed by monthly certificates of services rendered (a monthly invoice shows that month). If your contract needs a contract registration number (UNK), send it to your manager and it will appear on the invoice.

If an invoice is cancelled (for example, it has an error), the document is marked "Cancelled" — do not pay it; your manager will issue a new one.

If card payment is connected, choose "By card" in the window: the bank fee is added to the amount and the money is credited at once.

## Change plan

If the builder is on for your plan, the “Plan” tab has a **“Change plan”** button.

1. Click **“Change plan”**. The “Build your plan” window opens.
2. The platform is always included. Use the **−** and **+** buttons to choose how many WhatsApp numbers, bots and operators you need. You cannot set less than what is connected now.
3. Turn extra modules on or off with the switches. Modules marked “by contract” are enabled by your manager: they have a **“Request”** button. If you request such a module, the request always goes to your manager for confirmation, even if the plan is usually assigned automatically. The manager enables the module after confirming.
4. At the bottom you see what you pay now, what the new plan will cost per month, and from which date it applies.
5. Click **“Send request”**. Your manager confirms the request, and the answer arrives in “Support”. If the plan is assigned automatically, the button says “Assign from …”.

Changes sent by the 15th apply from the 1st of next month, later ones a month after that. Until the new plan starts, you can cancel the request: on the “Plan” tab click **“Cancel request”**. From the 1st the subscription equals the new plan amount; numbers and operators up to the chosen quantity are included in it.

## Prepayment and postpayment

- **Prepayment:** you top up first, then spend. If the money runs out, sending stops.
- **Postpayment:** you work within a credit limit and get an invoice for actual usage at the start of the next period. If this invoice is not paid on time, sending stops until it is paid. An advance invoice for the subscription and a top-up invoice never stop sending. An unpaid invoice is shown on the Home page: a yellow bar with the date to pay by, or a red one if sending has already stopped. The bar has “Download invoice” and “All invoices” buttons. Sending resumes by itself after payment. With postpayment there are no reserves: no “Reserve…” lines in operations and no “Reserved” tile. “Balance” and “Used” show what has already been charged. While a broadcast is being sent, its cost takes up part of the credit limit: under the “Used” bar you will see “another … — broadcasts being sent now”. For undelivered messages this part of the limit is freed.

The payment method and the limit are set by your {PARTNER_NAME} manager under the contract.

<a id="esli-balans-v-minuse"></a>

## If your balance is negative

If there is not enough money for the subscription or a licence (or the credit limit is exceeded on postpayment), the service is still activated and the balance goes negative. You and your manager get a notification with a payment deadline; the "Balance & plan" page shows a "Please pay by …" bar. Until that date everything works as usual, but messages and campaigns beyond your money are limited to about one monthly subscription fee: the bar shows how much is left. After that, top up to continue. A reminder comes one day before the deadline.

If it is not paid by the deadline, sending paid messages and broadcasts stops. Incoming messages and chats keep working. Sending reopens automatically after payment.

## How money is charged

- **Messages** — at your plan's prices, only after delivery. The price depends on the template category and the recipient's country. Replies within the 24-hour window are also charged at your plan's price (category "Replies in the window"). Messages Meta does not charge for (for example, within 72 hours after an ad) are included in your plan. A charge is dated by the delivery time in the status: a message delivered on the 31st at 23:50 belongs to that month, even if the status arrives on the 1st.
- **Subscription, operator licences, AI packages** — by calendar month, in full on the 1st. If you activate a service mid-month, you pay for the full month. Only a {PARTNER_NAME} manager can recalculate by days, and only the WhatsApp subscription.
- **AI beyond the package** — per conversation or reply.
- **Voice transcription** — per minute (per second, rounded up), separately from messages.

Amounts in tenge are linked to the euro exchange rate: WhatsApp prices are in euro, so our amounts change when the rate changes. Tariff prices are stored in euro. Individual prices under your contract are also set in euro and converted at the same rate. Under the tariff on the "Balance & plan" page you can see which rate is used for the tenge amounts.

## Active services

The **"Active services"** block shows, for each service (subscription, licences, AI packages), the day it is paid up to (**"Paid until"**) and the last day to request cancellation (**"Cancel by"**).

To cancel a service, click **"Cancel"** → **"Submit request"**. A request filed by the 15th (inclusive) ends the service from the 1st of the next month. A request after the 15th ends it a month later. You can withdraw a request with **"Withdraw request"**.

## Renewal: reserve 15 days before the 1st

15 days before the 1st, the amount for the next month of the subscription and of each operator licence is **reserved** on the balance. This money can't be spent on messages or campaigns. On the 1st it is charged. The status is shown in the **"Renewal reserve"** column: reserve date, "reserved", "invoice issued" or "not enough money".

- If there isn't enough money for the reserve, you get a daily reminder "Not enough money for renewal". Top up the balance.
- If there is still no money by the 1st, the subscription and licences are renewed anyway and the balance goes negative — see ["If your balance is negative"](bal.md#esli-balans-v-minuse).
- On **postpayment**, instead of a reserve, an invoice for the next month is issued the same day. In "Invoices" it is labelled "service in advance".
- If a cancellation request was filed by the 15th, no reserve is made.

More about periods and cancellation: [FAQ](faq.md#periody-oplaty).

## Tariff change

A new tariff or new prices take effect from the date your manager sets; until then everything is charged at the old prices. If the tariff goes up mid-month, a surcharge for the remaining days is charged from that date: (new price − old price) × remaining days ÷ days in the month. A module that was included in the subscription and becomes paid also counts as a price increase. If the tariff goes down, the new prices apply from the 1st, on the same terms as cancelling a service, or from the date agreed with your manager. If, by agreement, the tariff goes down mid-month, the difference for the remaining days is returned to the balance, calculated the same way as a surcharge. On postpayment, compensations and other credits in your favour appear in the monthly invoice as a separate “Credit” line with a minus sign. You will get an email as soon as a price change is scheduled, and a reminder a few days before the date (usually 3 days). You can see the new prices in the calculator on this page.
