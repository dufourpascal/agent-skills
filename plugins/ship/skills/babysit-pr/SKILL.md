---
name: babysit-pr
description: Watch a GitHub PR until its checks are green and its review threads are resolved. Use when the user invokes "Babysit PR", "$babysit-pr" (Codex) or "/babysit-pr" (Claude Code), asks to watch, monitor or babysit a PR, or when another skill (such as full-send) hands over a PR to get through CI and review feedback.
---

# Babysit PR

Get an open PR to green checks and no unresolved review threads with the smallest correct changes. No bot reviews PRs on GitHub: the AI review happens before the PR, with the Opus 5.5 and Haiku 5.5 reviewers from the global `~/.codex/AGENTS.md`. Don't request a review on GitHub or wait for one. Never merge. Merging is the caller's decision.

A caller (such as full-stop) may pass a budget of re-check rounds and a list of follow-ups; each fix round that changes behavior uses one, and the caller's re-check of that fix is part of the same round. Once the budget is spent, answer further findings with a pointer to the follow-ups and resolve the thread instead of fixing them; a deferred finding that comes back gets the same answer and is not a stop. Only a finding that loses data or breaks the change's main path, or a failing check that needs a code fix, still gets a fix; report it as past the budget so the caller re-checks it. Fixes for CI failures that don't change behavior (lint, formatting, types) don't use the budget.

## Loop

1. **Setup.** Identify the PR. In T3 Code, call `link_pull_request`.
2. **Check.** Fetch unresolved review threads (GraphQL), new reviews and PR comments (including review bodies without inline comments), and the checks (`gh pr checks`, including required checks that haven't started). Handle each item below, then decide.
   - **Review comments** (from people or any bot): triage each thread with the `fix-pr-issues` rules. Check it against the current code. Fix real issues with the narrowest change. Push back with a concrete reason on anything out of scope, speculative or not worth the churn. No scope creep. Reply, then resolve the thread.
   - **Failing CI:** fix it the same way.
   - **Comments outside threads** (review bodies, PR conversation): triage them the same way and reply on the PR.
   - If you made fixes, batch them into one commit per round, rerun the affected checks, push, and check again from the top of this step. After a push, only checks on the new head count, and the checks that reported on the previous head are expected on it:
     - A check from outside GitHub Actions (Vercel, CircleCI and other apps) stays pending until it reports on the new head.
     - A GitHub Actions check is skipped when its workflow's triggers don't fire for this push: the event or its `types` (for example `opened` only, no `synchronize`), `branches`/`branches-ignore`, `paths`/`paths-ignore`, or `[skip ci]` in the commit message. Decide right after the push, comparing `pull_request` filters with the PR's whole diff (`git diff --name-only <base>...<new head>`) and `push` filters with the pushed commits (`<previous head>..<new head>`). Otherwise it stays pending until it reports.
     - A skipped check that GitHub requires is Blocked, below, since the PR can't merge without it. Apply the same trigger test to any required check that hasn't reported, push or not.
   - **Done** when no checks are failing or pending, no threads are unresolved and every new comment has been answered. A PR without any checks counts as green. Go to step 5.
   - **Blocked:** stop and report when a check fails for a reason this PR didn't cause or can't fix (broken `main`, outage, flaky check), or when a required check is skipped as described above, or when the PR has merge conflicts (GitHub runs no `pull_request` workflows then; resolve them if the fix is small and obvious, then check again). Queued runs and checks that haven't reported yet count as pending.
3. **Wait** only while checks are pending. In T3 Code, call `watch_pull_request` and end the turn with a status that names the pending checks; it wakes on passed or failed checks and new comments, so a check that hangs without reporting stays visible in that status rather than waking you. Elsewhere, wait with a Monitor `until` loop on `gh pr checks` and the PR's comment count, not a `sleep` loop.
4. **On each wake-up**, go back to step 2.
5. **Finish.** Call `unwatch_pull_request` in T3 Code if you watched. List every fix that changed behavior, with its commit, so the caller can re-review the final head.

## Stop and report

Stop after about 5 fix rounds, when step 2 finds the PR blocked, or when the same failure or comment comes back after a fix or pushback (except a deferred finding, as above). On every stop, call `unwatch_pull_request` in T3 Code if you watched. The report covers: rounds, fixes made, whether any fix changed behavior, each pushback with its reason, and the final state.
