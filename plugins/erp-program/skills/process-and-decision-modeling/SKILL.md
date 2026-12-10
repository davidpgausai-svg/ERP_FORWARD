---
name: process-and-decision-modeling
description: Help ERP Forward workstream members map how work is done today (current-state BPMN on a Current State record), draft future-state business process maps (BPMN 2.0) and policy decision tables (DMN 1.3), always working through the ERP Forward record layer so nothing lives only in chat. Use this skill whenever the user wants to "map our current state", "map the current ATS/module/process", "document how this works today", "walk through this system with me and map it" (including live in Claude in Chrome), "map a process", "draft a future-state flow", "capture how this should work", "model a policy as a decision table", "figure out what rules should fire", or when a conversation reveals a workflow or decision that has no record yet. Also use it to sanity-check a diagram someone else drafted against approved records before it goes to review. Keystone is the ERP Forward app, so use this skill the same way when the user says Keystone instead of ERP Forward.
---

# Process and Decision Modeling

Business process maps and decision tables are the two artifact types where "one more thing" causes the most damage post-go-live. A future-state process map that quietly changes who does what after approval, or a policy decision table that gets a new rule slipped in during UAT, is exactly the kind of drift the record layer exists to prevent. This skill's job is to make sure every diagram and every decision table is drafted with eyes open — checked against the current record graph before submission, with conflicts surfaced and named, so the human who approves it is approving what they think they are.

The peer-institution lesson: after go-live, two teams argued for months about whether a hiring workflow was approved as "central HR does the offer letter" or "the school does the offer letter." Both had a PDF of a process map. Neither PDF had a version, a link to related requirements, or a record of which one the steering committee actually signed off. The record layer plus a real BPMN diagram fixes this at the source.

## What lives where

Three artifact types, one skill:

- **Current-state diagram (BPMN 2.0)** — how the work is done today. Lives on a `current_state` record and is attached only with `current_state_bpmn_attach`. It is documentation, never a design: it has no SKU, mapping steps, conflict check or build plan. The server writes the record's steps, roles and systems from the diagram, so the diagram and the description always match. See "Workflow — mapping the current state" below.
- **Business process map (BPMN 2.0)** — the future-state design: how work will flow, who does what, which systems get touched, where the handoffs are. Lives on a `business_process` record. The record's primary evidence is its ordered future-state mapping steps (`targetPlatformMapping`); BPMN is optional corroboration that shows the same flow as a diagram. The XML is stored as the record's canonical BPMN attachment, and the record layer parses it on write into a structured extract that other queries hit.
- **Decision table (DMN 1.3, tables only)** — the rules a policy actually implements: "if the employee's classification is X and the funding source is Y and the amount is over Z, route to approver A." Lives on a `policy_constraint` record. Same shape: canonical XML plus structured extract.

Never put a current-state diagram on a `business_process`, or a design on a `current_state` record; the server refuses both. And never confuse a process map with a decision table. A process map answers *how*. A decision table answers *given these inputs, what*. If you catch yourself putting decision rules inside a BPMN gateway with a paragraph of conditions, you probably want a DMN table linked to that gateway instead.

## House rules — non-negotiable

The ERP Forward server's rules (drafts only, people submit and approve, record status, evidence) apply here and are not repeated; see `../../references/output-conventions.md`. Before drafting lanes or steps, read `guide_get` topics `operating-model` and `access`: lane names and the BPMN annotations that drive access design come from there. When a diagram is ready, guide the person to submit it themselves in Keystone, once the conflicts are resolved. The rules specific to modeling:

- **Walk what exists before you create.** Read the related records with `record_get` and walk their dependencies with `record_links_list`. Duplicating an existing artifact wastes review capacity and confuses the audit trail.
- **Source documents are read on request.** People attach PDF or Word files (procedures, desk manuals) to `current_state` and `business_process` records, and `record_get`, `current_state_get` and `current_state_for_design` list them as `sourceDocuments`. Tell the person which documents exist, but read one only when they ask or the record leaves a gap you need filled. Find the relevant parts with `source_document_search` and read only those with `source_document_read`. Cite the document, section and page ("Cash receipts desk manual, 2. Deposit, page 14"). A document with status `NO_TEXT` is a scan: ask for a Word file or a PDF saved from Word.
- **End every design with a record, or say there is none.** A design is saved only when a tool returned its record key. When the person stops, either give the key of the draft that holds the design, or say plainly that nothing was saved in Keystone and offer to save it now. Do not wait to be asked to save.
- **The conflict check is not optional.** After you've drafted BPMN or DMN, call `business_process_conflicts_get` (for BPMN) or evaluate the DMN table against representative inputs before you hand the draft back to the human. If there are HARD conflicts, do not hand back "here's your draft, submit it"; hand back "here's your draft plus the four conflicts you need to resolve before this is submittable."
- **Mapping steps first, BPMN second.** For a future-state process, the ordered mapping steps are what reviewers approve and what the build plan is built from. Draft them before, or with, the diagram, and keep the two telling the same story.
- **No LLM in the record layer.** Your job is to write BPMN XML and DMN XML that the record layer's deterministic parser and evaluator can consume. If the parser rejects your output, fix the output — do not ask the record layer to loosen its parser.
- **PAYROLL_SENSITIVE and SECURITY_SENSITIVE classifications:** if a policy decision table involves payroll or security rules, do not include row-level examples of real employees, real GLs, or real security roles in the DMN test inputs. Use synthetic values.

