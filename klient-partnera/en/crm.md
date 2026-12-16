# CRM integrations

Connect your CRM so operators and AI see customer data right in the chat, and the conversation summary goes back to the CRM.

Supported: **Bitrix24**, **amoCRM / Kommo**, **HubSpot** and **your own CRM** via API. You can connect one CRM.

## Connect

1. Click **"Connect"** next to your CRM.
2. Paste the access key:
   - **Bitrix24:** "Developer resources" → "Other" → "Inbound webhook". Permissions: CRM (crm) and Users (user). Copy the whole webhook URL.
   - **amoCRM / Kommo:** account address and long-lived token.
   - **HubSpot:** Settings → Integrations → Private Apps → Create. Scopes: `crm.objects.contacts` (read, write), `crm.objects.deals.read`, `crm.objects.owners.read`. Paste the token.
   - **Your own CRM:** your API address (https only) and a token. We send POST requests with the header `Authorization: Bearer <token>`.
3. Enter a customer number that definitely exists in the CRM and click **"Check"**. You will see which data came through.
4. Choose what to turn on:
   - assign a new conversation to the responsible manager from the CRM (if they are an operator in the cabinet with the same e-mail);
   - write the summary of a closed conversation as a comment on the CRM contact.

## What you see in the chat

Name from the CRM, latest deals (amount, stage), responsible manager, your custom fields (for your own CRM). Data refreshes when the customer writes, at most once an hour. An operator can refresh it with "Refresh from CRM".

## If the CRM is unavailable

The summary is resent automatically, up to 8 attempts with growing pauses. The error is shown on the CRM card.

Keys are stored encrypted and never shown in full. To disconnect, click **"Disconnect and delete"**: CRM data in contacts is cleared.

Google Sheets is connected through "Contacts" for now: upload the sheet as CSV.
