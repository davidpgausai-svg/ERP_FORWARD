# erp-forward — Cowork Plugin

ERP FORWARD program skills. Install by adding this repo as a plugin marketplace in Claude (Cowork / Claude Code), then installing the `erp-program` plugin. Enterprise admins can deploy it workspace-wide.

## Skills

Program operations:
- `start-here` — orientation: what these skills do, which one to reach for, and how to ask
- `status-reporting` — workstream/program status and steering packets
- `raid-capture` — risks, assumptions, issues, dependencies as records
- `decision-drafting` — decision records with options, rationale, standard-vs-custom flag
- `change-management` — change impacts, stakeholder analysis, communications, readiness, Change Network, and training curriculum
- `governance-navigator` — chain of command, escalation paths, and who owns/decides what across the program's committees, workstreams, and pillar leads
- `source-to-import-workbooks` — turn DOCX/PDF/Visio discovery documents into stage-ready Import Review workbooks plus a review pack of extraction evidence
- `process-and-decision-modeling` — map how work is done today as a current-state BPMN diagram on a Current State record, and draft future-state BPMN 2.0 process maps and DMN 1.3 policy decision tables against the record layer, with conflict checks before submission
- `process-flow-board` — set up a shared drag-and-drop swimlane board where a workstream team sketches a future-state process (parallel paths, decisions, merges), then build the business process package from it once the flow is locked
- `erp-module-build-guide` — produce a stage-by-stage ERP module build guide (Word docx, optionally with an editable Visio swimlane diagram) that tells someone in front of a blank tenant exactly which tasks to run and in what order
- `guided-configuration` — configure an approved business process live in a development ERP tenant (Claude in Chrome), in Guide, Assist or Build mode as the organization's Admin → Agent build mode allows, then file what was built as build verifications
- `foundation-org-setup` — run the Foundation & Org Design setup interview: the eight decisions (companies, tree shape, cost center owner, worktags and more) every organization answers before designing supervisory orgs and cost centers, drafted one at a time for the Program Director to sign in Keystone; after Gate A, helps map each institution's department, position and line-of-sight files to Keystone's landing shapes, then review and name each institution's proposed supervisory organization tree
- `mcp-usage-report` — for the Program Director and Super Admins: how Claude uses the ERP Forward tools across the program (calls, failures, rejected input, retries after a failure, unused tools), from the server's MCP tool call log, as counts with no person named

Conversion discovery (works from PeopleSoft extract-kit output — Packs 0–6 — or, without database access, from PS Query downloads and screenshots of PeopleSoft pages):
- `peoplesoft-metadata-reader` — foundational: inventories, usage ranking, human translation; three entry modes (extract CSVs, PS Query, page screenshots) and a runbook for producing the extracts yourself
- `snapshot-diff` — config drift between dated snapshots
- `customization-analysis` — mods/bolt-ons → recovered requirements → disposition drafts
- `security-access-analysis` — who-can-do-what, role hygiene, SoD candidates, org-design input
- `integration-discovery` — what talks to PeopleSoft; what breaks at cutover
- `report-rationalization` — query/report estate → keep/replace/retire drafts

Shared references (`plugins/erp-program/references/`):
- `extract-library-guide.md` — packs, file naming, decodes and joins, completeness gates
- `output-conventions.md` — where outputs land, standard finding format, honesty rules
- `peoplesoft-reference-sources.md` — Oracle and community documentation, matched to release

Extract kit (`plugins/erp-program/extract-kit/`): the SQL that produces Packs 0–6 — pure `SELECT`, written for Oracle with SQL Server and DB2 variants inline; run order, tool settings and sensitivity rules in its `README.md`. It ships inside the plugin so the `peoplesoft-metadata-reader` skill can walk anyone through running it.

## Agent runner

ERP Forward runs its jobs' agents itself, in its API server, using pinned copies of the skills above (process-and-decision-modeling, decision-drafting, raid-capture and `references/output-conventions.md`). **A change to those files reaches the agents only when ERP Forward re-pins them** with `scripts/sync-agent-playbooks.mjs` at a named commit.

`runner/` is an optional external runner for the same runs: it claims a run over HTTP and is held to the same checks. You do not need it. See `runner/README.md`.

## House rules baked into every skill

Nothing canonical stays in chat; outputs land in the record layer (DRAFT, via MCP, schema-first) or as structured files in the extract library. Claude never submits or approves: a person submits each draft in Keystone and picks the approval route. No identified employee/student/payroll data — the extract library is metadata, config, and telemetry only. Every claim cites its source file and snapshot date. Changes to skills come through pull requests.

The ERP Forward server is the source of truth for its own rules: its server instructions carry the rules every conversation needs, and its `guide_get` tool serves the full rules by module topic. Skills point to those topics instead of repeating them, and add only how to run the work well. When a skill and the server disagree, the server wins (see `plugins/erp-program/references/output-conventions.md`).