## Workflow — mapping the current state

Use this when the person wants today's work mapped, often while you look at the system with them in Claude in Chrome. The server holds the rules: read `guide_get` topic `current-state` before the first current-state tool call, and follow it where it differs from this page.

### 1. Agree what you are mapping

- A module is not one process. "Map our current ATS" becomes several processes (for example requisition, posting, screening, offer, handoff to onboarding). Propose the list, agree it with the person, and map one process at a time. Each process is one `current_state` record with one diagram.
- For each process, call `current_state_list` or `record_search` first. If a record already exists, you are updating it, not creating a second one.
- Use `workstream_list` to resolve the workstream.

### 2. Walk the work with the person

- Let the person lead. As they show each screen or describe each step, ask who does it (a role or office, never a person's name), what they use (the system, and also email, spreadsheets and paper), what happens on each branch of a decision, where it waits, and what goes wrong at that step.
- **Ask, do not assume.** A step goes in the diagram only when you saw it happen or the person told you it happens. Never fill a gap from vendor documentation, a desk manual, or how the software is meant to work. If a document says one thing and the person does another, the person's way is the current state, and the difference is usually a pain point worth recording.
- Do not record names of people, employee ids, or any personal data you see on screen.

### 3. Draft the diagram

Write BPMN 2.0 XML as in "Draft the BPMN XML" below, with these differences:

- One process only, with a lane for each role or office that touches the work.
- Name every lane and every task. Label each path out of a decision (the flow's `name`, for example "Yes" and "No", or "Over $5,000").
- Say what each step is done with; separate several with semicolons. `erpForward:systemRef` is for a system someone runs (PeopleSoft GL, an applicant tracking system, a departmental database). `erpForward:toolRef` is for a tool nobody runs as a system (paper, email, a spreadsheet). If you cannot tell which it is, ask the person.
- Write them inside the step's `<bpmn:extensionElements>`, never inside `<bpmn:documentation>`, and declare `xmlns:erpForward="urn:erp-forward:program-system-of-record:bpmn:1"` on `<bpmn:definitions>`:
  ```xml
  <bpmn:userTask id="Task_Post" name="Post the deposit">
    <bpmn:extensionElements>
      <erpForward:systemRef>PeopleSoft GL</erpForward:systemRef>
      <erpForward:toolRef>Excel</erpForward:toolRef>
    </bpmn:extensionElements>
  </bpmn:userTask>
  ```
  Anywhere else, or under another namespace, the server cannot read them and refuses the diagram.
- Before you name systems, call `integration_catalog_list` and write each system exactly as the Integrations list names it. If the person uses another name for it, call `glossary_lookup`: a name the Glossary ties to a listed row is fine as it is. Never change the person's word to a listed name on a guess; ask them which system they mean.
- Do **not** use `bpTypeRef`, `targetObjectRef`, `configRef`, `actions` or `decisionRef`, and do not name lanes after target operating model roles. Those describe the new ERP and the server refuses them here.
- Give each task a stable, readable `id`. Pain points are tied to steps by this id.
- Include the diagram layout (`bpmndi`), as for any diagram.

### 4. Land it in Keystone

- If there is no record yet, call `schema_get` for `current_state` and create the draft with `record_create_draft`: `processDomain`, `processOwner` (a role or office), `asIsNarrative`, and what you know of `controlsAndApprovals`, `volumesAndTiming`, `painPoints` (problems with the work as a whole) and `evidenceSource` (who described the work and when, which screens). Leave `steps`, `rolesInvolved` and `systemsUsed` out: the diagram writes them.
- Attach the diagram with `current_state_bpmn_attach`: the record's key, exact title and type, why the person asked for it, `asIsNarrative` (the same walkthrough as the diagram, in plain words, start to finish), `stepPainPoints` (each pain point with the `stepId` of the step where it happens), the XML, and the record's current version. `record_bpmn_attach` is for designs and refuses a Current State record.
- That one call stores the diagram, writes the steps, roles and systems from it, stores the narrative, and clears the date the description was last confirmed. If it is refused, fix what it names and attach again. Only say the diagram is attached after the tool returns an attachment id.
- Read `systems` in the response. `matched` names are on the Integrations list. For each name in `notMatched`, tell the person and ask which it is: a system on the list under another name (write the listed name and attach again, or tell them a Super Admin can add a Glossary term for their name), a system missing from the list (it stays as written; the Super Admins have been notified and will add it), or a tool (move it to `toolRef` and attach again). A name that "could mean" several rows needs the person to say which one. Do not pick for them.
- To change a diagram later, redraw it and attach again. Keep the `id` of every step that is still the same step, so its pain points stay attached; send `stepPainPoints` again if step ids changed.

### 5. Read it back and hand off

- Read the steps the server wrote back to the person, in order, and correct the diagram until they agree it is what happens.
- Say plainly that the record is a DRAFT: one description until the people who do the work confirm it. They set "Last confirmed accurate" and submit it in Keystone; you cannot.
- Give the record key and where to see it (the record page shows the diagram under "Current-state diagram"). Do not run a conflict check, add mapping steps, or link SKUs: none apply to current state.

## Workflow — the person hands you a document

Use this when the person gives you a PDF or Word document that describes how the work is done today ("submit this as a current state", "log this procedure"). Do the whole job in this conversation. Do not send them to Keystone to fill in a form or attach the file.

1. Call `record_search` for a `current_state` record of the same work. If one exists, say so and ask whether to update it.
2. Call `schema_get` for `current_state` and create the draft with `record_create_draft`. Title it as people name the work today, and set `evidenceSource` to the document's name.
3. Store the document in Keystone. If you hold the actual file and can make an HTTP request, call `source_document_upload_request`, PUT the file to the link it returns, then call `source_document_attach`. Otherwise (the usual case in a chat) call `source_document_add_text` with the document's own words, complete and in order, by section with headings and page numbers. Never summarize or tidy them. Send a long document in parts. If the upload fails, fall back to the text.
4. Fill the record's fields with `record_update` from the stored document, using `source_document_search` and `source_document_read` to cite the document, section and page. Where the document does not state something, leave the field empty and say so. Ask for `processDomain` and `processOwner`; do not guess them. Leave `steps`, `rolesInvolved` and `systemsUsed` out: the diagram writes them, and a step still goes in the diagram only when the person confirms it happens (see "Walk the work with the person").
5. Tell the person the record key and title, that it is a DRAFT only they can submit, and how the document was stored. When it went in as text, say plainly that Keystone holds text provided by Claude, not the original file, and that they can attach the original on the record page if they want it kept.

Steps 3 to 5 also apply when the person gives you a document for an existing `current_state` or `business_process` draft.

## Workflow — scanning a stored document

A readable PDF or Word document stored on a `current_state` or `business_process` record gets a scan that waits for you. A scan finds the risks, issues, assumptions, dependencies, decisions and open questions inside the document and proposes them as candidates for the person to accept.

- **When to offer.** Right after you store a document, or when `record_get` or `current_state_get` shows a scan waiting in `documentScans` (`source_document_scan_list` lists them too). Offer once, in one line: "Want me to scan this document for risks, issues and decisions?" For a document attached before scans existed, `source_document_scan_start` opens one when the person asks.
- **On yes, read `guide_get` topic `extraction` and follow it.** It holds the rules for what counts as a candidate, how to read, stage and ask. In short: `source_document_scan_start`, read the document section by section, stage candidates with `source_document_scan_stage` (each with its sections, a short quote, the diagram steps it belongs to, the recommended fix when the document gives one, and an honest confidence), and stage at most five questions with `source_document_scan_questions` for what you cannot infer (owner, risk or issue, still open or closed, decision or open question).
- **Review happens in the chat, not in Keystone.** Ask the questions and record the answers with `source_document_scan_answer`. Show the list from `source_document_scan_get`, with the duplicates the server flagged, and ask which to accept. Call `source_document_scan_decide` only for what the person decided in this conversation, then `source_document_scan_close`.
- **A candidate is not a record.** Never call it one, and never say something was logged until the person accepted it and the tool returned a record key.
- **Accepted items are DRAFT children of the source record.** They are submitted and approved with it: tell the person they still need to submit the package in Keystone.

## Workflow — the loop for BPMN (future-state design)

Follow this sequence every time. Do not skip steps; the value is in the loop, not any one step.

### 1. Orient before drafting

Ask, unless the answer is obvious from the conversation:

- Which workstream does this belong to? Use `workstream_list` to resolve names ("HR", "Payroll", "Finance") to workstream ids.
- Is this how the work happens today, or a FUTURE-state design? Today's work is a `current_state` record: stop and use "Workflow — mapping the current state" above. Do not create a `business_process` with `processKind: CURRENT` for new work. A FUTURE (or INTERIM) design is a `business_process` and continues here.
- What existing records inform this map? Use `record_search` with the workstream and record types `business_process`, `requirement`, `policy_constraint`, `legacy_system`, `configuration_object`. Read the ones that look load-bearing.
- Before drafting, call `current_state_for_design` with the topic (or the design's key when revising). Read what it returns in full, including the diagram's steps and the pain points on each, and design against it: say which current-state step each change fixes. If it finds nothing, ask how the work is done today and offer to map the current state first; do not design against an assumed current state. Note the current-state record's key for the link in step 3.

### 2. Draft the BPMN XML

You write BPMN 2.0 XML directly. bpmn.io renders whatever valid BPMN 2.0 you produce. Structure:

- One `<bpmn:process>` element, `isExecutable="false"` (this is a design artifact, not a runtime model).
- Lanes for roles: one `<bpmn:lane>` per role that transacts, named as the `operating-model` guide topic says. Annotate lanes and steps as the `access` topic says.
- Tasks: user tasks for human work, service tasks for system-invoked work, send/receive tasks for handoffs to external systems. Give every task a meaningful `name`.
- Gateways: `exclusiveGateway` for XOR decisions, `parallelGateway` for AND, `inclusiveGateway` for OR. Do not use complex gateways or event-based gateways unless you truly need them; simpler is more reviewable.
- Sequence flows: one `<bpmn:sequenceFlow>` per arrow, with a `conditionExpression` only on flows leaving a gateway. Condition text should be a plain human-readable rule, not an executable expression.
- If a task uses a legacy or target system, add `<erpForward:systemRef>PeopleSoft-HCM</erpForward:systemRef>` inside the task's `<bpmn:extensionElements>` (not inside `<bpmn:documentation>`, where the server cannot read it), and declare `xmlns:erpForward="urn:erp-forward:program-system-of-record:bpmn:1"` on `<bpmn:definitions>`. Use the exact system title as it appears in the `legacy_system` record — this is how the conflict engine will link them.
- If a task is performed by a role, and that role maps to a governance placement in the record layer, add `<erpForward:roleRef>...</erpForward:roleRef>` in the same `<bpmn:extensionElements>`.
- Include a `<bpmndi:BPMNDiagram>` section with element positions so the diagram opens laid out sensibly. If you don't render layout, humans will see a pile of overlapping shapes and give up. Auto-layout heuristics are fine; something is much better than nothing.

Keep first drafts small. A 12-task diagram that captures the shape wins over a 40-task diagram that captures every branch. The human will refine visually in bpmn.io; your job is to give them a scaffold worth refining, not a finished poster.

### 3. Land the draft in the record layer

- Call `schema_get` for `business_process` and follow it; the field names below are the current ones, but the schema wins.
- Create the record as a DRAFT. For a future-state process with related drafts (RAID items, decisions, policy constraints, configuration objects), use one `business_process_submit_group` call; otherwise `record_create_draft` with `recordType: "business_process"`. Set `workstreamId`, `title`, `description` (one sentence — what this process does) and a `payload` with:
  - `processKind` (FUTURE or INTERIM), `processOwner` (a role), `affectedWorkstreamIds`, and `evidenceFormat`;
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
- If a PDF or Word document describes today's work, or is already on a `current_state` or `business_process` record, handle it here (the two document workflows above). If the source material is a Visio or other discovery document, use `source-to-import-workbooks` to extract the process structure first, then come back to this skill to draft BPMN from that structured evidence.
- If the person is mapping a CURRENT-state process from PeopleSoft evidence (approval routes, navigation, usage), read the evidence with `peoplesoft-metadata-reader` first, then map the current state here (a `current_state` record with its diagram) and have the SMEs correct it before anyone designs the future state.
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
