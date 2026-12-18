# erp-forward skills plugin — Claude Code

The `erp-program` plugin's skills are instructions Claude follows across the
whole ERP Forward program, so a change here changes behaviour for everyone who
has the plugin installed.

- The ERP Forward server is the source of truth for its own rules
  (`guide_get`). A skill points to a guide topic instead of restating it, and
  the server wins when they disagree.
- ERP Forward's in-app agents use pinned copies of process-and-decision-modeling,
  decision-drafting, raid-capture and `references/output-conventions.md`. A
  change to those reaches the agents only when the app re-pins them with
  `scripts/sync-agent-playbooks.mjs`; say so in the PR.
- Each change bumps the version in `plugins/erp-program/.claude-plugin/plugin.json`
  and `.claude-plugin/marketplace.json` together, and names it in the commit
  title, as earlier changes have.
- This repo is public. Never put identified employee, student or payroll data,
  tenant URLs or real names in a skill or example.
- Runner tests: `cd runner && npm ci && npm test`.
- Leave the merge to David.
