# Epitech Week — AI Workflow Automation

An Epitech Week project exploring how AI and workflow automation can support market research into Italy's training and education sector.

The goal is to automatically collect and structure the training programs offered by **7,000+ accredited institutions in Italy**, reducing the manual work needed to discover providers, browse their websites, and compare their courses.

Built with **n8n**, the project combines data collection from the INAPP directory, AI-assisted website discovery, and course extraction into a searchable dataset.

**[View the deployed application](https://epitech-n8n-next.vercel.app/)**

## How it works

1. **Collect institutions:** retrieve accredited training providers from the [INAPP directory](https://www.inapp.gov.it/accreditamento/ricerca-ente/) by region.
2. **Enrich their profiles:** extract provider details, accreditation information, and potential website domains.
3. **Discover and extract programs:** use an AI agent with web search to find official websites and course pages, retrieve their content, and turn it into structured course records.
4. **Serve the results:** store institutions and courses in n8n data tables and expose them through webhook API endpoints.

Course records include Italian and English titles, provider information, duration, pricing, delivery mode, and source URLs when available. The 7,000+ figure describes the intended research scope, rather than a guarantee that every institution or course has been processed.

## Repository contents

This repository contains **n8n workflow exports in JSON format**. The deployed application's frontend source and the collected dataset are not included.

| File | Purpose |
| --- | --- |
| [extract_companies.json](extract_companies.json) | Collect institution listings from INAPP and upsert them into the `company` table. |
| [extract_company_details.json](extract_company_details.json) | Enrich institution records with INAPP IDs, accreditations, and domain hints. |
| [Extract program.json](Extract%20program.json) | Discover course pages with AI and SerpKite, extract programs, and upsert them into the `courses` table. |
| [GET companies.json](GET%20companies.json) | List and filter institutions. |
| [GET companies__inapp_id.json](GET%20companies__inapp_id.json) | Retrieve an institution by its INAPP ID. |
| [GET companies__inapp_ai_courses.json](GET%20companies__inapp_ai_courses.json) | List courses for an institution. |
| [GET courses.json](GET%20courses.json) | List and filter courses. |
| [GET _courses__id.json](GET%20_courses__id.json) | Retrieve a course by its data table row ID. |

## Quick start

### 1. Import the workflows

Use an n8n instance with Data Tables and the AI nodes used by these exports. Install the **SerpKite community nodes** (`n8n-nodes-serpkite`) if they are not already available.

Download or clone this repository. For each JSON file, create a workflow in n8n and choose **Import from File** from the workflow menu. See the [n8n import guide](https://docs.n8n.io/workflows/export-import/) for details.

### 2. Configure storage and credentials

Create two [n8n data tables](https://docs.n8n.io/data/data-tables/) in the same project as the workflows, using the column names and types defined in the exports:

| Table | Columns |
| --- | --- |
| `company` | **String:** `detail_url`, `region_id`, `region`, `name`, `address`, `postal_code`, `province`, `phone`, `email`, `status`, `inapp_id`, `accreditations`, `extracted_domain`, `guessed_website`, `courses_status`. **Number:** `lat`, `lng`. **Boolean:** `is_corporate_eligible`. |
| `courses` | **String:** `inapp_id`, `organization_name`, `master_code`, `title_it`, `title_en`, `price_note`, `delivery_mode`, `course_url`. **Number:** `duration_hours`, `price_eur`. **Boolean:** `has_elearning`, `is_renewal`. |

Reselect your own tables in **every Data Table node**, including the status and error branches: the exported table IDs belong to the original instance. Check the column mappings after selecting each table. n8n manages built-in row IDs and timestamps.

In `Extract program`, connect your own **OpenRouter** and **SerpKite** credentials to the corresponding nodes. Select available models in both OpenRouter Chat Model nodes and review the exported model setting before running.

### 3. Run the collection workflows

Execute these workflows manually, in order:

1. `extract_companies`
2. `extract_company_details`
3. `Extract program`

Start with a small input limit to check the results and API usage. The program extraction export selects up to **100 institutions per execution**, in batches of **5**, where `courses_status` is empty. Run it again to process additional pending institutions. Records marked with an error status need review and their `courses_status` cleared before retrying.

### 4. Enable the API workflows

Publish or activate the five `GET` workflows and use the **Production URL** shown in each Webhook node. For manual testing, use its Test URL while the workflow is listening.

| Method | Webhook path | Purpose |
| --- | --- | --- |
| GET | `/companies` | List institutions; supports `q`, `region`, `province`, and `is_corporate_eligible`. |
| GET | `/companies/:inapp_id` | Get one institution. |
| GET | `/companies/:inapp_id/courses` | List an institution's courses. |
| GET | `/courses` | List courses; supports `q`, `master_code`, `has_elearning`, `is_renewal`, and `inapp_id`. |
| GET | `/courses/:id` | Get one course by row ID. |

List endpoints accept `page` and `limit` parameters, defaulting to page `1` and `20` results, with a maximum limit of `100`.

For example, replace the host below with your own n8n webhook host:

```bash
curl 'https://YOUR-N8N-HOST/webhook/companies?region=Lombardia&page=1&limit=20'
curl 'https://YOUR-N8N-HOST/webhook/courses?has_elearning=true&limit=10'
```

## Project scope

This is an Epitech Week prototype for market research. Coverage depends on accessible source pages and the information providers publish. AI-extracted records should be checked against their source URLs before being used for research conclusions; search, scraping, and model calls may incur costs through your configured services.
