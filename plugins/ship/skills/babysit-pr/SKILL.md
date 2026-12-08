---
name: babysit-pr
description: Watch a GitHub PR until its checks are green and its review threads are resolved. Use when the user invokes "Babysit PR", "$babysit-pr" (Codex) or "/babysit-pr" (Claude Code), asks to watch, monitor or babysit a PR, or when another skill (such as full-send) hands over a PR to get through CI and review feedback.
---

# Babysit PR

Get an open PR to green checks and no unresolved review threads with the smallest correct changes. No bot reviews PRs on GitHub: the AI review happens before the PR, with the Opus 5.5 and Haiku 5.5 reviewers from `AGENTS.md`. Don't request a review on GitHub or wait for one. Never merge. Merging is the caller's decision.

## Loop

1. **Setup.** Identify the PR. In T3 Code, call `link_pull_request`.
2. **Wait.** In T3 Code, call `watch_pull_request` and end the turn. Elsewhere, poll with `gh` about every 5 minutes.
3. **On each wake-up**, fetch unresolved review threads (GraphQL), new review comments and failing checks.
   - **Review comments** (from people or any bot): triage each thread with the `fix-pr-issues` rules. Check it against the current code. Fix real issues with the narrowest change. Push back with a concrete reason on anything out of scope, speculative or not worth the churn. No scope creep. Reply, then resolve the thread.
   - **Failing CI:** fix it the same way.
   - Batch the fixes into one commit per round, rerun the affected checks and push.
4. **Done** when the checks are green and no threads are unresolved. Call `unwatch_pull_request` in T3 Code. If a round changed behavior, say so in the report so the caller can re-review the final head.

## Stop and report

Stop after about 5 fix rounds, or when the same failure or comment comes back after a fix or pushback. The report covers: rounds, fixes made, whether any fix changed behavior, each pushback with its reason, and the final state.
