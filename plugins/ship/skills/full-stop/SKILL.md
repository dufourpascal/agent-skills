---
name: full-stop
description: Use when the user invokes "Full Stop", "$full-stop" (Codex) or "/full-stop" (Claude Code), or explicitly asks to get a change ready to merge.
---

# Full Stop

Take the work from wherever it is now to a reviewed, DEV-validated PR that is ready to merge, then stop and hand the merge to the user. Once the user merges, do whatever post-merge work applies: watch the production deploy, validate in PROD, update the ticket. Assume the user can't be reached: don't ask questions. When something is ambiguous, pick the smallest correct interpretation and note the decision for the report.

Model routing, delegation and git safety follow the global `~/.codex/AGENTS.md`. In T3 Code, link every PR you create or work on. Delegated children return results and never watch PRs.

## Repo setup

Each repo's `AGENTS.md` defines:
- **DEV:** a local app (against cloud dev services or local mocks) or a deployed dev environment, and how to validate there.
- **Production deploy:** what the merge to `main` deploys automatically (production, staging or nothing) and where (Vercel, Convex, Cloud Run), and which rollouts stay manual.
- **PROD test target:** the test project or account used to validate after the merge.
- **Tickets:** whether and how this workflow tracks the change in a ticket or issue tracker.

If it's silent on deploys, assume the default stack when the repo shows it: Vercel and Convex deploys triggered by the merge to `main`. For anything else it doesn't cover, use what the repo shows (README, CI, scripts, plan docs) and note the assumption.

**Skip, don't fail.** At intake, work out which steps apply to this PR. When one doesn't (no ticket tracking, no deploy for this PR), skip it and give the reason in the report.

**Pending human requirements.** A missing credential or access that blocks only part of validation isn't a stop. Validate everything else (for example, against a local mock), list the gap in the PR, the readiness snapshot and the report, and carry on. If the gap leaves the change's own behavior unvalidated, stop and report instead.

## Never merge

Never merge, enable auto-merge, add the PR to a merge queue, ask a bot to merge, or authorize a delegate to do any of these. State this boundary in every delegated task and in the `babysit-pr` handoff. When reusing an existing PR, disable auto-merge and remove any active merge-queue entry before pushing. If that fails, stop and report.

## Workflow

### Until ready to merge

1. **Intake.** Work out the starting point: idea, plan, branch or PR. Create or reuse a feature branch. If the repo tracks tickets, find or create this change's ticket as its `AGENTS.md` describes, and don't adopt one from a fuzzy match. Work out what applies after the merge: a deploy, PROD validation or a tracked ticket.
2. **Plan.** If a plan exists, follow it and don't expand the scope. If not, write one, have Opus 5.5 and Haiku 5.5 each review it independently, and incorporate the valid points.
3. **Implement** with a GPT-6.3-Astra subagent at high reasoning through the Codex provider; a session already running GPT-6.3-Astra implements directly. For large plans, use several with separate file ownership. Commit.
4. **Independent review.**
    - **Before the first review**, list what the change touches and check each item by throwaway repro (commit only the tests the global `AGENTS.md` Tests section keeps): every writer of each changed field or table (search the inserts, updates and deletes), every state of in-flight work (queued, running, settled, cancelled, unmounted mid-save), each changed limit at limit − 1, limit and limit + 1, and results that complete out of order or concurrently. Put the list in the review brief.
    - **Review:** send the same final diff to independent, read-only Opus 5.5 and Haiku 5.5 reviewers. Fix the valid findings, each with its whole class as `AGENTS.md` says, rerun the affected checks, and re-check the fixes under the coverage rule below.
    - **Coverage rule:** every commit after the latest dual review that changes behavior needs a re-check of its delta by one reviewer (the one that raised the finding, if any), or a new dual review if it changes behavior materially. Commits that only fix CI, lint, formatting or types without changing behavior don't.
    - **Cap:** at most two re-check rounds after the first review for the whole PR, including review-comment fixes in steps 6 and 10 and the re-review in step 7. Then list what is left as follow-ups in the PR description (and the ticket, if the repo tracks one) and move on. Once the cap is spent, only a finding that loses data or breaks the change's main path, or a failing check that needs a code fix, gets another fix and re-check; reply to other review comments with a pointer to the follow-ups, and list them in the readiness snapshot. The same budget covers `babysit-pr` in step 6: pass it the number of re-check rounds left and the follow-up list; once none are left, it answers other findings with that pointer and resolves the thread instead of fixing them, and a deferred finding that comes back gets the same answer rather than stopping `babysit-pr`. Fixes for CI failures alone (lint, formatting, types, no behavior change) don't use the budget.
