# Templates

A template is a text approved by Meta in advance. Only a template lets you message a customer first, or reply when more than 24 hours have passed since their last message.

## Categories and prices

| Category | Use for |
|---|---|
| Marketing | promotions, discounts, news, abandoned-cart reminders |
| Utility | order status, bookings, invoices, delivery: things the customer expects |
| Authentication | login and verification codes |

The price depends on the category and the recipient's country. The template list shows the price for Kazakhstan; the full tariff is in "Balance & plan" → "Message prices".

## Create a template

1. Click **"+ New template"**.
2. Choose the number, language and category.
3. Name: lowercase Latin letters, digits and `_`, for example `order_ready`.
4. Write the text. Variables are written as `{{1}}`, `{{2}}` in order. Each needs an example: Meta looks at it during review.
5. Optionally add a header, a footer, up to two quick-reply buttons and a link button.
6. For marketing, tick **"Add an Unsubscribe button"**: pressing it puts the person on the stop list at once.
7. The preview is on the right. If something breaks Meta's rules, a hint below tells you what to fix.
8. Click **"Submit for review"**.

## Statuses

Draft → In review → **Active**. Meta can **pause** an active template because of complaints, or **disable** it. If Meta refuses, the template becomes **"Rejected"**. Meta changes the status; the platform receives it automatically and sends you a notification.

Review usually takes from a few minutes to a day.

## The template was rejected

Select the template: the rejection reason and a hint are on the right. Click **"Fix and resubmit"**. Common reasons:

- variables out of order, without examples, or at the very start or end of the text;
- promotional text in the "Utility" category: change the category to "Marketing";
- big promises (gifts, "guaranteed") without the company name.

## Other actions

- **"Refresh list"** pulls in templates created outside the platform.
- **"Send me a test"** sends an active template to your own number. The test is charged at your tariff. If the template has an image, video or document in the header, variables, or a button with a link or code, the test window asks you to fill them in: the samples from the template are filled in, and you can upload the file or give an https:// link. The test does not open a chat in "Chats"; if someone replies to it, a normal new chat opens.
- **"Delete"** is for the owner only and needs confirmation. Meta deletes the template in all languages, and the name can't be reused for 30 days.

If a template is paused, campaigns using it are paused automatically.

## Aitu templates

Aitu templates are approved by Aitu and added to the platform by your manager together with the text language. They are on a separate "Aitu" tab above the list, next to the "WhatsApp" tab. The "Business chat" column shows which business chat sends the template, and the "Price" column shows the Aitu broadcast price under your plan. Through the API an Aitu template is sent the same way as a WhatsApp one: by name and language. You can send yourself a test of an Aitu template by phone number: Aitu does not report delivery, so the test is charged on sending, and nothing is charged if the number is not in Aitu. Only your manager can remove or change an Aitu template.
