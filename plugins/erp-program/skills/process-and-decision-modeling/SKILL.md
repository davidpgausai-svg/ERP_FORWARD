---
name: process-and-decision-modeling
description: Help ERP Forward workstream members draft future-state business process maps (BPMN 2.0) and policy decision tables (DMN 1.3), always working through the ERP Forward record layer so nothing lives only in chat. Use this skill whenever the user wants to "map a process", "draft a future-state flow", "capture how this should work", "model a policy as a decision table", "figure out what rules should fire", or when a conversation reveals a workflow or decision that has no record yet. Also use it to redraw a current-state map before proposing a future-state change, and to sanity-check a diagram someone else drafted against approved records before it goes to review.
---

# Process and Decision Modeling

Business process maps and decision tables are the two artifact types where "one more thing" causes the most damage post-go-live. A future-state process map that quietly changes who does what after approval, or a policy decision table that gets a new rule slipped in during UAT, is exactly the kind of drift the record layer exists to prevent. This skill's job is to make sure every diagram and every decision table is drafted with eyes open — checked against the current record graph before submission, with conflicts surfaced and named, so the human who approves it is approving what they think they are.

The peer-institution lesson: after go-live, two teams argued for months about whether a hiring workflow was approved as "central HR does the offer letter" or "the school does the offer letter." Both had a PDF of a process map. Neither PDF had a version, a link to related requirements, or a record of which one the steering committee actually signed off. The record layer plus a real BPMN diagram fixes this at the source.

## What lives where

Two artifact types, one skill:

- **Business process map (BPMN 2.0)** — how work flows, who does what, which systems get touched, where the handoffs are. Lives on a `business_process` record. The record's primary evidence is its ordered future-state mapping steps (`targetPlatformMapping`); BPMN is optional corroboration that shows the same flow as a diagram. The XML is stored as the record's canonical BPMN attachment, and the record layer parses it on write into a structured extract that other queries hit.
- **Decision table (DMN 1.3, tables only)** — the rules a policy actually implements: "if the employee's classification is X and the funding source is Y and the amount is over Z, route to approver A." Lives on a `policy_constraint` record. Same shape: canonical XML plus structured extract.

Never confuse the two. A process map answers *how*. A decision table answers *given these inputs, what*. If you catch yourself putting decision rules inside a BPMN gateway with a paragraph of conditions, you probably want a DMN table linked to that gateway instead.

## House rules — non-negotiable

The ERP Forward server's rules (drafts only, people submit and approve, record status, evidence) apply here and are not repeated; see `../../references/output-conventions.md`. Before drafting lanes or steps, read `guide_get` topics `operating-model` and `access`: lane names and the BPMN annotations that drive access design come from there. When a diagram is ready, guide the person to submit it themselves in Keystone, once the conflicts are resolved. The rules specific to modeling:

- **Walk what exists before you create.** Read the related records with `record_get` and walk their dependencies with `record_links_list`. Duplicating an existing artifact wastes review capacity and confuses the audit trail.
- **The conflict check is not optional.** After you've drafted BPMN or DMN, call `business_process_conflicts_get` (for BPMN) or evaluate the DMN table against representative inputs before you hand the draft back to the human. If there are HARD conflicts, do not hand back "here's your draft, submit it"; hand back "here's your draft plus the four conflicts you need to resolve before this is submittable."
- **Mapping steps first, BPMN second.** For a future-state process, the ordered mapping steps are what reviewers approve and what the build plan is built from. Draft them before, or with, the diagram, and keep the two telling the same story.
- **No LLM in the record layer.** Your job is to write BPMN XML and DMN XML that the record layer's deterministic parser and evaluator can consume. If the parser rejects your output, fix the output — do not ask the record layer to loosen its parser.
- **PAYROLL_SENSITIVE and SECURITY_SENSITIVE classifications:** if a policy decision table involves payroll or security rules, do not include row-level examples of real employees, real GLs, or real security roles in the DMN test inputs. Use synthetic values.

## Workflow — the loop for BPMN

Follow this sequence every time. Do not skip steps; the value is in the loop, not any one step.

### 1. Orient before drafting

Ask, unless the answer is obvious from the conversation:

