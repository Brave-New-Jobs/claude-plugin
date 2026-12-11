# BNJ employer tool surface

The 27 tools exposed by the Brave New Jobs employer connector, grouped by what
they are for. Every tool acts for the one company (or recruitment agency) the
connection is signed in to; none takes a company as input. Read-only tools are safe to call freely.
`publish_job` with `confirmed: true` is the one irreversible step.

## Identity

| Tool | What it does | Changes anything? |
|---|---|---|
| `whoami` | The signed-in employer and the company this connection acts for. Call first. | No |
| `get_connector_info` | What the connector can and cannot do, and what stays in the dashboard. | No |

## Jobs

| Tool | What it does | Changes anything? |
|---|---|---|
| `list_jobs` | The company's jobs, newest first; filter by status or search text. | No |
| `get_job` | One job in full, with pipeline stages and screening questions. | No |
| `create_job` | A new job, always as a draft. Owner only. | Yes (draft, not public) |
| `update_job` | Change the fields passed. Live at once if the job is published. | Yes |
| `publish_job` | Without `confirmed`: returns the public content to show. With `confirmed: true`: publishes. | Yes, irreversible |

## Applications

| Tool | What it does | Changes anything? |
|---|---|---|
| `list_applications` | Applications to the company's jobs, newest first; filter by job or status. | No |
| `get_application` | One application in full: answers and assessment. | No |
| `get_candidate_assessment` | Per-dimension and per-skill scores from the job's criteria. | No |
| `add_application` | Add a new person to a job by name and email. Owner, manager or HR. Confirm the details first. | Yes |

## Importing candidates

| Tool | What it does | Changes anything? |
|---|---|---|
| `get_import_draft` | Summary of a spreadsheet attached for import: columns, up to 5 example rows, totals, skip reasons by row number. Never the whole file. | No |
| `run_import` | Import the attached spreadsheet as applications, all at once. Without `confirmed: true` it only returns the totals. Needs the lawful-basis yes. Owner, manager or HR. | Yes |

## Company profile (owner only)

| Tool | What it does | Changes anything? |
|---|---|---|
| `get_company_profile` | The public profile candidates see on every posting. | No |
| `update_company_profile` | Change the text fields passed; images untouched. | Yes, public |
| `set_company_image` | Replace the logo, cover image or favicon from a direct `https://` image link. | Yes, public |

## Odoo

| Tool | What it does | Changes anything? |
|---|---|---|
| `get_odoo_sync_status` | Whether Odoo is connected, last sync, what is not in Odoo yet. | No |
| `push_job_to_odoo` | Create one BNJ job in Odoo if missing. | Yes, in Odoo |
| `push_application_to_odoo` | Create one BNJ application in Odoo if missing; job must be there first. | Yes, in Odoo |
| `import_jobs_from_odoo` | Bring missing Odoo jobs into BNJ as drafts. Has a preview. | Yes (drafts) |
| `import_applications_from_odoo` | Bring missing Odoo applications and candidates into BNJ. Has a preview. | Yes |

## Clients (recruitment agency accounts only)

Employer accounts are refused these. In an agency, the Owner, Manager and
Account Manager use them (an Account Manager sees only their assigned clients);
a Recruiter cannot. Every change needs `confirmed: true` after the user agrees.

| Tool | What it does | Changes anything? |
|---|---|---|
| `list_clients` | The agency's clients; search by name, include inactive or archived. | No |
| `get_client` | One client in full: details, guarantee, email language, contacts, account managers. | No |
| `create_client` | A new client, optionally with contacts. An Account Manager's client is assigned to them. | Yes |
| `update_client` | Change the client details passed; shows before → after first. | Yes |
| `set_client_status` | Archive a client (no new jobs for it) or restore it. | Yes |
| `manage_client_contact` | Add, change or remove a person at a client. | Yes |

There is no tool that moves an application through the pipeline, rejects a
candidate, leaves notes or feedback, manages colleagues, or touches billing. If
you are looking for one, it does not exist and its absence is deliberate: those
are done in the BNJ dashboard.