5. **Validate in DEV**, as the repo defines it. Validate programmatically wherever possible: tests, type-check, lint, API calls. Where it's warranted, add an end-to-end check through the UI, delegated to GPT-6.2-Sol. Save the proof to `~/.full-stop/<repo>-<branch>/dev/`: command output, screenshots, recordings.
6. **Open the PR.** Push and open a ready PR to `main` with a summary, the review outcome, the DEV proof in text form, pending human requirements and the ticket link if there is one. Link the PR to the ticket as the repo describes. Then run the `babysit-pr` skill until checks are green and no review threads are unresolved. Nothing reviews the PR on GitHub, so the step 4 review is the AI review.
7. **Cover the final head.** If babysitting changed code, make sure the DEV proof covers the final pushed head: rerun the affected checks and UI checks. Apply the step 4 coverage rule to every commit since the last review, babysit fixes included. Re-checks count against the step 4 cap, but a fix allowed past the cap (data loss, broken main path, a failing check that needs a code fix) still gets its re-check. If a re-check leads to another fix, push it, rerun the affected DEV checks, and repeat this step for the new commit until a re-check is clean or the cap is spent; then run `babysit-pr` again so the checks finish before step 8. If that run pushes behavior-changing commits, repeat this step for them first. A `babysit-pr` fix round and its re-check here count as one round. During step 10, handle it inline instead: don't let `babysit-pr` watch or unwatch, since the merge watch keeps waking this thread. Record which review covers each commit since the latest dual review.
8. **Readiness snapshot.** At the final head, record the head SHA, required checks, draft state, mergeability and conflicts, unresolved review threads, the latest Opus 5.5 and Haiku 5.5 review and the head it covered, and pending human requirements. Save it to `~/.full-stop/<repo>-<branch>/readiness.md`. Call the PR ready to merge only when required checks are green, it isn't a draft, it merges without conflicts, no threads are unresolved and every commit since the latest dual review meets the step 4 coverage rule; every finding is fixed or listed as a follow-up under the step 4 cap. If any of these is unknown, blocked or not met (for example a commit left without a re-check once the cap is spent), say so instead: post the step 9 report without calling the PR ready, skip step 10 and stop (during step 10, update the readiness comment and keep watching instead). Report pending human approvals, credentials and other requirements as they stand. Never bypass them.

### Hand off and wait for the merge

9. **Hand off.** Post a readiness report as a PR comment: PR link and final SHA, decisions made, review findings and pushbacks, how DEV was tested, the proof folder, the readiness snapshot, pending human requirements, the ticket state, and what happens after the merge (or that nothing does, and why). State plainly that the PR is unmerged and waiting for the user. If anything applies after the merge, do step 10, then end your turn with the same report. Otherwise say that nothing watches the PR, clean up as in Stop and report, end your turn with the report and stop.
10. **Watch the PR.** Stop any background command or Monitor, then call `watch_pull_request` with `until: "merged"`. The watch wakes this thread on failed or passed checks, new comments or reviews, conflicts, and once when the PR merges or closes. It is the only wait: don't create a `schedule_task`, timer or poll for the merge. If the call reports the PR as already merged or closed (the user merged during the hand-off), handle that wake right away instead of ending the turn. A watched thread sits in the user's Working list, so call `t3_thread_organize` with `action: "pin"` (no `threadId`, this thread) to keep it at the top of the sidebar while it waits; the pin keeps the watch running. On each wake:
    - **New comments or reviews:** handle them as `babysit-pr` would, with the remaining step 4 budget (zero once the cap is spent) and without its watch, unwatch or stop rules (a comment repeated after a pushback gets answered again and listed in the readiness comment), redo steps 7–8, update the readiness comment and keep watching.
    - **Failed checks or conflicts:** fix them if the fix is small and obvious, then redo steps 7–8. Otherwise post the blocker on the PR and keep watching.
    - **Passed checks:** if the readiness comment says the PR isn't ready, redo step 8 and update it. Then end the turn with a one-line status.
    - **Still open, nothing to do:** end the turn with a one-line status.
    - **T3 stopped watching** (for example after many comment-only updates): call `watch_pull_request` again with `until: "merged"`, so the merge still wakes this thread.
    - **Whenever you keep watching:** end the turn with a short status of what changed. Apart from the T3-stopped case above, don't call `watch_pull_request` or `pin` again; both stay on.
    - **Closed without merging:** call `unwatch_pull_request` and `unpin`, report and stop. Leave any ticket alone.
    - **Merged:** continue with step 11. Stay pinned until the final report.

### After the user merges

11. **Watch the deploy** the merge triggers, as the repo defines it, until it is live or has failed. Record the deployment ID or URL and its status.
12. **Validate in PROD** against the merge commit, in the repo's PROD test target (or staging, reported as staging, if the merge only deploys there), delegating browser work to GPT-6.2-Sol. Save the proof to `~/.full-stop/<repo>-<branch>/prod/`. If a deploy happened but no test target is defined, run a read-only smoke check and say so.
13. **Close out the ticket** as the repo describes, or skip if it doesn't track tickets. Record a `Production validation` section: date, PR links, merge SHA, deployment, each check and its result, and the proof folder path. Invoking this skill counts as the request to close it, but only once PROD validation passes. If PROD was skipped, follow the repo's rule for that case, or leave the ticket open for the user. Verify every write. If a write fails, read the ticket back before retrying and report what's done.
14. **Final report:** what shipped, the merge SHA, the deployment, how PROD was tested, skipped steps and why, pending human requirements and manual rollouts, the proof folder and the ticket with its state. Post the same summary as a PR comment, clean up as in Stop and report, and call `unpin`.

## Stop and report

Stop instead of guessing when:
- a required service or integration is logged out or unavailable, including a ticket tracker the repo requires (a missing credential that blocks only part of validation is a pending human requirement instead);
- `babysit-pr` stops;
- DEV validation fails and the cause isn't an obvious, small fix;
- the plan turns out to be wrong or unsafe.

Write the report with the current state and the exact blocker. Keep the PR unmerged, call `unwatch_pull_request` and `unpin`, and stop any background command or Monitor.

If the production deploy or PROD validation fails, don't close the ticket. Record the failure and its proof as the repo describes and leave the ticket open. If the cause is an obvious, small fix, take a follow-up PR through steps 2–10 on a new branch, link it to the ticket and hand it to the user to merge. Anything bigger: report it and stop.

## Boundaries

This skill authorizes pushing its own feature branches, opening ready PRs and commenting on them, validating in the repo's PROD test target, and the ticket updates the repo's `AGENTS.md` defines for this workflow. No merges, no manual production deploys, no data changes outside the test environments and projects, and no external messages or uploads beyond PR comments and the ticket.
