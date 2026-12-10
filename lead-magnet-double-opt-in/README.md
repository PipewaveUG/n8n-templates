# Deliver a lead magnet with double opt-in via Outlook and HubSpot

## Who is it for

Consultants, agencies and B2B marketers who offer a PDF, checklist or template on their own website and need a confirmed opt-in before the address goes into the CRM. Useful if you do not have a marketing automation tool with double opt-in, or if you want the confirmation email to come from your own Outlook mailbox.

## What it does

The workflow has two webhooks.

The first receives the form data from your landing page. It creates a random token, stores the lead with status `pending` in a Data Table and sends a plain-text confirmation email through Microsoft Outlook. The form gets `{ "ok": true }` back.

The second webhook is the link in that email. It looks up the token, sets the lead to `confirmed`, sends the download link by email and creates or updates the contact in HubSpot. If your form passed a traffic source (for example `chatgpt`, `google-organic`, `linkedin`), the source is written to the contact, and known sources are mapped to a category. The visitor is then redirected to your thank-you page. An unknown token returns an error page with a link back to the form.

HubSpot only receives contacts that clicked the link.

## How to set up

1. Create a Data Table with the text columns `email`, `first_name`, `last_name`, `company`, `how_heard`, `role`, `team_size`, `use_case`, `source`, `referrer`, `token`, `status`, `created_at`, `confirmed_at`. Select it in "Store lead", "Find token" and "Mark as confirmed".
2. Connect a Microsoft Outlook credential in "Send confirmation email" and "Send lead magnet".
3. Create a HubSpot private app with read and write access to contacts and select the credential in the three HubSpot nodes.
4. Create the contact properties `leadmagnet_role`, `leadmagnet_team_size`, `leadmagnet_use_case`, `lead_source_detected`, `lead_source_details` (text) and `lead_source_category` (dropdown with the options `ai_search`, `search_engine`, `linkedin`).
5. Fill in both Configuration nodes: name of the lead magnet, sender name, production URL of the confirmation webhook, download URL, thank-you page, landing page.
6. Set your website as allowed origin in "Form request" and send the form as JSON POST with the field names from step 1 (`email` and `first_name` are enough).
7. Activate the workflow and test with your own address, including a wrong token.

## Requirements

- n8n with Data Tables, reachable from the internet
- Microsoft 365 or Outlook mailbox
- HubSpot account with a private app
- A landing page that can send a POST request

## How to customize

- Rewrite subject and body of both emails. They are plain text on purpose.
- Replace the Outlook nodes with Gmail or SMTP if you use another mailbox.
- Adjust the source mapping in "Source category known?" and "Upsert contact with source category" to your own channels.
- The confirmation link has no expiry and works more than once. Add a check on `created_at` or `status` after "Find token" if that matters to you.
- The HubSpot nodes continue on error, so the visitor still reaches the thank-you page if HubSpot rejects a property. Check executions after the first tests.
- There is no rate limit on the form webhook. Add a captcha or honeypot on the landing page.

## Files

- `workflow.json`: the workflow

Import: in n8n open a new workflow, choose "Import from file" and select `workflow.json`.
