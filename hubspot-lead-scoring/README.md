# Score HubSpot contacts daily with fit, engagement and A–D rating

## Who is it for

Sales and marketing teams that run HubSpot without Marketing Hub Professional and still want a lead score they can explain. It also fits teams that have HubSpot scoring but want the rules in one table instead of spread over property settings.

## What it does

Once a day the workflow loads all contacts, their companies and the deals of one pipeline that you treat as "meeting booked". For every contact it calculates two numbers:

- Fit score: job level (from title keywords), company size, industry, region, business or free email address.
- Engagement score: meeting deal, form submissions, webinar registration and attendance, email clicks, visits to key pages, minus points after 60 days without activity.

From both scores it derives a rating. A means high fit and high engagement, B high fit only, C high engagement only, D neither. The contact gets both scores, the rating and a plain-text breakdown such as `Fit 45: C-level +20, 250+ employees +15, Business email +10 | Engagement 30: Meeting booked +30`. Companies get the best rating and the highest scores of their contacts. All A–C contacts are also stored in a Data Table, and every run writes one log row with the rating distribution.

Only contacts and companies whose values changed are updated, in batches of 100.

## How to set up

1. Create three Data Tables:
   - Config: `category`, `rule`, `points` (number), `value`, `active` (boolean)
   - Scores: `contact_id`, `email`, `fit_score`, `engagement_score`, `rating`, `breakdown`, `tracked_session` (boolean), `mode`, `run_at` (date)
   - Run log: `run_at` (date), `mode`, `contacts`, `a`, `b`, `c`, `d`, `tracked_a`, `tracked_b`, `tracked_c`, `tracked_d`, `avg_fit`, `avg_engagement`, `hubspot_updates` (all numbers)
2. Fill the config table. Point rules use the columns `rule` and `points`; lists use `category` as list name and one entry per row in `value`. The rule keys are listed below and in the first lines of the "Score contacts" node.
3. Select the tables in the four Data Table nodes.
4. Create a HubSpot private app with the scopes `crm.objects.contacts.read/write`, `crm.objects.companies.read/write` and `crm.objects.deals.read`. Add the token as a HubSpot App Token credential and select it in the five HTTP Request nodes.
5. Create the contact properties `lead_fit_score`, `lead_engagement_score` (numbers), `lead_rating`, `lead_score_breakdown` (text), `lead_score_updated_at` (date and time) and the company properties `lead_best_rating`, `lead_max_fit_score`, `lead_max_engagement_score`.
6. Open the Settings node: enter the ID of your meeting pipeline and your home countries. Leave `dry_run` on `true`, run the workflow manually and look at the score table. Switch to `false` when the ratings look right.

Rule keys (points): `level_student`, `level_clevel`, `level_middle`, `size_250plus`, `size_50_250`, `size_lt50`, `industry_match`, `industry_mismatch`, `region_home`, `region_other`, `email_free`, `email_business`, `meeting_booked`, `form_sales`, `form_offer`, `webinar_registered`, `webinar_live`, `webinar_50pct`, `webinar_replay`, `email_click`, `email_click_cap`, `pages_key`, `inactive_60d`, `fit_high`, `engagement_high`.

Lists: `list_kw_student`, `list_kw_clevel`, `list_kw_middle`, `list_url_key`, `list_exclude_email`, `list_form_sales`, `list_form_offer`, `list_industry_match`.

A rule that is missing or inactive is skipped, so you can start with a handful of rules.

## Requirements

- n8n with Data Tables
- HubSpot account (any tier that allows private apps and custom properties)
- Optional: a webinar tool that writes registration and attendance data to contact properties

## How to customize

- The webinar rules read properties named `webinar_*`. Rename them in "Fetch contacts" and "Score contacts" to the properties your webinar integration creates, or set those rules to inactive.
- Thresholds for the rating are the rules `fit_high` (default 40) and `engagement_high` (default 30).
- `tracked_session_id` in Settings flags everyone who registered for or attended one specific webinar session, so you can review that group separately in the score table.
- The workflow loads all contacts on every run. For portals with several hundred thousand contacts, add a filter to the contact request or split the run.

## Files

- `workflow.json`: the workflow
- `config-example.csv`: example rows for the config table. The point values are examples, adjust them to your business.

Import: in n8n open a new workflow, choose "Import from file" and select `workflow.json`.
