# DTC Review Pipeline & Community Spotlight Engine

Implements the governance workflow for surfacing and resolving Issues and Pull Requests in weekly Domain Technical Council meetings across `Universal-Commerce-Protocol/ucp`.

## Project Board Architecture (`DTC Review Pipeline`)

The pipeline manages a single public organization-level GitHub Project v2 board (**`DTC Review Pipeline`**) with 5 views, 6 `Status` columns, and 2 custom fields (`Track` and `Priority Score`).

### Views

| View                           | Layout           | Filter                            | Sort / Column Limit                                  |
| :----------------------------- | :--------------- | :-------------------------------- | :--------------------------------------------------- |
| **`Shopping TC`**              | Board (`Status`) | `label:area:shopping,area:common` | Created (newest first); `Next DTC Agenda` limit: `7` |
| **`Payments TC`**              | Board (`Status`) | `label:area:payments`             | Created (newest first); `Next DTC Agenda` limit: `7` |
| **`Food TC`**                  | Board (`Status`) | `label:area:food`                 | Created (newest first); `Next DTC Agenda` limit: `7` |
| **`Lodging TC`**               | Board (`Status`) | `label:area:lodging`              | Created (newest first); `Next DTC Agenda` limit: `7` |
| **`Community Spotlight Pool`** | Table            | `track:"Community Spotlight"`     | `Priority Score` (descending)                        |

### `Status` Columns

| Column                      | Color  | Purpose                                                                                           |
| :-------------------------- | :----- | :------------------------------------------------------------------------------------------------ |
| **`Triage / Unscheduled`**  | Gray   | Default intake state for open items carrying an `area:*` label or release milestone.              |
| **`Next DTC Agenda`**       | Orange | Queued for discussion at the upcoming meeting.                                                    |
| **`Approved`**              | Green  | Approved in the meeting; circle-back comment posted once `meeting-minutes` merges.                |
| **`Follow-up / Revisions`** | Purple | Direction approved with revisions or follow-up requested.                                         |
| **`Redirected / Declined`** | Red    | Redirected to a Domain Working Group / self-hosted extension or declined.                         |
| **`Closed / Merged`**       | Gray   | Automatically set by GitHub Projects' built-in _Item closed_ and _Pull request merged_ workflows. |

### Built-in Workflows & Permissions

- **Built-in Project Workflows:**
  - _Auto-add to project_: `is:issue,pr is:open label:area:common,area:food,area:lodging,area:payments,area:shopping`
  - _Item added to project_: sets `Status = Triage / Unscheduled`
  - _Item closed_ & _Pull request merged_: sets `Status = Closed / Merged`
  - _Auto-archive items_: enabled
- **Team Access:** Organization base role `Read`; `@devops-maintainers` granted `Admin`; Domain Technical Council teams (`@shopping-tech-council`, `@payments-tech-council`, `@food-tech-council`, `@lodging-tech-council`) granted `Write`.
- **Scheduled Sync (`.github/workflows/dtc-pipeline.yml`):**
  - Authenticates as `ucp-automation[bot]` via `actions/create-github-app-token` using organization secrets `APP_ID` and `APP_PRIVATE_KEY` (requiring `organization_projects: write`, `issues: write`, `pull_requests: write`, `members: read`, `contents: read`, and `metadata: read` on `ucp`).
  - Every 15 minutes:
    - `sync-items --apply` adds any open Issue or Pull Request in `ucp` carrying any `area:*` label or assigned to any release milestone (`milestone:*`) that is not yet on or archived in the Project board, setting `Status = Triage / Unscheduled` and `Track = General Track` (backfilling existing open items and covering milestone intake, which GitHub's built-in _Auto-add to project_ workflow does not support).
    - `sync-agenda-assignees --apply` resolves the Technical Council member who moved each card into `Next DTC Agenda` via `ProjectV2ItemStatusChangedEvent` timeline history, assigns them to the Issue or Pull Request, and stamps `Track = General Track` on any open item whose `Track` is unset.
  - Daily at 06:00 UTC: `scan-spotlight --apply` refreshes Community Spotlight eligibility and promotes eligible external items (unless already milestoned or moved past `Triage / Unscheduled`) to `Track = Community Spotlight` with their `Priority Score`, without applying repository labels on `ucp`.

## Community Spotlight Selection

1. **Gate 1 (External Affiliation):** Excludes members of UCP governance and maintainer teams (`@*-tech-council`, `@governance-council`, `@maintainers`, organization members), companies listed in `MAINTAINERS.md`, matching corporate email domains, and bot accounts.
2. **Gate 2 (Governance Scope):** Bundles linked Proposal Issues and Pull Requests; matches Pull Requests carrying `gov:needs-tc-review`, plus standalone proposal issues carrying `area:<domain>` and a proposal prefix or label.
3. **Gate 3 (Baseline Readiness & Hygiene):** Requires non-draft Pull Requests without merge conflicts, passing contributor license agreement (`cla/google`) and validation checks, or structured proposal issue bodies (`>= 400` characters with template headers), and excludes `status:blocked`, `status:stale`, and `wontfix`.
4. **100-Point Priority Formula (Milestone-Blind):**

$$\text{Priority Score (0–100)} = \text{Readiness (0–40)} + \text{Capped Traction (0–30)} + \text{Wait-Time Boost (0–30)} - \text{Cooldown (0 or 30)}$$

## Usage

```bash
# Run unit tests
uv run python -m unittest discover -s org-tools/dtc-pipeline/tests -v

# Run Community Spotlight scan (read-only preview, or --apply to sync Project v2)
uv run python org-tools/dtc-pipeline/scripts/dtc_pipeline.py scan-spotlight --org Universal-Commerce-Protocol --repo ucp

# Provision or clone a GitHub Project v2 board
uv run python org-tools/dtc-pipeline/scripts/dtc_pipeline.py provision-project \
  --owner Universal-Commerce-Protocol --title "DTC Review Pipeline" --public \
  --admin-teams devops-maintainers --writer-teams shopping-tech-council

# Restore canonical 5-view filters and visible fields
uv run python org-tools/dtc-pipeline/scripts/dtc_pipeline.py configure-views --project-id PVT_...

# Sync Next DTC Agenda assignees and General Track field
uv run python org-tools/dtc-pipeline/scripts/dtc_pipeline.py sync-agenda-assignees --project-id PVT_... --apply

# Auto-add open area-labeled and milestoned Issues and Pull Requests onto the Project board
uv run python org-tools/dtc-pipeline/scripts/dtc_pipeline.py sync-items --org Universal-Commerce-Protocol --repo ucp --project-id PVT_... --apply
```
