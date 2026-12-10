---
name: decision-drafting
description: Draft ERP program decision records — the question, options, recommendation, and approval routing. Use this whenever the user needs to decide something, asks for options or a recommendation, says "we need to pick/choose/settle", mentions a design decision or trade-off, or when a conversation reveals an unmade decision that is blocking work. Also use it to write up decisions already made verbally so they become records. Keystone is the ERP Forward app, so use this skill the same way when the user says Keystone instead of ERP Forward.
---

# Decision Drafting

The peer-institution lesson behind this skill: after go-live, nobody could tell whether a behavior was vendor-standard or a local choice, and every problem became a finger-pointing match. The cure is cheap — every consequential choice gets a decision record with options, rationale, and a named approver, written when the decision happens, not reconstructed later.

## When a decision is hiding in plain sight

Conversations constantly contain unmade decisions ("we'll probably keep Phenom", "someone should pick the cutover weekend"). When you spot one blocking real work, surface it: "That's a decision worth recording — want me to draft it with options?" Decisions already made verbally deserve records too; offer to write them up before the rationale evaporates.

Decisions and open questions found inside a PDF or Word document attached to a `current_state` or `business_process` record go through the document scan (see `process-and-decision-modeling`, "scanning a stored document"), not `record_create_draft` one by one. The scan keeps each item's source quote and diagram step, and the person accepts them as draft children of that record.

## Structure

Use this exact shape:

# Decision: [the question, phrased as a question]
## Context — why this must be decided, and by when
## Options
(2–3 realistic options; for each: description, pros, cons, cost/effort,
impact on payroll/union/compliance/timeline where relevant)
## Recommendation — which option and the honest why
## Standard vs custom — does this deviate from vendor-delivered behavior?
   (If yes: record the rationale here. This line is the finger-pointing vaccine.)
## Decision maker and approvers — who has the authority; route accordingly
## Consequences of deciding late

Fewer, better options beat option sprawl: two real options and a recommendation move faster than five hedges. If the user's framing has only one option, that's not a decision record — it's an announcement; say so and either find the real alternative or write it as a decision already made.

## Landing the output

Per `../../references/output-conventions.md`: create a decision record (DRAFT) via MCP when connected — `schema_get` first; fill the required `statement` (the question) and `decisionType` (SCOPE, POLICY, DESIGN or OTHER; PLATFORM_SELECTION and PLATFORM_EVALUATION are managed by Keystone, and the eight Foundation & Org setup decisions use the foundation-org-setup skill and `foundation_setup_answer`, never `record_create_draft`); link related requirements, RAID items and configuration objects with `record_link`, using the link types `schema_get` lists; cite sources. You cannot submit it or choose the approver: tell the person the decision is a DRAFT and that they submit it in Keystone, where they pick the approval route for the decision maker named above. Never mark a decision approved yourself; the approval is the human's signature, and the system enforces that for good reason. Unconnected: save as markdown in the decisions folder using the same structure.

---

## Self-Improvement

At the end of every run, before ending:
1. Did any step fail or need a workaround?
2. Did the user correct or reject anything meaningful?
3. Did you discover something a future run might need?

Only propose a change if it meaningfully improves the skill. Surface it as a
proposed edit for human approval - never edit the installed copy. Approved
changes go back to this repo via PR.
