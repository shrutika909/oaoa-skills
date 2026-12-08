---
name: daily-task-creator
description: Keep an existing AutoHarvester batch creating and repairing benchmark tasks. Use for queue capacity, task sourcing, too-easy calibration, or exact-revision validation and review status.
---

# Daily Task Creator

Use the existing AutoHarvester service and its Farmer board. Read
`references/operator-profile.md` when installed for the operator's board defaults,
launcher, and routing. Otherwise use the active project config and the installed
Farmer documentation. Scope all actions to the board and work the operator authorized.

## Keep the batch moving

1. Check the service and take one `farmer --board BOARD status --json` snapshot.
   Verify the track, task format, and configured destination before writing
   anything. For Oncall Agents on Avocado (OAOA) work, confirm the configured
   destination supports Labs attribution. Report a destination that strips Labs
   tags as a blocker. Inspect a named card with
   `farmer --board BOARD inspect CARD --json`
   if its owner, blocker, or current revision is unclear.
2. Aim for 30–40 concurrent tasks when requested and admitted by native capacity.
   Keep available slots busy within the configured worker, disk, and model limits.
   Follow the board's actionable `next` recommendation for bounded retries or
   `--top-up` of the saved target. Use `create N --objective "GOAL"` for a new
   requested quota. Keep the same queue and durable owners between invocations.
3. Source new work from recent permitted repository changes, documented reliability
   failures with an approved synthetic fixture, or an existing vetted backlog.
   Record the source revision and the distinct behavior to evaluate. Deduplicate
   against existing cards and publications before adding work. Use peer tasks
   to learn design patterns and build original tests and fixtures.
4. Continue eligible creation, native publication, and repair while other tasks
   run validation or await review. Before publishing a new OAOA task, confirm
   `[metadata].tags` in `task.toml` contains both exact tags `aai-labs` and
   `aai-labs-oncall-agents-on-avocado`. Keep the canonical project tag first
   among `aai-labs-<project>` attribution tags and preserve unrelated tags.
   Use Farmer `drive` for local cards and
   `revive` for eligible drafts. Use `revive TASK --repair "OUTCOME" --objective
   "GOAL"` for an explicit hardening request on a named draft without a live
   owner. Let an existing owner finish its current revision and keep its task.
5. At seven hours on a *repicked* repair, inspect the latest progress, jobs, and
   blocker. By eight hours without useful progress, log the evidence and advance
   the next actionable task. Let Farmer apply its native retry or cooldown when
   eligible. Keep the card on the board and leave live jobs with their owners.

## Harden measured failures

Read [the hardening playbook](references/hardening.md) for a too-easy result, an
unfair grader, or a request to compare Codex and Muse. Judge calibration against
the current track's official gates. Apply one coherent change per round and
recheck the exact revision before spending another round.

## Report and hand off

For a newly published OAOA task, use
`codimango task show TASK --defer-heal --json` to verify both tags and the
project tag's position on the exact imported commit before counting it toward
the tagged quota or treating it as ready for separately authorized submission.

Report the current batch's queued, building, repairing, pushed, green, submitted,
and in-review state from the board and platform. List review task names and URLs
when requested. Count unique tasks, keep pushes and review submissions distinct,
and qualify validation by commit and generation. Include admitted capacity and
the actionable blocker if the batch has a shortfall. Use an authorized Slack
channel for a material blocker when the operator has requested it. AutoHarvester
continues through its existing service and handles later work and retries.
