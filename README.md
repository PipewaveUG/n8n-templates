# n8n workflow templates by Pipewave

Workflows we use in client projects around HubSpot, cleaned up so you can import them into your own n8n instance. Each folder has the workflow as JSON and a short setup guide.

| Template | What it does |
| --- | --- |
| [Send HubSpot deal stages to Google Ads as offline conversions](hubspot-google-ads-offline-conversions/) | Polls HubSpot for deals in a qualified or won stage and uploads them to Google Ads through the Data Manager API, deduplicated with a Data Table. |
| [Deliver a lead magnet with double opt-in via Outlook and HubSpot](lead-magnet-double-opt-in/) | Two webhooks: one takes the form request and sends a confirmation email, the other delivers the download after the click and creates the HubSpot contact. |
| [Score HubSpot contacts daily with fit, engagement and A–D rating](hubspot-lead-scoring/) | Fit score, engagement score and an A to D rating for every contact, with rules kept in a Data Table. Works without Marketing Hub Professional. |

## How to use

1. Open the folder of a template and read its README.
2. In n8n, create a new workflow and choose "Import from file" with the `workflow.json`.
3. Add your own credentials and Data Tables as described. The files contain no credentials, IDs or customer data, only placeholders such as `YOUR_GOOGLE_ADS_CUSTOMER_ID`.

All templates need n8n with Data Tables. They were built on a self-hosted instance.

## Background

- Lead scoring without Marketing Hub Professional, explained: [pipewave.de/en/blog/lead-scoring-fit-engagement](https://pipewave.de/en/blog/lead-scoring-fit-engagement)
- What n8n costs to run: [pipewave.de/n8n/kosten](https://pipewave.de/n8n/kosten) (German)

## About

[Pipewave](https://pipewave.de) is a technical consultancy from Hamburg, Germany. We set up HubSpot, connect it with ERP, shop and Outlook, and build and host n8n workflows and AI agents for small and mid-sized companies. If you want one of these workflows adapted to your setup: [pipewave.de/kontakt](https://pipewave.de/kontakt).

## License

MIT, see [LICENSE](LICENSE). Use at your own risk and test with `dry_run` or a test account first.
