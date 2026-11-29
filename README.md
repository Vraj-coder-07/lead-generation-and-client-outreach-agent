# Lead Generation & Cold Outreach Agent (n8n)

An n8n workflow that finds businesses in a chosen niche and location, drafts a personalised cold email for each, sends it through Gmail when a public email address exists, and logs every lead to Google Sheets.

![Workflow overview](images/workflow-overview.png)

## How it works

1. **Lead Request Form** – you describe your service, target niche, location, number of leads (max 25) and your signature.
2. **Read Existing Leads** – loads leads already in the Google Sheet so they are skipped.
3. **Find Leads and Draft Emails** – an AI agent (Claude) uses **Brave Search** and **Firecrawl** to find real businesses, collect published contact details, and write an 80–140 word email for each. It never guesses email addresses.
4. **Split Leads → New Leads Only → Cap at Requested Count** – de-duplicates by website/email and limits to the requested count.
5. **Has Public Email** – leads with an address get emailed via **Gmail**; the rest are marked *No email found*.
6. **Save Lead to Sheet** – every lead is appended with status *Sent*, *Failed* or *No email found*.

## Screenshots

| Lead request form | Sample email |
|---|---|
| ![Form](images/lead-request-form.png) | ![Email](images/sample-cold-email.png) |

Emails sent in one run:

![Sent emails](images/sent-emails-inbox.png)

## Setup

1. In n8n, go to **Workflows → Import from File** and select `Lead Generation & Cold Outreach.json`.
2. Connect your own credentials: Anthropic, Brave Search, Firecrawl, Google Sheets and Gmail.
3. Point both Google Sheets nodes at your own sheet. Its header row should be:
   `company_name, contact_name, role, email, phone, website, location, industry, service_pitched, fit_reason, source, email_status`
4. Activate the workflow and open the form URL.

## Tech stack

n8n · Claude (Anthropic) · Brave Search · Firecrawl · Google Sheets · Gmail
