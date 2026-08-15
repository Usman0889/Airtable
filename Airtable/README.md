# Day 6 — Airtable Fundamentals & Airtable + n8n Integration

## Module 1: Airtable Fundamentals

Airtable core concepts, quick reference:

| Term | Meaning |
|---|---|
| **Base** | The overall database/project — here, **MATalogics AI Operations Base** |
| **Table** | A single dataset, like a database table (Clients, Projects, etc.) |
| **Record** | One row/item in a table |
| **Field** | A column/property on a record |
| **View** | A different way of displaying the same records (Grid, Kanban, Calendar, Gallery, Form) |
| **Interface** | A custom dashboard/UI built on top of your base |
| **Automation** | A trigger + actions running inside Airtable itself |

**Setup:** create a free Airtable account, then create a new base named **MATalogics AI Operations Base**.

## Module 2: Database Design

Five tables make up the base. CSV templates for each are included in `csv_templates/` — in Airtable, use **Add table → Import data → CSV file** and pick the matching file to create the table with the right fields and a few sample rows in one step.

| Table | Fields | Template |
|---|---|---|
| **Clients** | Client ID, Name, Company, Email, Status | `csv_templates/clients.csv` |
| **Projects** | Project Name, Assigned To, Deadline, Status | `csv_templates/projects.csv` |
| **Leads** | Lead Name, Source, Contact Number, Interested Service | `csv_templates/leads.csv` |
| **AI Agents** | Agent Name, Type, Deployment Status, Last Updated | `csv_templates/ai_agents.csv` |
| **Interns** | Intern Name, Department, Task Count, Performance Score | `csv_templates/interns.csv` |

After import, tighten up field types for real use:
- `Status` fields (Clients, Projects) → **Single select**
- `Deployment Status` (AI Agents) → **Single select** (Live / Testing / Offline)
- `Deadline`, `Last Updated` → **Date**
- `Task Count`, `Performance Score` → **Number**
- `Assigned To` (Projects) → link to **Interns** table (Link to another record) instead of plain text, once both tables exist — this is what makes workflow 5 reliable in a live base.

## Module 3: Airtable + n8n Integration (CRUD)

Connect Airtable to n8n once via **Credentials → Airtable Personal Access Token** (scopes: `data.records:read`, `data.records:write`, `schema.bases:read`). The four core operations, all available on the n8n **Airtable** node:

| Operation | n8n Airtable node setting |
|---|---|
| Create Record | `operation: create` |
| Update Record | `operation: update` (needs the record's `id`) |
| Delete Record | `operation: delete` (needs the record's `id`) |
| Search Record | `operation: search` with a `filterByFormula` |

`n8n_workflows/workflow2_client_onboarding.json` and `workflow5_internship_tracker.json` demonstrate Create/Update/Search in context; use the same node with `operation: delete` if you need to practice deletion.

## Module 4: Automation Workflows

Five ready-to-import n8n workflows in `n8n_workflows/`:

| File | Flow |
|---|---|
| `workflow1_lead_management.json` | New Lead in Airtable → n8n → Slack notification in `#new-leads` |
| `workflow2_client_onboarding.json` | New Client record → generate Client ID → write it back to Airtable → notify `#new-clients` |
| `workflow3_project_tracking.json` | Project `Status` changes → email notification to the team |
| `workflow4_ai_agent_monitoring.json` | AI Agent `Deployment Status` changes → notify `#ops-alerts` |
| `workflow5_internship_tracker.json` | Project marked `Completed` → look up the assigned intern → increment their Task Count and bump Performance Score → write back to Interns table |

### Import steps (each workflow)
1. n8n → **Workflows → Import from File** → select the JSON.
2. Attach your Airtable credential to every Airtable node, and your Slack/Gmail credential to the notification nodes.
3. Replace `AIRTABLE_BASE_ID` with your base ID (found in the Airtable API docs for your base, or the base URL).
4. Confirm each `table` reference matches your actual table name.
5. Activate the workflow.

### Design notes
- All Airtable triggers use **polling** (`Airtable Trigger` node, checks every minute) — Airtable doesn't offer native webhooks on the free tier, so polling is the standard n8n pattern.
- Workflow 5's performance-score bump (+2 per completed task, capped at 100) is a placeholder rule — swap in your own scoring logic in the `Calculate New Score` Code node if your program uses a different formula.
- Workflow 2 generates a simple timestamp-based Client ID as a placeholder; for production, replace with a lookup of the last-used ID + 1, or an Airtable autonumber field.

## Module 5: Practical Assignment — Build an AI Agency Database

Everything above combines into the required systems:

- **Client Management System** → Clients table + Workflow 2
- **Lead Management System** → Leads table + Workflow 1
- **Project Tracker** → Projects table + Workflow 3
- **Internship Tracker** → Interns table + Workflow 5
- **AI Agent Tracker** → AI Agents table + Workflow 4

## Deliverables checklist
- [ ] Airtable base: **MATalogics AI Operations Base** with all 5 tables populated
- [ ] Screenshot of each table (Grid view)
- [ ] Screenshot of at least one alternate view (Kanban, Calendar, or Form)
- [ ] All 5 n8n workflows imported, credentialed, and activated
- [ ] Screenshot of a successful run for each workflow (execution log in n8n)
- [ ] Screenshot of the resulting Slack/email notifications
