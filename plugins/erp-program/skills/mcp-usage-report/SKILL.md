---
name: mcp-usage-report
description: Report how Claude uses the ERP Forward tools across the program, from the server's MCP tool call log — which tools are called, which fail and how, where input is rejected, where Claude asks for tools that do not exist, where it retries after a failure, and which tools nobody uses. For the Program Director and Super Admins only. Use this whenever one of them asks for an MCP usage report, a harness report, "how are the tools performing", "which tools are failing", "what should we fix in the MCP server or the skills", "which tools can we retire", "is Claude struggling with anything", or wants evidence before changing a tool, a skill or the server guide. Requires the ERP Forward connector. Keystone is the ERP Forward app, so use this skill the same way when the user says Keystone instead of ERP Forward.
---

# MCP usage report

The ERP Forward server keeps one row for every tool call Claude makes: the tool, how the call ended, and how long it took. It keeps no arguments and no results. This skill turns those counts into a short report so the people steering the program's Claude setup change tools and skills from evidence, not from a hunch.

You report what the counts show. A person decides what to change.

## Before you start

Call `mcp_usage_report_get` (default: the last 30 days; pass `days` for another period, up to 365). The tool exists only for the Program Director and Super Admins. If it is not in your tool list, say so plainly and stop: the report is theirs to ask for, and there is no other route to this data.

Read the tool's `note` every time. It defines each outcome and is the server's own wording; if it and this skill disagree, the server wins.

## Is there enough to report?

Check two things first and say the answer in the headline:

- `loggedSince` against `period.from`. If logging began inside the period, the period is shorter than it looks, and `unusedTools` means nothing yet.
- `totals.calls` and `totals.people`. A few dozen calls from two or three people is an anecdote. Say "too early to conclude" and show the numbers anyway.

Never stretch thin data into a finding.

## The report

Use this shape:

# ERP Forward tools: usage report, [from] to [to]
## Headline
(one or two sentences: calls, people, failure rate, and whether there is enough data to act on)
## What is failing
(the tools with the most ERROR calls, with the status from `errorStatuses`: 403 is a refusal working as designed, 404 is a wrong reference, 422 is input the tool could not accept, "not stated" is a refusal or an unexpected failure)
## Where Claude is guessing
(REJECTED: input that did not fit a tool's schema, so the description or schema is unclear. UNKNOWN_TOOL: a tool that does not exist was asked for, so a skill or guide names one wrongly)
## Where Claude retries
(`repeatsAfterFailure`: the same tool called again within five minutes of failing. `failedAgain` is the number that matters: a retry that works is normal, one that fails again is a loop)
## Unused tools
(only when logging began before the period; these are candidates to retire or to explain better, not proof they are unneeded)
## Trend
(`byWeek`, in one or two sentences, or a small table)
## Suggested next steps
(at most five, each naming the tool, what the counts show, and where the fix would live: the tool's description or schema, a skill, or the server guide)
## What this cannot tell you
(see below)

Lead with the conclusion. Give numbers, not adjectives: "record_update was rejected 41 times in 212 calls", not "record_update struggles".

## Rules that matter

- **Counts are not causes.** The server sees which tool was called, not which skill was loaded or what the person asked. Label every explanation as a hypothesis and say what would confirm it.
- **A 403 is usually the system working.** Approvals and other human-only actions refuse by design. Report the count; do not call it a defect.
- **This is about tools and skills, not people.** The report names no one, and you never try to work out who made a call or compare people.
- **Do not change anything.** Skills change through a pull request to the erp-forward repo, and the server through its own. If the person wants a finding tracked, offer `raid-capture` for an issue or `decision-drafting` for a choice between options.
- **Keep it in the chat unless asked.** Produce a file or a record only when the person asks for one; then follow `../../references/output-conventions.md`.

## Done when

The person has the report, every number in it comes from the tool's response, every explanation is marked as a hypothesis, and the last section says what the data cannot show.

---

## Self-Improvement

At the end of every run, before ending:
1. Did any step fail or need a workaround?
2. Did the user correct or reject anything meaningful?
3. Did you discover something a future run might need?

Only propose a change if it meaningfully improves the skill. Surface it as a
proposed edit for human approval - never edit the installed copy. Approved
changes go back to this repo via PR.