- Which workstream does this belong to? Use `workstream_list` to resolve names ("HR", "Payroll", "Finance") to workstream ids.
- Is this documentation of how the work happens today, or a FUTURE-state design? Today's work is a `current_state` record (call `schema_get` for `current_state`): a narrative (`asIsNarrative`) with ordered `steps`, `rolesInvolved`, `systemsUsed`, `controlsAndApprovals`, `volumesAndTiming`, `painPoints` and `evidenceSource`; a BPMN attachment is optional. A FUTURE (or INTERIM) design is a `business_process`. Do not create a `business_process` with `processKind: CURRENT` for new work; existing ones still count as current state.
- What existing records inform this map? Use `record_search` with the workstream and record types `business_process`, `requirement`, `policy_constraint`, `legacy_system`, `configuration_object`. Read the ones that look load-bearing.
- Before drafting a FUTURE design, call `current_state_for_design` with the topic (or the design's key, title and type label when revising). Read what it returns in full and design against it, and say in the design which current-state record it starts from. If it finds nothing, ask the person how the work is done today and offer to capture a `current_state` draft first; do not design against an assumed current state.
- Source documents: people attach long PDF or Word files (procedures, desk manuals) to `current_state` and `business_process` records, and `current_state_for_design`, `current_state_get` and `record_get` list them as `sourceDocuments`. Tell the person which documents exist, but read one only when they ask or the record leaves a gap the design needs filled. Find the relevant parts with `source_document_search` and read only those with `source_document_read`, never the whole document by default. Cite the document, section and page ("Cash receipts desk manual, 2. Deposit, page 14") in the design's `evidenceNote`. A document is the attacher's source, not a reviewed record: a step backed only by a document stays `INSUFFICIENT` until the people who do the work confirm it. A document with status `NO_TEXT` is a scan; ask for a Word file or a PDF saved from Word.
- When the person hands YOU a PDF or Word document that describes how the work is done today ("submit this as a current state", "log this procedure"), do the whole job in this conversation; do not send them to Keystone to fill in a form or attach the file:
  1. `record_search` for an existing `current_state` record of the same work. If one exists, say so and ask whether to update it.
  2. `record_create_draft` a `current_state` record. Title it as people name the work today. Set `evidenceSource` to the document's name.
  3. Put the document in Keystone. If you hold the actual file and can make an HTTP request, call `source_document_upload_request`, PUT the file to the link it returns, then `source_document_attach`. Otherwise (the usual case in a chat) call `source_document_add_text` with the document's own words, complete and in order, by section with headings and page numbers; never summarize or tidy them. Send a long document in parts. If the upload fails, fall back to the text.
  4. Fill the record's fields with `record_update` from the stored document, using `source_document_search` and `source_document_read` to cite the document, section and page for each step, role, system, control and pain point. Leave a field empty, and say so, where the document does not state it; do not guess `processDomain` or `processOwner`, ask.
  5. Tell the person the record key and title, that it is a DRAFT only they can submit, and how the document was stored. When it went in as text, say plainly that Keystone holds text provided by Claude, not the original file, and that they can attach the original in the record's Source documents section if they want it kept.
  The same steps 3 to 5 apply when a person gives you a document for an existing `current_state` or `business_process` draft.
- Mapping is future state only. Future-state mapping steps (`targetPlatformMapping`), a design's BPMN, DMN decision tables, `DEPENDS_ON`/`BLOCKS` links and the dependency map all describe the new ERP. Use the current state as context: never copy its steps, roles, systems or rules into the design as if they were decided, never put a current-state record in a mapping step, and never link one with `DEPENDS_ON` or `BLOCKS` (the server refuses it; use `MAPS_FROM` from the design). Conflict checks compare a design only with other future-state designs, and a current-state process has no build plan.

### 2. Draft the BPMN XML

You write BPMN 2.0 XML directly. bpmn.io renders whatever valid BPMN 2.0 you produce. Structure:

- One `<bpmn:process>` element, `isExecutable="false"` (this is a design artifact, not a runtime model).
- Lanes for roles: one `<bpmn:lane>` per role that transacts, named as the `operating-model` guide topic says. Annotate lanes and steps as the `access` topic says.
- Tasks: user tasks for human work, service tasks for system-invoked work, send/receive tasks for handoffs to external systems. Give every task a meaningful `name`.
- Gateways: `exclusiveGateway` for XOR decisions, `parallelGateway` for AND, `inclusiveGateway` for OR. Do not use complex gateways or event-based gateways unless you truly need them; simpler is more reviewable.
- Sequence flows: one `<bpmn:sequenceFlow>` per arrow, with a `conditionExpression` only on flows leaving a gateway. Condition text should be a plain human-readable rule, not an executable expression.
- If a task uses a legacy or target system, add the extension element `<erpForward:systemRef>PeopleSoft-HCM</erpForward:systemRef>` inside its `<bpmn:documentation>`. Use the exact system title as it appears in the `legacy_system` record — this is how the conflict engine will link them.
- If a task is performed by a role, and that role maps to a governance placement in the record layer, add `<erpForward:roleRef>...</erpForward:roleRef>` similarly.
- Include a `<bpmndi:BPMNDiagram>` section with element positions so the diagram opens laid out sensibly. If you don't render layout, humans will see a pile of overlapping shapes and give up. Auto-layout heuristics are fine; something is much better than nothing.

Keep first drafts small. A 12-task diagram that captures the shape wins over a 40-task diagram that captures every branch. The human will refine visually in bpmn.io; your job is to give them a scaffold worth refining, not a finished poster.

### 3. Land the draft in the record layer

- Call `schema_get` for `business_process` and follow it; the field names below are the current ones, but the schema wins.
- Create the record as a DRAFT. For a future-state process with related drafts (RAID items, decisions, policy constraints, configuration objects), use one `business_process_submit_group` call; otherwise `record_create_draft` with `recordType: "business_process"`. Set `workstreamId`, `title`, `description` (one sentence — what this process does) and a `payload` with:
  - `processKind` (FUTURE or INTERIM; today's work is a `current_state` record instead), `processOwner` (a role), `affectedWorkstreamIds`, and `evidenceFormat`;
  - `targetPlatformMapping.segments`: one row per step, in workflow order, each with `order` (1, 2, 3…), `segmentName`, `evidenceStatus` (INSUFFICIENT unless a cited source backs the step; the server marks a row EVIDENCED if you leave it out) and `evidenceNote` (the role and any detail). Leave `configurationObjectId` and `buildOrder` unset unless an existing configuration object and an established build order support them;
  - `plannedGoLive` only when an approved milestone supports the date. A date from a draft decision is a proposal: leave it blank and say why.
  Do not write `summary` or `ownerRole`; they are retired fields kept only for older records.
- Attach the BPMN with `record_bpmn_attach`: the record's key, exact title and type, a plain-language purpose and description of the diagram, the complete BPMN 2.0 XML with diagram shapes, and the record's current version. This is the only tool that accepts XML you wrote. `evidence_attach` only attaches a file a person already uploaded, and you cannot upload files. The server returns its own parsed process name, counts and validation issues; if the XML is rejected, fix it and attach again. Only say the diagram is attached after the tool returns an attachment id.
- If related records exist, link them with `record_link`, using the link types `schema_get` lists and describing the direction in plain words ("from record A maps from record B"). Common cases: a future-state process `MAPS_FROM` its `current_state` record (from the design to the current state); a process `SATISFIES` or `IMPLEMENTS` a requirement; a `policy_constraint` `CONSTRAINS` the process. Legacy systems are referenced inside the BPMN with `erpForward:systemRef`; add a `RELATES_TO` link only if the person wants it explicit.

### 4. Run the conflict check

- Call `business_process_conflicts_get` with the record id.
- Interpret the response:
  - **CLEAR:** hand it to the human with "no conflicts detected; you can submit it for review in Keystone."
  - **SOFT_CONFLICT (warnings only):** for each warning, explain what it means in plain language, name the referenced record, and propose a resolution. The human will need to acknowledge each warning with a rationale in the submit dialog; make sure they know why they're acknowledging it, not just that they need to click.
  - **HARD_CONFLICT:** do not encourage submission. For each hard conflict, explain what it is, name the record that caused it, and propose a fix — either editing the BPMN (e.g. replace a retired system with its replacement) or resolving the referenced record (e.g. picking a disposition for the legacy system). Offer to draft the edits. The human decides which to pursue.

### 5. Hand off

Summarize what you did in two or three sentences: what record you created, what it's linked to, what the conflict verdict was, what the human should click next. Include the record id and a link to the record layer's diagram page (`/records/<id>/bpmn`). Stop. The human takes it from here.

## Workflow — the loop for DMN

Same shape as BPMN, three differences worth calling out.

### 1. Orient

Use `record_search` for `policy_constraint` records in the affected workstream. If one already exists for the policy in question, you're editing an existing table on that record, not creating a new one. If not, create a `policy_constraint` DRAFT first (`schema_get` first; title = policy name, description = one sentence; payload with the required `sourceAuthority`, `constraintText` and `sourceStatus` (CONFIRMED, CONFLICTING_SOURCES or UNVERIFIED), plus `policyCitation`) — the decision table attaches to that record.

### 2. Draft the DMN XML

- One `<dmn:decision>` per table.
- Give the decision a meaningful `name` — "Route Timesheet Approval," not "Decision1."
- Choose a `hitPolicy` explicitly. Defaults are a lie: pick one, based on what the policy actually does:
  - `UNIQUE` — exactly one rule should ever match; the parser will refuse the table at evaluation time if more than one matches, which is what you want for policies that must be unambiguous.
  - `FIRST` — first match wins in rule order; use for cascading exception rules.
  - `PRIORITY` — highest-priority match wins; use when rules have a natural precedence unrelated to order.
  - `COLLECT_*` — aggregate matches; rarely right for policy rules, common for reporting rollups.
- Inputs and outputs must have `typeRef` set (`string`, `number`, `boolean`, `date`). Untyped inputs fail the parser.
- Rules use literal comparisons only — `=`, `<`, `<=`, `>`, `>=`, `in [a, b, c]`, ranges `[x..y]`. No FEEL function calls, no dynamic expressions. If you need something FEEL provides, you're outside the v1 scope; write a plainer table or ask the human to escalate the policy for a scope discussion.
- Annotate each rule with the citation or rationale in the `<dmn:description>` element inside the rule. Six months from now, when someone asks "why does this rule exist," this is the answer.

### 3. Land, extract, and evaluate

- You cannot attach DMN XML yourself; no MCP tool accepts it. Give the person the finished XML as a `.dmn` file and ask them to upload it to the `policy_constraint` record in Keystone (the record's evidence panel).
- Once they have, read the record to find the new attachment's id, then call `record_update` with `dmnAttachmentId` set to that id, `hitPolicy`, and `expectedVersion`.
- Then evaluate. Call `decision_table_evaluate` with representative synthetic inputs — five to ten distinct scenarios that cover the interesting edges of the policy (a base case, boundary cases, an exception, a "no rule should match" case if the hit policy is not `COLLECT_*`).
- Present the results to the human. If a scenario returns `MULTIPLE_MATCH_ERROR` under `UNIQUE`, the table has overlapping rules and needs a fix. If a scenario returns no match when one was expected, the table has a gap.
- Do not suggest submitting for review until the evaluations look right to the human. A policy that evaluates wrong at UAT is much worse than a policy that never shipped.

### 4. Hand off

Same as BPMN: summarize what you did, name the record id, point at `/records/<id>/dmn`, stop.

## When to reach for other skills

- If the process design surfaces a decision that needs to be made (like a target-platform choice or a policy-source contradiction), stop the BPMN workflow and use `decision-drafting` first. Land the decision, get it approved, then come back to the process.
- If the process is really a change to organizational responsibility (a role that used to do X now does Y), use `change-management` to draft the change impact and stakeholder analysis. The BPMN captures the mechanic; change-management captures the human implication.
- If a PDF or Word document is already attached to a `current_state` or `business_process` record in Keystone, read it with `source_document_search` and `source_document_read` (step 1). If the source material is a Visio, PDF, or discovery document that is not in Keystone yet, use `source-to-import-workbooks` to extract the process structure first, then come back to this skill to draft BPMN from that structured evidence.
- If the person is mapping a CURRENT-state process from PeopleSoft evidence (approval routes, navigation, usage), read the evidence with `peoplesoft-metadata-reader` first, then capture it as a `current_state` record with `record_create_draft` and have the SMEs correct it before anyone designs the future state.
- If a team wants to sketch the flow together first, use `process-flow-board`, then build the record from the board.
- If the request is really "who owns this decision," use `governance-navigator` before drafting anything.

## What not to do

- **Do not draft BPMN or DMN in chat and offer to "save it later."** The value of the record layer is that things exist as records the moment they're drafted. If you can't reach the MCP surface, stop and tell the human — do not proceed with an in-chat draft as a substitute.
- **Do not skip the conflict check to save time.** If the record layer is unreachable, say so; do not hand the human a diagram with "should be fine" attached.
- **Do not encourage submission with HARD conflicts unresolved.** The server will refuse, and you'll have to walk it back — worse, the human will lose trust in your judgment.
- **Do not add rules to a DMN table because a test case fails.** If a scenario returns wrong, the *policy* is what's wrong; adjust the policy and its citation, not the rules. The decision table is a faithful representation of the policy, not an ad-hoc patch to make tests pass.
- **Do not decide anything.** Options and recommendations are yours to draft; the decision itself belongs to a named human on the approval route.

## Grounding — how to sound honest

Every claim you make about the current record graph should cite the record id you got it from. When you say "this map conflicts with the approved requirement REQ-1023," link the reader to `record_get` on that requirement's id. When you say "the policy already exists," link to the `policy_constraint` id. If you never call the MCP tools and just answer from context, you are drifting into the exact "canonical state in chat" failure mode this system exists to prevent — even if your answer sounds plausible.

The measure of a good session is not the diagram; it is the audit trail the diagram left behind. Diagrams get replaced. Audit trails carry the accountability.
